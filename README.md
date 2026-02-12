<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>AR Manual - Reacción Química (sin ARCore)</title>
    
    <!-- Three.js y extensiones -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/renderers/CSS2DRenderer.js"></script>
    
    <style>
        body {
            margin: 0;
            overflow: hidden;
            font-family: 'Arial', sans-serif;
            background: black;
            touch-action: none;
        }
        #video {
            position: absolute;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            object-fit: cover;
            z-index: 0;
        }
        canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            z-index: 10;
            display: block;
        }
        .label {
            color: white;
            font-family: Arial, sans-serif;
            font-size: 18px;
            font-weight: bold;
            text-shadow: 2px 2px 4px black;
            background: rgba(0,0,0,0.8);
            padding: 6px 14px;
            border-radius: 20px;
            border: 1px solid rgba(255,255,255,0.5);
            white-space: nowrap;
            backdrop-filter: blur(2px);
        }
        #info-panel {
            position: absolute;
            bottom: 30px;
            left: 30px;
            width: 280px;
            background: rgba(10, 20, 30, 0.9);
            backdrop-filter: blur(5px);
            border-left: 6px solid #00ccff;
            border-radius: 12px;
            padding: 18px 22px;
            color: white;
            font-size: 16px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.5);
            border: 1px solid rgba(255,255,255,0.2);
            transition: opacity 0.3s ease;
            pointer-events: none;
            z-index: 200;
        }
        #info-panel h3 {
            margin: 0 0 10px 0;
            color: #88ddff;
            font-weight: 600;
            font-size: 20px;
            border-bottom: 1px solid #4488aa;
            padding-bottom: 6px;
        }
        #info-panel p {
            margin: 8px 0;
            line-height: 1.5;
        }
        .highlight {
            color: #ffaa66;
            font-weight: bold;
        }
        .hidden-panel {
            opacity: 0;
            visibility: hidden;
        }
        .visible-panel {
            opacity: 1;
            visibility: visible;
        }
        #status {
            position: absolute;
            top: 30px;
            right: 30px;
            background: rgba(0,0,0,0.7);
            color: white;
            padding: 12px 18px;
            border-radius: 30px;
            font-size: 16px;
            border: 1px solid #00ccff;
            backdrop-filter: blur(2px);
            pointer-events: none;
            z-index: 200;
        }
        #instructions {
            position: absolute;
            top: 30px;
            left: 30px;
            background: rgba(0,0,0,0.6);
            color: #ccc;
            padding: 12px 18px;
            border-radius: 8px;
            font-size: 14px;
            pointer-events: none;
            z-index: 200;
        }
    </style>
