import * as THREE from 'three';
import './style.css';

// SCENE + CAMERA
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x050817);
scene.fog = new THREE.Fog(0x050817, 55, 230);

const camera = new THREE.PerspectiveCamera(
  65, window.innerWidth / window.innerHeight, 0.1, 350
);
camera.position.set(0, 8, 18);
camera.lookAt(0, 0, -8);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.25;
document.body.appendChild(renderer.domElement);

// LIGHTING + MATERIALS
scene.add(new THREE.HemisphereLight(0x8099ff, 0x08051b, 1.5));

const cityLight = new THREE.DirectionalLight(0x9bbaff, 1.5);
cityLight.position.set(-10, 25, 10);
scene.add(cityLight);

const blueLight = new THREE.PointLight(0x0066ff, 35, 80);
blueLight.position.set(-5, 8, -15);
scene.add(blueLight);

const pinkLight = new THREE.PointLight(0xff00cc, 30, 80);
pinkLight.position.set(8, 8, -35);
scene.add(pinkLight);

const blueNeon = new THREE.MeshBasicMaterial({ color: 0x00cfff });
const pinkNeon = new THREE.MeshBasicMaterial({ color: 0xff00cc });
const purpleNeon = new THREE.MeshBasicMaterial({ color: 0x8b42ff });

const roadMaterial = new THREE.MeshStandardMaterial({
  color: 0x080d20, metalness: 0.8, roughness: 0.3
});

// ROAD + MARKINGS
const road = new THREE.Mesh(new THREE.PlaneGeometry(12, 350), roadMaterial);
road.rotation.x = -Math.PI / 2;
road.position.set(0, -0.03, -160);
scene.add(road);

const ground = new THREE.Mesh(
  new THREE.PlaneGeometry(250, 350),
  new THREE.MeshStandardMaterial({ color: 0x080b19 })
);
ground.rotation.x = -Math.PI / 2;
ground.position.set(0, -0.12, -160);
scene.add(ground);

for (const x of [-6, 6]) {
  const border = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.16, 350), blueNeon);
  border.position.set(x, 0.08, -160);
  scene.add(border);

  const outer = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.12, 350), pinkNeon);
  outer.position.set(x * 1.3, 0.05, -160);
  scene.add(outer);
}

const lines = [];
for (let i = 0; i < 40; i++) {
  const line = new THREE.Mesh(new THREE.BoxGeometry(0.12, 0.035, 3), blueNeon);
  line.position.set(0, 0.045, -i * 7);
  scene.add(line);
  lines.push(line);
}

const roadMarkers = [];
for (let i = 0; i < 35; i++) {
  for (const x of [-6.8, 6.8]) {
    const marker = new THREE.Mesh(
      new THREE.BoxGeometry(0.25, 0.8, 0.35),
      i % 2 === 0 ? blueNeon : pinkNeon
    );
    marker.position.set(x, 0.4, -i * 9);
    scene.add(marker);
    roadMarkers.push(marker);
  }
}

// HOLOGRAM BUILDINGS
function createAdTexture(title, subtitle, color) {
  const canvas = document.createElement('canvas');
  canvas.width = 512;
  canvas.height = 256;
  const ctx = canvas.getContext('2d');

  ctx.fillStyle = 'rgba(3, 8, 35, 0.92)';
  ctx.fillRect(0, 0, 512, 256);
  ctx.strokeStyle = color;
  ctx.lineWidth = 8;
  ctx.strokeRect(8, 8, 496, 240);
  ctx.shadowColor = color;
  ctx.shadowBlur = 25;
  ctx.fillStyle = color;
  ctx.font = 'bold 54px Arial';
  ctx.textAlign = 'center';
  ctx.fillText(title, 256, 115);
  ctx.shadowBlur = 12;
  ctx.fillStyle = '#ffffff';
  ctx.font = 'bold 25px Arial';
  ctx.fillText(subtitle, 256, 170);
  ctx.font = '18px Arial';
  ctx.fillStyle = color;
  ctx.fillText('FUTURE CITY 2077', 256, 215);

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  return texture;
}

const buildings = [];
const hologramAds = [];
const adData = [
  ['NITRO X', 'SPEED BEYOND LIMITS', '#00eaff'],
  ['CYBER CAR', 'DRIVE THE FUTURE', '#ff00cc'],
  ['TURBO MAX', 'UNLEASH YOUR POWER', '#8b42ff'],
  ['NEON CITY', 'WELCOME RACER', '#00ff99'],
  ['RACING PRO', 'CHASE YOUR DREAM', '#ffaa00'],
  ['BOOST UP', 'GO FASTER', '#00eaff']
];

