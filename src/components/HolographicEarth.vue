<template>
  <div class="holographic-earth">
    <div v-if="loading" class="loading-overlay">
      <div class="loading-spinner"></div>
      <p>加载地球纹理中...</p>
    </div>
    <div class="container">
      <div class="earth-container">
        <canvas ref="canvas" class="earth-canvas"></canvas>
        <div class="overlay">
          <h1>3D 全息地球科普</h1>
          <p class="subtitle">使用手势控制地球旋转与缩放</p>
          <div class="instructions">
            <p>👆 伸出手掌：旋转地球</p>
            <p>✌️ 比耶手势：缩放地球</p>
            <p>🤚 手掌张开：恢复默认</p>
          </div>
        </div>
      </div>
      <div class="camera-container">
        <video ref="video" class="camera-feed" autoplay playsinline></video>
        <canvas ref="cameraCanvas" class="camera-canvas"></canvas>
        <div class="camera-overlay">
          <p>手部检测预览</p>
        </div>
      </div>
    </div>
    <div class="controls">
      <button @click="toggleRotation">{{ rotationPaused ? '开始旋转' : '暂停旋转' }}</button>
      <button @click="resetView">重置视图</button>
      <button @click="toggleCamera">{{ cameraActive ? '关闭摄像头' : '开启摄像头' }}</button>
      <div class="slider-container">
        <label>旋转速度: {{ rotationSpeed.toFixed(2) }}</label>
        <input type="range" min="0" max="2" step="0.01" v-model.number="rotationSpeed">
      </div>
      <div class="slider-container">
        <label>云层速度: {{ cloudSpeed.toFixed(2) }}</label>
        <input type="range" min="0" max="2" step="0.01" v-model.number="cloudSpeed">
      </div>
    </div>
    <div class="info-panel">
      <h3>地球信息</h3>
      <p>地球是太阳系中第三颗行星，也是已知唯一孕育和支持生命的天体。</p>
      <ul>
        <li><strong>半径:</strong> 6,371 公里</li>
        <li><strong>质量:</strong> 5.972 × 10²⁴ kg</li>
        <li><strong>轨道周期:</strong> 365.25 天</li>
        <li><strong>卫星:</strong> 1 (月球)</li>
      </ul>
      <p class="hint">尝试用手势与地球互动！</p>
    </div>
  </div>
</template>

<script>
import * as THREE from 'three';
import { Camera } from '@mediapipe/camera_utils';
import { Hands } from '@mediapipe/hands';