</head>
<body>
    <!-- Video de la cámara -->
    <video id="video" autoplay playsinline></video>

    <!-- Panel de información detallada -->
    <div id="info-panel" class="hidden-panel">
        <h3 id="particle-title">Oxígeno (O)</h3>
        <p><span class="highlight">Número atómico:</span> <span id="atomic-number">8</span></p>
        <p><span class="highlight">Masa atómica:</span> <span id="atomic-mass">15.999 u</span></p>
        <p><span class="highlight">Electronegatividad:</span> <span id="electronegativity">3.44</span></p>
        <p><span class="highlight">Descubrimiento:</span> <span id="discovery">1774 (Priestley/Scheele)</span></p>
        <p style="margin-top:12px; font-style:italic; color:#aaa;" id="extra-info">Esencial para la respiración celular.</p>
    </div>

    <!-- Estado -->
    <div id="status">📷 Cámara activa. Toca para colocar Oxígeno</div>
    <div id="instructions">
        👆 Toca en la pantalla para colocar Oxígeno (rojo)<br>
        👆 Toca otra vez para colocar Hidrógeno (blanco)<br>
        🖐️ Arrastra con 1 dedo sobre un objeto para moverlo<br>
        ✌️ Dos dedos para escalar (global)<br>
        🔄 Dos dedos girando para rotar (objeto seleccionado)<br>
        👆👆 Doble tap para info
    </div>

    <script>
        // ========== VARIABLES GLOBALES ==========
        const infoPanel = document.getElementById('info-panel');
        const statusDiv = document.getElementById('status');
        const videoElement = document.getElementById('video');

        // Modelos 3D
        let oxygenModel, hydrogenModel, waterModel;

        // Interacción táctil
        let selectedObject = null;
        let isDragging = false;
        let initialDistance = 0;
        let initialScale = 1;
        let initialAngle = 0;
        let initialTouchAngle = 0;
        let lastTap = 0;

        // Contador de objetos colocados
        let objectsPlaced = 0;

        // ========== THREE.JS SETUP ==========
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);
        camera.position.set(0, 1, 5); // Posición inicial sobre el plano Y=0
        camera.lookAt(0, 0, 0);

        const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(window.devicePixelRatio);
        document.body.appendChild(renderer.domElement);

        const labelRenderer = new THREE.CSS2DRenderer();
        labelRenderer.setSize(window.innerWidth, window.innerHeight);
        labelRenderer.domElement.style.position = 'absolute';
        labelRenderer.domElement.style.top = '0px';
        labelRenderer.domElement.style.left = '0px';
        labelRenderer.domElement.style.pointerEvents = 'none';
        document.body.appendChild(labelRenderer.domElement);

        // Iluminación
        const ambientLight = new THREE.AmbientLight(0xffffff, 0.9);
        scene.add(ambientLight);
        const light1 = new THREE.DirectionalLight(0xffeedd, 1.2);
        light1.position.set(1, 1, 1);
        scene.add(light1);
        const light2 = new THREE.DirectionalLight(0x99ccff, 0.8);
        light2.position.set(-1, 0.5, 1);
        scene.add(light2);
        const backLight = new THREE.DirectionalLight(0xccddff, 0.5);
        backLight.position.set(0, 0, -1);
        scene.add(backLight);

        // ========== FUNCIONES DE CREACIÓN DE MODELOS ==========
        function createLabel(text, color = '#ffffff', bg = '#333333') {
            const div = document.createElement('div');
            div.textContent = text;
            div.style.color = color;
            div.style.background = bg;
            div.className = 'label';
            return new THREE.CSS2DObject(div);
        }

        function createAtom(color, radius, orbitalColor, orbitalRadius = radius * 1.8, orbitalTube = 0.025, nombre = 'Átomo') {
            const group = new THREE.Group();
            const sphereGeo = new THREE.SphereGeometry(radius, 32, 16);
            const sphereMat = new THREE.MeshStandardMaterial({ color, roughness: 0.25, metalness: 0.3, emissive: color, emissiveIntensity: 0.1 });
            const sphere = new THREE.Mesh(sphereGeo, sphereMat);
            group.add(sphere);
            const torusGeo = new THREE.TorusGeometry(orbitalRadius, orbitalTube, 16, 32);
            const torusMat = new THREE.MeshStandardMaterial({ color: orbitalColor, emissive: orbitalColor, emissiveIntensity: 0.2, transparent: true, opacity: 0.5, side: THREE.DoubleSide });
            const torus = new THREE.Mesh(torusGeo, torusMat);
            torus.rotation.x = Math.PI / 2;
            torus.rotation.z = 0.3;
            group.add(torus);
            const torus2 = new THREE.Mesh(torusGeo, torusMat);
            torus2.rotation.y = Math.PI / 2;
            torus2.rotation.x = 0.5;
            torus2.scale.set(1.1, 1.1, 1.1);
            group.add(torus2);
            const label = createLabel(nombre, '#fff', '#333');
            label.position.y = radius * 2.5;
            group.add(label);
            group.userData.label = label;
            group.userData.type = 'atom';
            return group;
        }

        function createH2() {
            const group = new THREE.Group();
            const hGeo = new THREE.SphereGeometry(0.1, 24, 12);
            const hMat = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.3, metalness: 0.1, emissive: 0x446688, emissiveIntensity: 0.1 });
            const h1 = new THREE.Mesh(hGeo, hMat);
            h1.position.x = -0.15;
            group.add(h1);
            const h2 = new THREE.Mesh(hGeo, hMat.clone());
            h2.position.x = 0.15;
            group.add(h2);
            const bondGeo = new THREE.CylinderGeometry(0.03, 0.03, 0.3, 6);
            const bondMat = new THREE.MeshStandardMaterial({ color: 0xaaaaaa, roughness: 0.6, metalness: 0.8 });
            const bond = new THREE.Mesh(bondGeo, bondMat);
            bond.rotation.z = Math.PI / 2;
            bond.position.x = 0;
            group.add(bond);
            const label = createLabel('Hidrógeno (H₂)', '#aaddff', '#1a3a4a');
            label.position.y = 0.35;
            group.add(label);
            group.userData.label = label;
            group.userData.type = 'h2';
            return group;
        }

        function createH2O() {
            const group = new THREE.Group();
            const oGeo = new THREE.SphereGeometry(0.16, 32, 16);
            const oMat = new THREE.MeshStandardMaterial({ color: 0xff3333, roughness: 0.25, metalness: 0.2, emissive: 0x331111, emissiveIntensity: 0.2 });
            const oxygen = new THREE.Mesh(oGeo, oMat);
            group.add(oxygen);
            const hGeo = new THREE.SphereGeometry(0.1, 24, 12);
            const hMat = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.3, metalness: 0.1, emissive: 0x446688, emissiveIntensity: 0.1 });
            const h1 = new THREE.Mesh(hGeo, hMat);
            h1.position.set(0.2, 0.15, 0);
            group.add(h1);
            const h2 = new THREE.Mesh(hGeo, hMat.clone());
            h2.position.set(0.2, -0.15, 0);
            group.add(h2);
            const bondGeo = new THREE.CylinderGeometry(0.035, 0.035, 0.25, 6);
            const bondMat = new THREE.MeshStandardMaterial({ color: 0xcccccc, roughness: 0.5, metalness: 0.8 });
            const bond1 = new THREE.Mesh(bondGeo, bondMat);
            bond1.position.set(0.1, 0.075, 0);
            bond1.rotation.z = -0.7;
            group.add(bond1);
            const bond2 = new THREE.Mesh(bondGeo, bondMat);
            bond2.position.set(0.1, -0.075, 0);
            bond2.rotation.z = 0.7;
            group.add(bond2);
            const label = createLabel('Agua (H₂O)', '#88ddff', '#1a4a5a');
            label.position.y = 0.4;
            group.add(label);
            group.userData.label = label;
            group.userData.type = 'water';
            return group;
        }

        // Inicializar modelos
        function initModels() {
            oxygenModel = createAtom(0xff5555, 0.16, 0x88ccff, 0.28, 0.025, 'Oxígeno (O)');
            oxygenModel.visible = false;
            oxygenModel.userData.label.visible = false;
            scene.add(oxygenModel);

            hydrogenModel = createH2();
            hydrogenModel.visible = false;
            hydrogenModel.userData.label.visible = false;
            scene.add(hydrogenModel);

            waterModel = createH2O();
            waterModel.visible = false;
            waterModel.userData.label.visible = false;
            scene.add(waterModel);
        }
        initModels();

        // ========== INICIAR CÁMARA ==========
        async function startCamera() {
            try {
                const stream = await navigator.mediaDevices.getUserMedia({ 
                    video: { 
                        facingMode: 'environment', // cámara trasera
                        width: { ideal: 1280 },
                        height: { ideal: 720 }
                    } 
                });
                videoElement.srcObject = stream;
                videoElement.play();
            } catch (error) {
                console.error('Error al acceder a la cámara:', error);
                statusDiv.innerHTML = '❌ No se pudo acceder a la cámara';
            }
        }
        startCamera();

        // ========== GESTOS TÁCTILES (Mover, Escalar, Rotar) ==========
        function setupTouchEvents() {
            const canvas = renderer.domElement;

            canvas.addEventListener('touchstart', (e) => {
                if (e.touches.length === 1) {
                    // Seleccionar objeto para arrastrar
                    const touch = e.touches[0];
                    const coords = new THREE.Vector2(
                        (touch.clientX / window.innerWidth) * 2 - 1,
                        -(touch.clientY / window.innerHeight) * 2 + 1
                    );
                    const raycaster = new THREE.Raycaster();
                    raycaster.setFromCamera(coords, camera);
                    
                    const objects = [oxygenModel, hydrogenModel, waterModel].filter(obj => obj.visible);
                    const intersects = raycaster.intersectObjects(objects, true);
                    
                    if (intersects.length > 0) {
                        let obj = intersects[0].object;
                        while (obj.parent && obj.parent !== scene) {
                            obj = obj.parent;
                        }
                        selectedObject = obj;
                        isDragging = true;
                        e.preventDefault();
                    }
                } else if (e.touches.length === 2) {
                    // Iniciar pinch y rotación
                    const touch1 = e.touches[0];
                    const touch2 = e.touches[1];
                    const dx = touch1.clientX - touch2.clientX;
                    const dy = touch1.clientY - touch2.clientY;
                    initialDistance = Math.sqrt(dx * dx + dy * dy);
                    
                    if (selectedObject) {
                        initialScale = selectedObject.scale.x;
                        initialTouchAngle = Math.atan2(dy, dx);
                        const euler = new THREE.Euler().setFromQuaternion(selectedObject.quaternion, 'YXZ');
                        initialAngle = euler.y;
                    } else {
                        // Escalar todos los visibles
                        if (oxygenModel.visible) initialScale = oxygenModel.scale.x;
                        else if (hydrogenModel.visible) initialScale = hydrogenModel.scale.x;
                        else if (waterModel.visible) initialScale = waterModel.scale.x;
                        else initialScale = 1;
                    }
                    e.preventDefault();
                }
            }, { passive: false });

            canvas.addEventListener('touchmove', (e) => {
                if (e.touches.length === 1 && isDragging && selectedObject) {
                    // Mover objeto por el plano Y=0 (suelo virtual)
                    const touch = e.touches[0];
                    const coords = new THREE.Vector2(
                        (touch.clientX / window.innerWidth) * 2 - 1,
                        -(touch.clientY / window.innerHeight) * 2 + 1
                    );
                    const raycaster = new THREE.Raycaster();
                    raycaster.setFromCamera(coords, camera);
                    const plane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0);
                    const target = new THREE.Vector3();
                    if (raycaster.ray.intersectPlane(plane, target)) {
                        selectedObject.position.copy(target);
                        selectedObject.position.y = 0;
                    }
                    e.preventDefault();
                } else if (e.touches.length === 2) {
                    // Escalar y rotar
                    const touch1 = e.touches[0];
                    const touch2 = e.touches[1];
                    const dx = touch1.clientX - touch2.clientX;
                    const dy = touch1.clientY - touch2.clientY;
                    const distance = Math.sqrt(dx * dx + dy * dy);
                    
                    // ESCALAR
                    const scaleFactor = distance / initialDistance;
                    let newScale = initialScale * scaleFactor;
                    newScale = Math.max(0.2, Math.min(3.0, newScale));
                    
                    if (selectedObject) {
                        selectedObject.scale.setScalar(newScale);
                        
                        // ROTAR (solo objeto seleccionado)
                        const currentAngle = Math.atan2(dy, dx);
                        const deltaAngle = currentAngle - initialTouchAngle;
                        selectedObject.rotateY(deltaAngle);
                        initialTouchAngle = currentAngle;
                    } else {
                        // Escalar todos los visibles
                        if (oxygenModel.visible) oxygenModel.scale.setScalar(newScale);
                        if (hydrogenModel.visible) hydrogenModel.scale.setScalar(newScale);
                        if (waterModel.visible) waterModel.scale.setScalar(newScale);
                    }
                    
                    initialDistance = distance;
                    initialScale = selectedObject ? selectedObject.scale.x : initialScale;
                    e.preventDefault();
                }
            }, { passive: false });

            canvas.addEventListener('touchend', (e) => {
                if (e.touches.length === 0) {
                    isDragging = false;
                    selectedObject = null;
                }
                
                // Doble tap para info
                const currentTime = new Date().getTime();
                const tapLength = currentTime - lastTap;
                if (tapLength < 300 && tapLength > 0) {
                    toggleDetailedInfo();
                    e.preventDefault();
                }
                lastTap = currentTime;
            });
        }
        setupTouchEvents();

        // ========== COLOCAR OBJETOS CON UN TOQUE ==========
        function setupPlacementEvents() {
            const canvas = renderer.domElement;

            canvas.addEventListener('touchstart', (e) => {
                // Solo colocamos si es un solo toque y NO estamos arrastrando
                if (e.touches.length === 1 && !isDragging) {
                    // Detectar si tocamos sobre un objeto existente
                    const touch = e.touches[0];
                    const coords = new THREE.Vector2(
                        (touch.clientX / window.innerWidth) * 2 - 1,
                        -(touch.clientY / window.innerHeight) * 2 + 1
                    );
                    const raycaster = new THREE.Raycaster();
                    raycaster.setFromCamera(coords, camera);
                    
                    const objects = [oxygenModel, hydrogenModel, waterModel].filter(obj => obj.visible);
                    const intersects = raycaster.intersectObjects(objects, true);
                    
                    // Si no tocamos ningún objeto, colocamos uno nuevo
                    if (intersects.length === 0) {
                        const plane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0);
                        const target = new THREE.Vector3();
                        if (raycaster.ray.intersectPlane(plane, target)) {
                            if (objectsPlaced === 0) {
                                oxygenModel.position.copy(target);
                                oxygenModel.visible = true;
                                oxygenModel.userData.label.visible = true;
                                oxygenModel.scale.setScalar(1);
                                objectsPlaced = 1;
                                statusDiv.innerHTML = '✅ Oxígeno colocado. Toca otra superficie para Hidrógeno.';
                            } else if (objectsPlaced === 1) {
                                hydrogenModel.position.copy(target);
                                hydrogenModel.visible = true;
                                hydrogenModel.userData.label.visible = true;
                                hydrogenModel.scale.setScalar(1);
                                objectsPlaced = 2;
                                statusDiv.innerHTML = '✅ Ambos colocados. Acerca los objetos para la reacción.';
                            }
                        }
                    }
                }
            }, { passive: false });
        }
        setupPlacementEvents();

        // ========== PANEL DE INFORMACIÓN ==========
        let showDetailedInfo = false;
        function toggleDetailedInfo() {
            showDetailedInfo = !showDetailedInfo;
            if (showDetailedInfo) {
                updateInfoPanelContent();
                infoPanel.classList.remove('hidden-panel');
                infoPanel.classList.add('visible-panel');
            } else {
                infoPanel.classList.remove('visible-panel');
                infoPanel.classList.add('hidden-panel');
            }
        }

        function updateInfoPanelContent() {
            if (waterModel.visible) {
                document.getElementById('particle-title').innerText = 'Agua (H₂O)';
                document.getElementById('atomic-number').innerText = '10 (total)';
                document.getElementById('atomic-mass').innerText = '18.015 u';
                document.getElementById('electronegativity').innerText = 'O: 3.44 / H: 2.20';
                document.getElementById('discovery').innerText = 'Conocida desde la antigüedad';
                document.getElementById('extra-info').innerText = 'Molécula polar, disolvente universal.';
            } else if (oxygenModel.visible) {
                document.getElementById('particle-title').innerText = 'Oxígeno (O)';
                document.getElementById('atomic-number').innerText = '8';
                document.getElementById('atomic-mass').innerText = '15.999 u';
                document.getElementById('electronegativity').innerText = '3.44 (Pauling)';
                document.getElementById('discovery').innerText = '1774 - Priestley, Scheele';
                document.getElementById('extra-info').innerText = 'Gas incoloro, esencial para la vida.';
            } else if (hydrogenModel.visible) {
                document.getElementById('particle-title').innerText = 'Hidrógeno (H₂)';
                document.getElementById('atomic-number').innerText = '1';
                document.getElementById('atomic-mass').innerText = '1.008 u';
                document.getElementById('electronegativity').innerText = '2.20';
                document.getElementById('discovery').innerText = '1766 - Henry Cavendish';
                document.getElementById('extra-info').innerText = 'Elemento más abundante del universo.';
            } else {
                document.getElementById('particle-title').innerText = 'Sin objetos';
                document.getElementById('atomic-number').innerText = '--';
                document.getElementById('atomic-mass').innerText = '--';
                document.getElementById('electronegativity').innerText = '--';
                document.getElementById('discovery').innerText = '--';
                document.getElementById('extra-info').innerText = 'Toca el suelo para colocar oxígeno e hidrógeno.';
            }
        }

        // ========== REACCIÓN QUÍMICA ==========
        function checkFusion() {
            if (oxygenModel.visible && hydrogenModel.visible) {
                const distance = oxygenModel.position.distanceTo(hydrogenModel.position);
                if (distance < 0.3) {
                    if (!waterModel.visible) {
                        // Opcional: sonido
                    }
                    oxygenModel.visible = false;
                    oxygenModel.userData.label.visible = false;
                    hydrogenModel.visible = false;
                    hydrogenModel.userData.label.visible = false;
                    
                    waterModel.position.copy(oxygenModel.position).add(hydrogenModel.position).multiplyScalar(0.5);
                    waterModel.quaternion.copy(oxygenModel.quaternion).slerp(hydrogenModel.quaternion, 0.5);
                    waterModel.scale.setScalar((oxygenModel.scale.x + hydrogenModel.scale.x) / 2);
                    waterModel.visible = true;
                    waterModel.userData.label.visible = true;
                }
            }
            if (!oxygenModel.visible || !hydrogenModel.visible || 
                (oxygenModel.visible && hydrogenModel.visible && oxygenModel.position.distanceTo(hydrogenModel.position) >= 0.3)) {
                waterModel.visible = false;
                waterModel.userData.label.visible = false;
            }
        }

        // ========== RENDER LOOP ==========
        function animate() {
            requestAnimationFrame(animate);
            checkFusion();
            renderer.render(scene, camera);
            labelRenderer.render(scene, camera);
        }
        animate();

        // ========== RESIZE ==========
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
            labelRenderer.setSize(window.innerWidth, window.innerHeight);
        });

        // Panel oculto al inicio
        infoPanel.classList.add('hidden-panel');
    </script>
</body>
</html>