function createBuilding(x, z, index) {
  const group = new THREE.Group();
  const height = 12 + Math.random() * 20;
  const width = 5 + Math.random() * 4;
  const depth = 5 + Math.random() * 5;

  const body = new THREE.Mesh(
    new THREE.BoxGeometry(width, height, depth),
    new THREE.MeshStandardMaterial({
      color: [0x11172f, 0x17112e, 0x101d38][index % 3],
      metalness: 0.65, roughness: 0.4
    })
  );
  body.position.y = height / 2;
  group.add(body);

  const roof = new THREE.Mesh(
    new THREE.BoxGeometry(width + 0.2, 0.18, depth + 0.2),
    index % 2 === 0 ? blueNeon : pinkNeon
  );
  roof.position.y = height;
  group.add(roof);

  const windowMaterials = [
    new THREE.MeshBasicMaterial({ color: 0x00cfff }),
    new THREE.MeshBasicMaterial({ color: 0xff00cc }),
    new THREE.MeshBasicMaterial({ color: 0x8b42ff })
  ];

  for (let y = 2; y < height - 1; y += 2.5) {
    for (let wx = -width / 2 + 0.8; wx < width / 2 - 0.5; wx += 1.3) {
      const win = new THREE.Mesh(
        new THREE.BoxGeometry(0.65, 0.9, 0.06),
        windowMaterials[Math.floor(Math.random() * 3)]
      );
      win.position.set(wx, y, -depth / 2 - 0.04);
      group.add(win);
    }
  }

  for (const side of [-1, 1]) {
    const strip = new THREE.Mesh(
      new THREE.BoxGeometry(0.12, height, 0.12),
      side === -1 ? blueNeon : pinkNeon
    );
    strip.position.set(side * (width / 2 + 0.05), height / 2, -depth / 2);
    group.add(strip);
  }

  const ad = adData[index % adData.length];
  const adMaterial = new THREE.MeshBasicMaterial({
    map: createAdTexture(ad[0], ad[1], ad[2]),
    transparent: true, side: THREE.DoubleSide
  });
  const sign = new THREE.Mesh(new THREE.PlaneGeometry(4.2, 2.1), adMaterial);
  const signSide = x < 0 ? 1 : -1;
  sign.position.set(signSide * (width / 2 + 0.12), height * 0.62, 0);
  sign.rotation.y = signSide * Math.PI / 2;
  group.add(sign);

  const frame = new THREE.Mesh(
    new THREE.BoxGeometry(4.35, 2.25, 0.12),
    index % 2 === 0 ? blueNeon : pinkNeon
  );
  frame.position.copy(sign.position);
  frame.rotation.copy(sign.rotation);
  frame.position.x += signSide * 0.04;
  group.add(frame);

  hologramAds.push({ material: adMaterial, offset: Math.random() * 10 });

  const antenna = new THREE.Mesh(
    new THREE.CylinderGeometry(0.06, 0.06, 3, 8), purpleNeon
  );
  antenna.position.y = height + 1.5;
  group.add(antenna);

  group.position.set(x, 0, z);
  scene.add(group);
  buildings.push(group);
}

for (let i = 0; i < 24; i++) {
  createBuilding(-13 - Math.random() * 5, -i * 14, i);
  createBuilding(13 + Math.random() * 5, -i * 14 - 7, i + 1);
}
// STREET LIGHTS
const streetLights = [];
for (let i = 0; i < 18; i++) {
  const group = new THREE.Group();

  const pole = new THREE.Mesh(
    new THREE.CylinderGeometry(0.08, 0.12, 5, 8),
    new THREE.MeshStandardMaterial({ color: 0x303c60 })
  );
  pole.position.y = 2.5;
  group.add(pole);

  const lamp = new THREE.Mesh(
    new THREE.BoxGeometry(1.2, 0.18, 0.35),
    i % 2 === 0 ? blueNeon : pinkNeon
  );
  lamp.position.y = 5;
  group.add(lamp);

  group.position.set(i % 2 === 0 ? -8 : 8, 0, -i * 18);
  scene.add(group);
  streetLights.push(group);
}