export default {
  name: 'HolographicEarth',
  data() {
    return {
      rotationPaused: false,
      rotationSpeed: 0.5,
      cloudSpeed: 0.2,
      cameraActive: false,
      loading: true,
    };
  },
  created() {
    // Non-reactive properties
    this.scene = null;
    this.camera = null;
    this.renderer = null;
    this.earth = null;
    this.clouds = null;
    this.atmosphere = null;
    this.animationId = null;
    this.cameraUtils = null;
    this.video = null;
    this.cameraCanvas = null;
    this.cameraCtx = null;
    this.hands = null;
    this.lastHandPosition = { x: 0, y: 0 };
    this.isPinching = false;
    this.baseDistance = 0;
    this.currentScale = 1;
  },
  mounted() {
    console.log('HolographicEarth mounted');
    this.initThree();
    this.initMediapipe();
    this.animate();
    window.addEventListener('resize', this.onWindowResize);
  },
  beforeUnmount() {
    if (this.animationId) cancelAnimationFrame(this.animationId);
    if (this.hands) this.hands.close();
    this.stopCamera();
    window.removeEventListener('resize', this.onWindowResize);
  },
  methods: {
    initThree() {
      const canvas = this.$refs.canvas;
      this.scene = new THREE.Scene();
      this.scene.background = new THREE.Color(0x000010);

      this.camera = new THREE.PerspectiveCamera(45, canvas.clientWidth / canvas.clientHeight, 0.1, 1000);
      this.camera.position.set(0, 0, 18);

      this.renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true });
      this.renderer.setSize(canvas.clientWidth, canvas.clientHeight);
      this.renderer.setPixelRatio(window.devicePixelRatio);

      // 添加环境光
      const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
      this.scene.add(ambientLight);
      const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
      directionalLight.position.set(5, 3, 5);
      this.scene.add(directionalLight);

      // 纹理加载计数器
      let texturesLoaded = 0;
      const totalTextures = 2;
      const onTextureLoad = () => {
        texturesLoaded++;
        if (texturesLoaded === totalTextures) {
          this.loading = false;
        }
      };
      const onTextureError = (err) => {
        console.error('纹理加载失败:', err);
        // 即使失败也继续
        texturesLoaded++;
        if (texturesLoaded === totalTextures) {
          this.loading = false;
        }
      };

      // 创建地球
      const earthGeometry = new THREE.SphereGeometry(6, 64, 64);
      const earthTextureLoader = new THREE.TextureLoader();
      const earthTexture = earthTextureLoader.load(
        'https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/textures/planets/earth_atmos_2048.jpg',
        onTextureLoad,
        undefined,
        (err) => {
          console.error('地球纹理加载失败，使用后备纹理:', err);
          onTextureError(err);
          // 创建程序化后备纹理
          const canvas = document.createElement('canvas');
          canvas.width = 512;
          canvas.height = 256;
          const ctx = canvas.getContext('2d');
          const gradient = ctx.createLinearGradient(0, 0, 512, 0);
          gradient.addColorStop(0, '#1a5fb4');
          gradient.addColorStop(0.5, '#26a269');
          gradient.addColorStop(1, '#1a5fb4');
          ctx.fillStyle = gradient;
          ctx.fillRect(0, 0, 512, 256);
          // 添加一些大陆形状
          ctx.fillStyle = '#c64600';
          ctx.beginPath();
          ctx.ellipse(100, 100, 40, 30, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.beginPath();
          ctx.ellipse(300, 150, 60, 40, 0, 0, Math.PI * 2);
          ctx.fill();
          const fallbackTexture = new THREE.CanvasTexture(canvas);
          earthMaterial.map = fallbackTexture;
          earthMaterial.needsUpdate = true;
        }
      );
      const earthMaterial = new THREE.MeshPhongMaterial({
        map: earthTexture,
        specular: new THREE.Color(0x333333),
        shininess: 5,
      });
      this.earth = new THREE.Mesh(earthGeometry, earthMaterial);
      this.scene.add(this.earth);

      // 创建云层
      const cloudGeometry = new THREE.SphereGeometry(6.2, 64, 64);
      const cloudTextureLoader = new THREE.TextureLoader();
      const cloudTexture = cloudTextureLoader.load(
        'https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/textures/planets/earth_clouds_1024.png',
        onTextureLoad,
        undefined,
        (err) => {
          console.error('云层纹理加载失败，使用后备纹理:', err);
          onTextureError(err);
          // 创建程序化云层纹理
          const canvas = document.createElement('canvas');
          canvas.width = 512;
          canvas.height = 256;
          const ctx = canvas.getContext('2d');
          ctx.fillStyle = 'rgba(255, 255, 255, 0.3)';
          for (let i = 0; i < 30; i++) {
            const x = Math.random() * 512;
            const y = Math.random() * 256;
            const radius = Math.random() * 30 + 10;
            ctx.beginPath();
            ctx.arc(x, y, radius, 0, Math.PI * 2);
            ctx.fill();
          }
          const fallbackTexture = new THREE.CanvasTexture(canvas);
          cloudMaterial.map = fallbackTexture;
          cloudMaterial.needsUpdate = true;
        }
      );
      const cloudMaterial = new THREE.MeshPhongMaterial({
        map: cloudTexture,
        transparent: true,
        opacity: 0.6,
      });
      this.clouds = new THREE.Mesh(cloudGeometry, cloudMaterial);
      this.scene.add(this.clouds);

      // 创建大气层
      const atmosphereGeometry = new THREE.SphereGeometry(6.5, 64, 64);
      const atmosphereMaterial = new THREE.ShaderMaterial({
        uniforms: {
          color: { value: new THREE.Color(0x00ffff) },
          coefficient: { value: 0.8 },
          power: { value: 1.5 },
        },
        vertexShader: `
          varying vec3 vNormal;
          void main() {
            vNormal = normalize(normalMatrix * normal);
            gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
          }
        `,
        fragmentShader: `
          varying vec3 vNormal;
          uniform vec3 color;
          uniform float coefficient;
          uniform float power;
          void main() {
            float intensity = pow(coefficient - dot(vNormal, vec3(0.0, 0.0, 1.0)), power);
            gl_FragColor = vec4(color, intensity);
          }
        `,
        transparent: true,
        side: THREE.BackSide,
      });
      this.atmosphere = new THREE.Mesh(atmosphereGeometry, atmosphereMaterial);
      this.scene.add(this.atmosphere);

      // 添加星空背景
      const starGeometry = new THREE.BufferGeometry();
      const starCount = 5000;
      const starPositions = new Float32Array(starCount * 3);
      for (let i = 0; i < starCount * 3; i += 3) {
        starPositions[i] = (Math.random() - 0.5) * 2000;
        starPositions[i + 1] = (Math.random() - 0.5) * 2000;
        starPositions[i + 2] = (Math.random() - 0.5) * 2000;
      }
      starGeometry.setAttribute('position', new THREE.BufferAttribute(starPositions, 3));
      const starMaterial = new THREE.PointsMaterial({ color: 0xffffff, size: 0.7 });
      const stars = new THREE.Points(starGeometry, starMaterial);
      this.scene.add(stars);

      // 如果纹理已经缓存可能立即加载，设置超时作为备用
      setTimeout(() => {
        if (this.loading) {
          this.loading = false;
        }
      }, 3000);
    },
    initMediapipe() {
      this.video = this.$refs.video;
      this.cameraCanvas = this.$refs.cameraCanvas;
      this.cameraCtx = this.cameraCanvas.getContext('2d');

      this.hands = new Hands({
        locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`,
      });
      this.hands.setOptions({
        maxNumHands: 1,
        modelComplexity: 1,
        minDetectionConfidence: 0.5,
        minTrackingConfidence: 0.5,
      });
      this.hands.onResults(this.onHandResults);

      this.startCamera();
    },
    async startCamera() {
      if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
        try {
          const stream = await navigator.mediaDevices.getUserMedia({ video: true });
          this.video.srcObject = stream;
          this.cameraActive = true;

          if (!this.cameraUtils) {
            this.cameraUtils = new Camera(this.video, {
              onFrame: async () => {
                await this.hands.send({ image: this.video });
              },
              width: 640,
              height: 480,
            });
          }
          await this.cameraUtils.start();
        } catch (e) {
          console.error('Camera error:', e);
          this.cameraActive = false;
        }
      }
    },
    stopCamera() {
      if (this.video && this.video.srcObject) {
        const tracks = this.video.srcObject.getTracks();
        tracks.forEach(track => track.stop());
        this.video.srcObject = null;
      }
      if (this.cameraUtils) {
        // Camera utils doesn't always have a stop method exposed in all versions, 
        // but if it does, use it. Otherwise, stopping the stream is usually enough 
        // to stop the onFrame loop eventually or it will just fail silently.
        // However, looking at the library, it usually has stop().
        if (typeof this.cameraUtils.stop === 'function') {
           this.cameraUtils.stop();
        }
      }
      this.cameraActive = false;
    },
    onHandResults(results) {
      if (!this.cameraCtx || !this.cameraCanvas) return;

      this.cameraCtx.save();
      this.cameraCtx.clearRect(0, 0, this.cameraCanvas.width, this.cameraCanvas.height);
      this.cameraCtx.drawImage(results.image, 0, 0, this.cameraCanvas.width, this.cameraCanvas.height);

      if (results.multiHandLandmarks && results.multiHandLandmarks.length > 0) {
        const landmarks = results.multiHandLandmarks[0];
        this.drawLandmarks(landmarks);
        this.processHandGesture(landmarks);
      }

      this.cameraCtx.restore();
    },
    drawLandmarks(landmarks) {
      this.cameraCtx.fillStyle = '#00FF00';
      for (const landmark of landmarks) {
        const x = landmark.x * this.cameraCanvas.width;
        const y = landmark.y * this.cameraCanvas.height;
        this.cameraCtx.beginPath();
        this.cameraCtx.arc(x, y, 3, 0, 2 * Math.PI);
        this.cameraCtx.fill();
      }
    },
    processHandGesture(landmarks) {
      // 使用食指和拇指的指尖计算捏合
      const thumbTip = landmarks[4];
      const indexTip = landmarks[8];
      const distance = Math.sqrt(
        Math.pow(thumbTip.x - indexTip.x, 2) + Math.pow(thumbTip.y - indexTip.y, 2)
      );

      // 如果是捏合手势，缩放地球
      if (distance < 0.08) {
        if (!this.isPinching) {
          this.isPinching = true;
          this.baseDistance = distance;
        } else {
          const scaleFactor = this.baseDistance / distance;
          // 平滑缩放
          const targetScale = this.currentScale * scaleFactor;
          this.currentScale = Math.max(0.5, Math.min(2, targetScale));
          this.earth.scale.setScalar(this.currentScale);
          this.clouds.scale.setScalar(this.currentScale);
          this.atmosphere.scale.setScalar(this.currentScale);
        }
      } else {
        this.isPinching = false;
      }

      // 使用手掌中心控制旋转
      const wrist = landmarks[0];
      const palmX = wrist.x;
      const palmY = wrist.y;

      if (this.lastHandPosition.x !== 0 && this.lastHandPosition.y !== 0) {
        const deltaX = palmX - this.lastHandPosition.x;
        const deltaY = palmY - this.lastHandPosition.y;
        if (!this.isPinching && !this.rotationPaused) {
          this.earth.rotation.y += deltaX * 2;
          this.earth.rotation.x += deltaY * 2;
        }
      }
      this.lastHandPosition = { x: palmX, y: palmY };
    },
    animate() {
      this.animationId = requestAnimationFrame(this.animate);
      if (!this.rotationPaused) {
        this.earth.rotation.y += 0.001 * this.rotationSpeed;
        this.clouds.rotation.y += 0.0015 * this.cloudSpeed;
      }
      this.renderer.render(this.scene, this.camera);
    },
    onWindowResize() {
      const canvas = this.$refs.canvas;
      this.camera.aspect = canvas.clientWidth / canvas.clientHeight;
      this.camera.updateProjectionMatrix();
      this.renderer.setSize(canvas.clientWidth, canvas.clientHeight);
    },
    toggleRotation() {
      this.rotationPaused = !this.rotationPaused;
    },
    resetView() {
      this.earth.rotation.set(0, 0, 0);
      this.clouds.rotation.set(0, 0, 0);
      this.currentScale = 1;
      this.earth.scale.setScalar(1);
      this.clouds.scale.setScalar(1);
      this.atmosphere.scale.setScalar(1);
      this.camera.position.set(0, 0, 15);
      this.camera.lookAt(0, 0, 0);
    },
    toggleCamera() {
      if (this.cameraActive) {
        this.stopCamera();
      } else {
        this.startCamera();
      }
    },
  },
  watch: {
    rotationSpeed() {
      // 可以添加额外逻辑
    },
    cloudSpeed() {
      // 可以添加额外逻辑
    },
  },
};
</script>

<style scoped>
.holographic-earth {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: white;
  background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
  min-height: 100vh;
  padding: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.container {
  display: flex;
  width: 100%;
  max-width: 1400px;
  margin: 0 auto;
  gap: 30px;
}

.earth-container {
  flex: 3;
  position: relative;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.7);
  background: rgba(0, 0, 0, 0.3);
}

.earth-canvas {
  width: 100%;
  height: 600px;
  display: block;
}

.overlay {
  position: absolute;
  top: 20px;
  left: 20px;
  text-align: left;
  pointer-events: none;
}

.overlay h1 {
  font-size: 2.8rem;
  margin-bottom: 10px;
  background: linear-gradient(90deg, #00dbde, #fc00ff);
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  text-shadow: 0 0 10px rgba(0, 219, 222, 0.5);
}

.subtitle {
  font-size: 1.2rem;
  color: #aaa;
  margin-bottom: 20px;
}

.instructions {
  background: rgba(0, 0, 0, 0.6);
  padding: 15px;
  border-radius: 10px;
  max-width: 300px;
  pointer-events: auto;
}

.instructions p {
  margin: 8px 0;
  font-size: 1rem;
  color: #ddd;
}

.camera-container {
  flex: 1;
  position: relative;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.5);
  background: #111;
}

.camera-feed, .camera-canvas {
  width: 100%;
  height: 300px;
  object-fit: cover;
  display: block;
}

.camera-overlay {
  position: absolute;
  bottom: 10px;
  left: 0;
  right: 0;
  text-align: center;
  color: #0ff;
  font-weight: bold;
  background: rgba(0, 0, 0, 0.5);
  padding: 5px;
}

.controls {
  margin-top: 30px;
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  justify-content: center;
  align-items: center;
  background: rgba(255, 255, 255, 0.05);
  padding: 20px;
  border-radius: 15px;
  width: 100%;
  max-width: 1400px;
}

button {
  padding: 12px 24px;
  border: none;
  border-radius: 50px;
  background: linear-gradient(90deg, #00c6ff, #0072ff);
  color: white;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  box-shadow: 0 4px 10px rgba(0, 114, 255, 0.4);
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 15px rgba(0, 114, 255, 0.6);
}

button:active {
  transform: translateY(0);
}

.slider-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 200px;
}

.slider-container label {
  margin-bottom: 8px;
  font-size: 0.9rem;
  color: #ccc;
}

.slider-container input[type="range"] {
  width: 100%;
  height: 8px;
  border-radius: 4px;
  background: #333;
  outline: none;
  appearance: none;
  -webkit-appearance: none;
}

.slider-container input[type="range"]::-webkit-slider-thumb {
  appearance: none;
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #00c6ff;
  cursor: pointer;
}

.info-panel {
  margin-top: 30px;
  padding: 25px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 20px;
  max-width: 1400px;
  width: 100%;
  border-left: 5px solid #00c6ff;
}

.info-panel h3 {
  font-size: 1.8rem;
  margin-bottom: 15px;
  color: #00c6ff;
}

.info-panel p {
  line-height: 1.6;
  color: #ddd;
  margin-bottom: 15px;
}

.info-panel ul {
  list-style: none;
  padding-left: 0;
}

.info-panel li {
  padding: 8px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  color: #bbb;
}

.info-panel li strong {
  color: #00ffcc;
}

.hint {
  font-style: italic;
  color: #ffcc00;
  margin-top: 20px;
  text-align: center;
}

@media (max-width: 1024px) {
  .container {
    flex-direction: column;
  }
  .earth-canvas {
    height: 400px;
  }
  .camera-feed, .camera-canvas {
    height: 200px;
  }
  .overlay h1 {
    font-size: 2rem;
  }
}

.loading-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.85);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 9999;
  color: white;
  font-size: 1.5rem;
}

.loading-spinner {
  width: 60px;
  height: 60px;
  border: 6px solid rgba(255, 255, 255, 0.3);
  border-radius: 50%;
  border-top-color: #00c6ff;
  animation: spin 1s ease-in-out infinite;
  margin-bottom: 20px;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
</style>
