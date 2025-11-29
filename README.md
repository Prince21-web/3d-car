<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>3D Race Game - Improved Gameplay</title>
    <style>
        /* CSS */
        body { margin: 0; overflow: hidden; background-color: #87ceeb; }
        canvas { display: block; }
        #info {
            position: absolute; top: 10px; width: 100%; text-align: center;
            color: white; font-size: 20px; font-family: sans-serif;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }
    </style>
</head>
<body>
    <div id="info">Use WASD or Arrow Keys to drive. Avoid Red Obstacles!</div>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js"></script>
    
    <script>
        // --- SCENE SETUP ---
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setClearColor(0x87ceeb);
        document.body.appendChild(renderer.domElement);

        camera.position.set(0, 1.5, 5); 
        camera.rotation.x = -0.1;

        // --- LIGHTING ---
        const ambientLight = new THREE.AmbientLight(0xffffff, 0.7);
        scene.add(ambientLight);
        const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
        dirLight.position.set(5, 10, 7.5);
        scene.add(dirLight);

        // --- ROAD & EDGES (Unchanged from previous version) ---
        const roadWidth = 4;
        const roadLength = 100; 
        
        // Main Grey Road
        const roadGeometry = new THREE.PlaneGeometry(roadWidth, roadLength, 1, roadLength * 10);
        const roadMaterial = new THREE.MeshLambertMaterial({ color: 0x444444, side: THREE.DoubleSide });
        const road = new THREE.Mesh(roadGeometry, roadMaterial);
        road.rotation.x = -Math.PI / 2;
        road.position.y = 0;
        scene.add(road);

        // White Center Line (Group of thin boxes)
        const centerLineGroup = new THREE.Group();
        const lineGeometry = new THREE.BoxGeometry(0.1, 0.01, 1);
        const lineMaterial = new THREE.MeshLambertMaterial({ color: 0xffffff });
        const lineCount = 20;
        for (let i = 0; i < lineCount; i++) {
            const line = new THREE.Mesh(lineGeometry, lineMaterial);
            line.position.set(0, 0.01, i * -4 + 2);
            centerLineGroup.add(line);
        }
        scene.add(centerLineGroup);

        // Red and White Striped Edges
        const edgeWidth = 0.2;
        const edgeHeight = 0.5;
        const redMaterial = new THREE.MeshLambertMaterial({ color: 0xff0000 });
        const whiteMaterial = new THREE.MeshLambertMaterial({ color: 0xffffff });
        const stripeGeometry = new THREE.BoxGeometry(edgeWidth, edgeHeight, 1);
        const stripeGap = 1;
        const stripeCount = roadLength / stripeGap;
        const leftEdgeGroup = new THREE.Group();
        const rightEdgeGroup = new THREE.Group();
        
        for (let i = 0; i < stripeCount; i++) {
            const material = (i % 2 === 0) ? redMaterial : whiteMaterial;
            
            const leftStripe = new THREE.Mesh(stripeGeometry, material);
            leftStripe.position.set(-roadWidth / 2 - edgeWidth / 2, edgeHeight / 2, -roadLength / 2 + i * stripeGap);
            leftEdgeGroup.add(leftStripe);

            const rightStripe = new THREE.Mesh(stripeGeometry, material);
            rightStripe.position.set(roadWidth / 2 + edgeWidth / 2, edgeHeight / 2, -roadLength / 2 + i * stripeGap);
            rightEdgeGroup.add(rightStripe);
        }
        scene.add(leftEdgeGroup);
        scene.add(rightEdgeGroup);

        // --- ENVIRONMENT (DYNAMIC BUILDINGS AND LIGHTS) ---
        const buildingColors = [0x5f6e80, 0x8aa8c4, 0xb8cfd8, 0x93a4b1, 0xc0c0c0, 0x90ee90]; // More colors
        const sideObjects = []; 

        function createSideItem(isBuilding, xPos, zPos) {
            let item;
            
            if (isBuilding) {
                const height = Math.random() * 10 + 5; // Taller buildings
                const buildingWidth = Math.random() * 2 + 3;
                const color = buildingColors[Math.floor(Math.random() * buildingColors.length)];
                const buildingGeometry = new THREE.BoxGeometry(buildingWidth, height, 2);
                const buildingMaterial = new THREE.MeshLambertMaterial({ color: color });
                item = new THREE.Mesh(buildingGeometry, buildingMaterial);
                item.position.set(xPos, height / 2, zPos);

            } else {
                // Street Light Pole
                const poleGeometry = new THREE.CylinderGeometry(0.08, 0.08, 6, 8);
                const poleMaterial = new THREE.MeshLambertMaterial({ color: 0x333333 });
                item = new THREE.Mesh(poleGeometry, poleMaterial);
                item.position.set(xPos, 3, zPos);

                // Light Source
                const lightBulb = new THREE.PointLight(0xffffee, 0.5, 10);
                lightBulb.position.set(xPos, 5.5, zPos);
                scene.add(lightBulb);
            }
            scene.add(item);
            return item;
        }

        const maxZ = 10;
        const minZ = -100;
        let lastZ = -30;
        
        while (lastZ > minZ) {
            const gap = Math.random() * 5 + 7;
            lastZ -= gap;
            
            const isBuilding = Math.random() > 0.3; 
            const buildingOffset = roadWidth / 2 + 3 + Math.random() * 2;
            
            sideObjects.push(createSideItem(isBuilding, -buildingOffset, lastZ));
            sideObjects.push(createSideItem(isBuilding, buildingOffset, lastZ));
        }

        // --- OBSTACLES (New Feature) ---
        const obstacles = [];
        const obstacleGeometry = new THREE.BoxGeometry(1, 0.5, 1);
        const obstacleMaterial = new THREE.MeshLambertMaterial({ color: 0xcc0000 }); // Red Obstacles
        const obstacleSpawnDistance = 25; // How far ahead to spawn
        let nextObstacleZ = -20; // Initial position of the first obstacle

        function spawnObstacle() {
            const positionX = (Math.random() - 0.5) * (roadWidth - 1); // Random position on the road
            const obstacle = new THREE.Mesh(obstacleGeometry, obstacleMaterial);
            obstacle.position.set(positionX, 0.25, minZ); // Spawn far away
            obstacles.push(obstacle);
            scene.add(obstacle);
            nextObstacleZ = minZ - obstacleSpawnDistance - Math.random() * 10; // Set next spawn point
        }

        // --- CAR MODEL LOADING ---
        let car;
        const carModelURL = 'https://threejs.org/examples/models/gltf/ferrari_testarossa/scene.gltf';

        function createFallbackCar() {
            // FALLBACK CAR (Green Cube - Flipped)
            const fallbackGeometry = new THREE.BoxGeometry(1, 0.