// CAR CREATOR
function createCar(color) {
  const car = new THREE.Group();
  car.userData.wheels = [];
  car.userData.headlights = [];

  const bodyMaterial = new THREE.MeshStandardMaterial({
    color, metalness: 0.7, roughness: 0.25,
    emissive: color, emissiveIntensity: 0.08
  });
  car.userData.bodyMaterial = bodyMaterial;

  const body = new THREE.Mesh(new THREE.BoxGeometry(1.8, 0.65, 3.5), bodyMaterial);
  body.position.y = 0.65;
  car.add(body);

  const cabin = new THREE.Mesh(
    new THREE.BoxGeometry(1.35, 0.7, 1.7),
    new THREE.MeshStandardMaterial({ color: 0x10152e, metalness: 0.8, roughness: 0.15 })
  );
  cabin.position.set(0, 1.25, 0.2);
  car.add(cabin);

  for (const x of [-0.95, 0.95]) {
    for (const z of [-1.1, 1.1]) {
      const wheel = new THREE.Mesh(
        new THREE.CylinderGeometry(0.38, 0.38, 0.25, 20),
        new THREE.MeshStandardMaterial({ color: 0x03030a })
      );
      wheel.rotation.z = Math.PI / 2;
      wheel.position.set(x, 0.4, z);
      car.add(wheel);
      car.userData.wheels.push(wheel);
    }
  }

  for (const x of [-0.6, 0.6]) {
    const head = new THREE.Mesh(
      new THREE.BoxGeometry(0.4, 0.18, 0.08),
      new THREE.MeshBasicMaterial({ color: 0x9df5ff })
    );
    head.position.set(x, 0.8, -1.78);
    car.add(head);

    const light = new THREE.SpotLight(0x8deeff, 7, 30, Math.PI / 5, 0.5);
    light.position.set(x, 0.8, -1.8);
    light.target.position.set(x, 0, -12);
    car.add(light);
    car.add(light.target);
    car.userData.headlights.push(light);

    const tail = new THREE.Mesh(
      new THREE.BoxGeometry(0.35, 0.18, 0.08),
      new THREE.MeshBasicMaterial({ color: 0xff0055 })
    );
    tail.position.set(x, 0.8, 1.78);
    car.add(tail);
  }

  const spoiler = new THREE.Mesh(
    new THREE.BoxGeometry(2.1, 0.12, 0.45),
    new THREE.MeshStandardMaterial({ color: 0x080808 })
  );
  spoiler.position.set(0, 1.35, 1.65);
  car.add(spoiler);

  const underglowMaterial = new THREE.MeshBasicMaterial({
    color: 0x00cfff, transparent: true, opacity: 0.85,
    side: THREE.DoubleSide
  });
  const glow = new THREE.Mesh(new THREE.PlaneGeometry(2.5, 4.1), underglowMaterial);
  glow.rotation.x = -Math.PI / 2;
  glow.position.y = 0.08;
  car.add(glow);
  car.userData.underglowMaterial = underglowMaterial;

  const flame = new THREE.Mesh(
    new THREE.ConeGeometry(0.28, 1.3, 12),
    new THREE.MeshBasicMaterial({ color: 0x00ccff, transparent: true, opacity: 0.9 })
  );
  flame.rotation.x = Math.PI / 2;
  flame.position.set(0, 0.65, 2.4);
  flame.visible = false;
  car.add(flame);
  car.userData.flame = flame;

  return car;
}

// PLAYER + ENEMIES
const player = createCar(0x0066ff);
player.position.set(0, 0, 5);
scene.add(player);

const enemies = [];
for (let i = 0; i < 6; i++) {
  const enemy = createCar([0xff2222, 0xffff00, 0xffffff][i % 3]);
  enemy.position.set([-3, 0, 3][i % 3], 0, -25 - i * 30);
  scene.add(enemy);
  enemies.push(enemy);
}

// CUSTOMIZATION
const paintColors = {
  Blue: 0x0066ff, Red: 0xff1744, Purple: 0x9b30ff,
  Green: 0x00dd88, Yellow: 0xffcc00, White: 0xffffff
};
const neonColors = {
  Cyan: 0x00eaff, Pink: 0xff00cc, Purple: 0x9b30ff,
  Green: 0x00ff88, Orange: 0xff8800, White: 0xffffff
};

function customizeCar() {
  const paint = document.getElementById('paintColor').value;
  const neon = document.getElementById('neonColor').value;
  const bodyColor = paintColors[paint];
  const glowColor = neonColors[neon];

  player.userData.bodyMaterial.color.setHex(bodyColor);
  player.userData.bodyMaterial.emissive.setHex(bodyColor);
  player.userData.underglowMaterial.color.setHex(glowColor);
}

