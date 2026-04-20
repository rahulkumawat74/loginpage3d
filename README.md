<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cute 3D Animal Login</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            height: 100vh;
            overflow: hidden;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%);
            position: relative;
        }

        #container {
            position: relative;
            width: 100%;
            height: 100vh;
        }

        /* Background Animations */
        .bg-shapes {
            position: absolute;
            width: 100%;
            height: 100%;
            overflow: hidden;
            z-index: 1;
        }

        .shape {
            position: absolute;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(180deg); }
        }

        /* Main Login Container */
        .login-container {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 450px;
            z-index: 100;
            text-align: center;
        }

        .login-card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(20px);
            border-radius: 30px;
            padding: 40px 30px;
            box-shadow: 0 25px 50px rgba(0, 0, 0, 0.15);
            border: 1px solid rgba(255, 255, 255, 0.3);
            animation: cardFloat 4s ease-in-out infinite;
            position: relative;
            overflow: hidden;
        }

        @keyframes cardFloat {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }

        /* Animal Selection */
        .animal-selector {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }

        .animal-btn {
            width: 80px;
            height: 80px;
            border-radius: 20px;
            border: 4px solid transparent;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
            background: white;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
        }

        .animal-btn:hover {
            transform: translateY(-5px) scale(1.05);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
        }

        .animal-btn.active {
            border-color: #ff6b9d;
            box-shadow: 0 0 30px rgba(255, 107, 157, 0.4);
            transform: scale(1.1);
        }

        .animal-emoji {
            font-size: 40px;
            line-height: 80px;
            transition: all 0.3s ease;
        }

        /* Form Styles */
        h1 {
            font-size: 2.5em;
            background: linear-gradient(45deg, #ff6b9d, #4ecdc4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 10px;
            font-weight: 700;
        }

        .subtitle {
            color: #666;
            margin-bottom: 30px;
            font-size: 1.1em;
        }

        .input-group {
            position: relative;
            margin-bottom: 25px;
        }

        .input-wrapper {
            position: relative;
        }

        input {
            width: 100%;
            padding: 18px 25px 18px 60px;
            border: 3px solid #f0f0f0;
            border-radius: 25px;
            font-size: 16px;
            transition: all 0.3s ease;
            background: white;
            font-family: 'Poppins', sans-serif;
        }

        input:focus {
            outline: none;
            border-color: #ff6b9d;
            box-shadow: 0 10px 30px rgba(255, 107, 157, 0.2);
            transform: scale(1.02);
        }

        .input-icon {
            position: absolute;
            left: 20px;
            top: 50%;
            transform: translateY(-50%);
            font-size: 22px;
            color: #ff6b9d;
        }

        .login-btn {
            width: 100%;
            padding: 18px;
            background: linear-gradient(45deg, #ff6b9d, #4ecdc4);
            color: white;
            border: none;
            border-radius: 25px;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-top: 10px;
        }

        .login-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 35px rgba(255, 107, 157, 0.4);
        }

        .login-btn:active {
            transform: translateY(-1px);
        }

        /* 3D Canvas */
        #three-canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 2;
        }

        /* Responsive */
        @media (max-width: 480px) {
            .login-container {
                width: 95%;
                padding: 20px;
            }
            
            .animal-selector {
                gap: 10px;
            }
            
            .animal-btn {
                width: 70px;
                height: 70px;
            }
            
            .animal-emoji {
                font-size: 35px;
                line-height: 70px;
            }
        }
    </style>