// COINS
const coins = [];
for (let i = 0; i < 12; i++) {
  const coin = new THREE.Mesh(
    new THREE.TorusGeometry(0.45, 0.12, 8, 20),
    new THREE.MeshStandardMaterial({
      color: 0x00eaff, metalness: 0.8,
      emissive: 0x007799, emissiveIntensity: 1.5
    })
  );
  coin.position.set([-3, 0, 3][i % 3], 1, -20 - i * 25);
  scene.add(coin);
  coins.push(coin);
}

// DRIFT SMOKE
const smokeParticles = [];
for (let i = 0; i < 50; i++) {
  const smoke = new THREE.Mesh(
    new THREE.SphereGeometry(0.35, 8, 8),
    new THREE.MeshBasicMaterial({ color: 0x8c9db8, transparent: true, opacity: 0 })
  );
  scene.add(smoke);
  smokeParticles.push({ mesh: smoke, life: 0, velocity: new THREE.Vector3() });
}
let smokeIndex = 0;

function createSmoke() {
  const particle = smokeParticles[smokeIndex];
  smokeIndex = (smokeIndex + 1) % smokeParticles.length;
  particle.life = 1;
  particle.mesh.position.set(
    player.position.x + (Math.random() - 0.5) * 1.5,
    0.5,
    player.position.z + 1.2
  );
  particle.mesh.scale.setScalar(0.5 + Math.random() * 0.5);
  particle.velocity.set(
    (Math.random() - 0.5) * 1.5,
    0.8 + Math.random(),
    2 + Math.random()
  );
  particle.mesh.material.opacity = 0.65;
}

// USER INTERFACE
const ui = document.createElement('div');
ui.id = 'gameUI';
ui.innerHTML = `
  <h2>🏎️ CYBER RACING</h2>
  <p id="score">Score: 0</p>
  <p id="coins">🪙 Coins: 0</p>
  <p id="speed">Speed: 125 KM/H</p>
  <p id="highScore">🏆 Best: 0</p>

  <div id="controlsInfo">
    <span>⬅ LEFT : A / ←</span>
    <span>RIGHT : D / → ➡</span>
    <span>⚡ NITRO : SPACE</span>
    <span>⏸ PAUSE : P</span>
    <span>💡 LIGHTS : L</span>
  </div>

  <div id="customPanel">
    <h3>🚘 CAR CUSTOMIZATION</h3>
    <label for="paintColor">Car Paint</label>
    <select id="paintColor">
      <option>Blue</option><option>Red</option><option>Purple</option>
      <option>Green</option><option>Yellow</option><option>White</option>
    </select>
    <label for="neonColor">Neon Underglow</label>
    <select id="neonColor">
      <option>Cyan</option><option>Pink</option><option>Purple</option>
      <option>Green</option><option>Orange</option><option>White</option>
    </select>
    <button id="applyCustomization">APPLY DESIGN</button>
  </div>

  <button id="pause">⏸ PAUSE</button>
  <button id="nitro">⚡ NITRO</button>

  <div id="mobileControls">
    <button id="leftBtn" aria-label="Steer left">◀</button>
    <button id="rightBtn" aria-label="Steer right">▶</button>
  </div>
`;
document.body.appendChild(ui);

document.getElementById('applyCustomization')
  .addEventListener('click', customizeCar);

// GAME OVER OVERLAY
const overlay = document.createElement('div');
overlay.id = 'gameOver';
overlay.innerHTML = `
  <h1>GAME OVER</h1>
  <p id="finalScore">Score: 0</p>
  <p id="finalCoins">Coins: 0</p>
  <button id="restart">RESTART</button>
`;
document.body.appendChild(overlay);

// GAME STATE
let score = 0;
let coinCount = 0;
let speed = 25;
let nitro = false;
let lightsOn = true;
let gameOver = false;
let paused = false;
let highScore = Number(localStorage.getItem('racingHighScore')) || 0;

document.getElementById('highScore').textContent = '🏆 Best: ' + highScore;

const keys = {};
const pauseButton = document.getElementById('pause');
const nitroButton = document.getElementById('nitro');

function clearControls() {
  Object.keys(keys).forEach(key => { keys[key] = false; });
  nitro = false;
}

function togglePause() {
  if (gameOver) return;
  paused = !paused;
  pauseButton.textContent = paused ? '▶ RESUME' : '⏸ PAUSE';
  if (paused) clearControls();
}
pauseButton.addEventListener('click', togglePause);
// KEYBOARD INPUT
document.addEventListener('keydown', e => {
  const key = e.key.toLowerCase();
  if (['arrowleft', 'arrowright', ' '].includes(key)) e.preventDefault();
  keys[key] = true;

  if (e.code === 'Space' && !paused && !gameOver) nitro = true;
  if (key === 'p' && !e.repeat) togglePause();

  if (key === 'l' && !e.repeat && !paused && !gameOver) {
    lightsOn = !lightsOn;
    player.userData.headlights.forEach(light => {
      light.visible = lightsOn;
    });
  }
});

document.addEventListener('keyup', e => {
  keys[e.key.toLowerCase()] = false;
  if (e.code === 'Space') nitro = false;
});

// NITRO BUTTON
nitroButton.addEventListener('pointerdown', e => {
  e.preventDefault();
  if (!paused && !gameOver) nitro = true;
});

['pointerup', 'pointerleave', 'pointercancel'].forEach(type => {
  nitroButton.addEventListener(type, () => {
    nitro = false;
  });
});

// MOBILE STEERING
function setupTouchSteering(buttonId, keyName) {
  const button = document.getElementById(buttonId);

  button.addEventListener('pointerdown', e => {
    e.preventDefault();
    if (paused || gameOver) return;
    button.setPointerCapture(e.pointerId);
    keys[keyName] = true;
  });

  const release = e => {
    if (e) e.preventDefault();
    keys[keyName] = false;
  };

  button.addEventListener('pointerup', release);
  button.addEventListener('pointercancel', release);
  button.addEventListener('lostpointercapture', release);
}

setupTouchSteering('leftBtn', 'arrowleft');
setupTouchSteering('rightBtn', 'arrowright');

// END GAME + RESTART
function endGame() {
  if (gameOver) return;

  gameOver = true;
  paused = false;
  clearControls();
  pauseButton.textContent = '⏸ PAUSE';

  document.getElementById('finalScore').textContent =
    'Final Score: ' + Math.floor(score);

  document.getElementById('finalCoins').textContent =
    'Coins Collected: ' + coinCount;

  overlay.style.display = 'flex';
}

document.getElementById('restart').addEventListener('click', () => {
  score = 0;
  coinCount = 0;
  speed = 25;
  gameOver = false;
  paused = false;
  clearControls();
  pauseButton.textContent = '⏸ PAUSE';

  player.position.set(0, 0, 5);
  player.rotation.set(0, 0, 0);

  enemies.forEach((enemy, i) => {
    enemy.position.set([-3, 0, 3][i % 3], 0, -25 - i * 30);
  });

  coins.forEach((coin, i) => {
    coin.position.set([-3, 0, 3][i % 3], 1, -20 - i * 25);
    coin.visible = true;
  });

  lines.forEach((line, i) => {
    line.position.z = -i * 7;
  });

  roadMarkers.forEach((marker, i) => {
    marker.position.z = -Math.floor(i / 2) * 9;
  });

  buildings.forEach((building, i) => {
    building.position.z = -Math.floor(i / 2) * 14 - (i % 2 ? 7 : 0);
  });

  streetLights.forEach((light, i) => {
    light.position.z = -i * 18;
  });

  smokeParticles.forEach(p => {
    p.life = 0;
    p.mesh.material.opacity = 0;
  });

  document.getElementById('score').textContent = 'Score: 0';
  document.getElementById('coins').textContent = '🪙 Coins: 0';
  document.getElementById('speed').textContent = 'Speed: 125 KM/H';

  overlay.style.display = 'none';
});

// ANIMATION LOOP
const clock = new THREE.Clock();