</head>
<body>
    <div id="container">
        <!-- Background Shapes -->
        <div class="bg-shapes">
            <div class="shape" style="width: 200px; height: 200px; top: 10%; left: 10%; animation-delay: 0s;"></div>
            <div class="shape" style="width: 150px; height: 150px; top: 60%; right: 15%; animation-delay: 2s;"></div>
            <div class="shape" style="width: 100px; height: 100px; bottom: 20%; left: 20%; animation-delay: 4s;"></div>
        </div>

        <!-- 3D Canvas -->
        <canvas id="three-canvas"></canvas>

        <!-- Login Form -->
        <div class="login-container">
            <div class="login-card">
                <h1>🐾 Welcome!</h1>
                <p class="subtitle">Choose your favorite buddy and login</p>
                
                <div class="animal-selector">
                    <div class="animal-btn active" data-animal="panda">
                        <div class="animal-emoji">🐼</div>
                    </div>
                    <div class="animal-btn" data-animal="rabbit">
                        <div class="animal-emoji">🐰</div>
                    </div>
                    <div class="animal-btn" data-animal="cat">
                        <div class="animal-emoji">🐱</div>
                    </div>
                </div>

                <form id="loginForm">
                    <div class="input-group">
                        <div class="input-wrapper">
                            <span class="input-icon">✉️</span>
                            <input type="email" id="email" placeholder="Email Address" required>
                        </div>
                    </div>
                    <div class="input-group">
                        <div class="input-wrapper">
                            <span class="input-icon">🔒</span>
                            <input type="password" id="password" placeholder="Password" required>
                        </div>
                    </div>
                    <button type="submit" class="login-btn">Login with my Buddy 🐾</button>
                </form>
                
                <div style="margin-top: 20px; font-size: 14px; color: #666;">
                    Don't have account? <a href="#" style="color: #ff6b9d; text-decoration: none;">Sign up</a>
                </div>
            </div>
        </div>
    </div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script>
        // Three.js 3D Animals Animation
        const canvas = document.getElementById('three-canvas');
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setClearColor(0x000000, 0);

        // Particles for magical effect
        const particlesGeometry = new THREE.BufferGeometry();
        const particleCount = 500;
        const positions = new Float32Array(particleCount * 3);
        const colors = new Float32Array(particleCount * 3);

        for (let i = 0; i < particleCount * 3; i += 3) {
            positions[i] = (Math.random() - 0.5) * 10;
            positions[i + 1] = (Math.random() - 0.5) * 10;
            positions[i + 2] = (Math.random() - 0.5) * 10;
            
            colors[i] = Math.random();
            colors[i + 1] = Math.random();
            colors[i + 2] = 1;
        }

        particlesGeometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
        particlesGeometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

        const particleMaterial = new THREE.PointsMaterial({
            size: 0.008,
            vertexColors: true,
            transparent: true,
            opacity: 0.8,
            blending: THREE.AdditiveBlending
        });

        const particles = new THREE.Points(particlesGeometry, particleMaterial);
        scene.add(particles);

        // Floating hearts
        const hearts = [];
        function createHeart() {
            const heartGeometry = new THREE.SphereGeometry(0.1, 8, 8);
            const heartMaterial = new THREE.MeshBasicMaterial({ 
                color: new THREE.Color().setHSL(Math.random() * 0.1 + 0.8, 1, 0.7),
                transparent: true,
                opacity: 0.8
            });
            const heart = new THREE.Mesh(heartGeometry, heartMaterial);
            
            heart.position.set(
                (Math.random() - 0.5) * 4,
                (Math.random() - 0.5) * 4,
                (Math.random() - 0.5) * 4
            );
            
            scene.add(heart);
            hearts.push(heart);
        }

        // Lighting
        const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
        scene.add(ambientLight);

        const pointLight = new THREE.PointLight(0xff6b9d, 1, 100);
        pointLight.position.set(0, 2, 5);
        scene.add(pointLight);

        camera.position.z = 4;

        // Mouse interaction
        let mouseX = 0, mouseY = 0;
        document.addEventListener('mousemove', (event) => {
            mouseX = (event.clientX - window.innerWidth / 2) * 0.0008;
            mouseY = (event.clientY - window.innerHeight / 2) * 0.0008;
        });

        // Animation Loop
        function animate() {
            requestAnimationFrame(animate);

            // Animate particles
            particles.rotation.y += 0.002;
            particles.rotation.x += 0.001;

            // Animate hearts
            hearts.forEach((heart, index) => {
                heart.rotation.y += 0.02;
                heart.position.y += 0.01;
                heart.material.opacity = 0.8 + Math.sin(Date.now() * 0.005 + index) * 0.2;
                
                if (heart.position.y > 3) {
                    heart.position.y = -3;
                }
            });

            // Camera follows mouse gently
            camera.position.x += (mouseX * 3 - camera.position.x) * 0.05;
            camera.position.y += (mouseY * 3 - camera.position.y) * 0.05;
            camera.lookAt(scene.position);

            renderer.render(scene, camera);
        }

        // Create initial hearts
        for (let i = 0; i < 20; i++) {
            setTimeout(createHeart, i * 200);
        }
        setInterval(createHeart, 3000);

        animate();

        // Responsive
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        // Animal Selection
        const animalBtns = document.querySelectorAll('.animal-btn');
        const animalEmojis = {
            panda: '🐼✨',
            rabbit: '🐰✨',
            cat: '🐱✨'
        };

        animalBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                animalBtns.forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                
                // Update button text with selected animal
                const animal = btn.dataset.animal;
                document.querySelector('.login-btn').innerHTML = `Login with ${animalEmojis[animal]} 🐾`;
            });
        });

        // Form Submission
        document.getElementById('loginForm').addEventListener('submit', (e) => {
            e.preventDefault();
            
            const email = document.getElementById('email').value;
            const password = document.getElementById('password').value;
            const selectedAnimal = document.querySelector('.animal-btn.active').dataset.animal;
            
            // Simulate login
            const btn = document.querySelector('.login-btn');
            btn.innerHTML = 'Logging in... ✨';
            btn.style.transform = 'scale(0.95)';
            
            setTimeout(() => {
                alert(`Welcome back ${selectedAnimal} lover! 🥰\nEmail: ${email}`);
                // Here you would redirect to dashboard
                // window.location.href = 'dashboard.html';
            }, 1500);
        });

        // Add some sparkle effect on hover
        animalBtns.forEach(btn => {
            btn.addEventListener('mouseenter', () => {
                btn.style.boxShadow = '0 0 40px rgba(255, 107, 157, 0.6)';
            });
            
            btn.addEventListener('mouseleave', () => {
                if (!btn.classList.contains('active')) {
                    btn.style.boxShadow = '0 8px 25px rgba(0, 0, 0, 0.1)';
                }
            });
        });
    </script>
</body>
</html>