function animate() {
  requestAnimationFrame(animate);

  const delta = Math.min(clock.getDelta(), 0.05);
  const elapsed = clock.elapsedTime;

  if (!gameOver && !paused) {
    const currentSpeed = speed * (nitro ? 2.5 : 1);

    // STEERING
    let steering = 0;

    if (keys['arrowleft'] || keys['a']) {
      player.position.x -= 9 * delta;
      steering = 0.2;
    }

    if (keys['arrowright'] || keys['d']) {
      player.position.x += 9 * delta;
      steering = -0.2;
    }

    player.position.x = THREE.MathUtils.clamp(
      player.position.x, -4.5, 4.5
    );

    player.rotation.z +=
      (steering - player.rotation.z) * 7 * delta;

    // DRIFT SMOKE
    if (Math.abs(steering) > 0.05) {
      createSmoke();
      createSmoke();
    }

    smokeParticles.forEach(particle => {
      if (particle.life > 0) {
        particle.life -= delta * 1.2;

        particle.mesh.position.x += particle.velocity.x * delta;
        particle.mesh.position.y += particle.velocity.y * delta;
        particle.mesh.position.z += particle.velocity.z * delta;

        particle.mesh.scale.multiplyScalar(1 + delta * 0.8);

        particle.mesh.material.opacity =
          Math.max(0, particle.life * 0.65);
      } else {
        particle.mesh.material.opacity = 0;
      }
    });

    player.position.y = Math.sin(elapsed * 8) * 0.025;

    player.userData.wheels.forEach(wheel => {
      wheel.rotation.x += delta * (nitro ? 25 : 12);
    });

    enemies.forEach(enemy => {
      enemy.userData.wheels.forEach(wheel => {
        wheel.rotation.x += delta * 12;
      });
    });

    // NITRO FLAME
    player.userData.flame.visible = nitro;

    if (nitro) {
      player.userData.flame.scale.set(
        1, 0.8 + Math.random() * 0.7, 1
      );
    }

    // HOLOGRAM ANIMATION
    hologramAds.forEach(ad => {
      ad.material.opacity =
        0.75 + Math.sin(elapsed * 3 + ad.offset) * 0.25;
    });

    // MOVE ROAD SCENERY
    lines.forEach(line => {
      line.position.z += currentSpeed * delta;

      if (line.position.z > 10) {
        line.position.z -= 280;
      }
    });

    roadMarkers.forEach(marker => {
      marker.position.z += currentSpeed * delta;

      if (marker.position.z > 12) {
        marker.position.z -= 315;
      }
    });

    buildings.forEach(building => {
      building.position.z += currentSpeed * delta;

      if (building.position.z > 25) {
        building.position.z -= 336;
      }
    });

    streetLights.forEach(light => {
      light.position.z += currentSpeed * delta;

      if (light.position.z > 20) {
        light.position.z -= 324;
      }
    });

    // ENEMY CARS + COLLISION
    enemies.forEach(enemy => {
      enemy.position.z += currentSpeed * delta;

      if (enemy.position.z > 10) {
        enemy.position.z = -160 - Math.random() * 60;
        enemy.position.x = [-3, 0, 3][
          Math.floor(Math.random() * 3)
        ];
        score += 10;
      }

      if (
        Math.abs(enemy.position.x - player.position.x) < 1.5 &&
        Math.abs(enemy.position.z - player.position.z) < 2.5
      ) {
        endGame();
      }
    });

    // COINS
    coins.forEach(coin => {
      coin.rotation.y += 3 * delta;
      coin.position.z += currentSpeed * delta;

      if (coin.position.z > 10) {
        coin.position.z = -200 - Math.random() * 100;
        coin.position.x = [-3, 0, 3][
          Math.floor(Math.random() * 3)
        ];
        coin.visible = true;
      }

      if (
        coin.visible &&
        Math.abs(coin.position.x - player.position.x) < 1.2 &&
        Math.abs(coin.position.z - player.position.z) < 2
      ) {
        coinCount++;
        coin.visible = false;
      }
    });

    // SCORE + SPEED + HIGH SCORE
    score += delta * 2;
    speed = Math.min(25 + score * 0.015, 45);

    document.getElementById('score').textContent =
      'Score: ' + Math.floor(score);

    document.getElementById('coins').textContent =
      '🪙 Coins: ' + coinCount;

    document.getElementById('speed').textContent =
      'Speed: ' + Math.floor(currentSpeed * 5) + ' KM/H';

    if (score > highScore) {
      highScore = Math.floor(score);
      localStorage.setItem('racingHighScore', highScore);
    }

    document.getElementById('highScore').textContent =
      '🏆 Best: ' + highScore;

    // CAMERA FOLLOW
    camera.position.x +=
      (player.position.x * 0.25 - camera.position.x) * 3 * delta;

    camera.position.y = 8;

    if (nitro) {
      camera.position.x += (Math.random() - 0.5) * 0.08;
      camera.position.y += (Math.random() - 0.5) * 0.08;
    }

    camera.lookAt(player.position.x * 0.2, 0, -8);
  }

  renderer.render(scene, camera);
}

animate();

// RESPONSIVE RESIZE
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});
