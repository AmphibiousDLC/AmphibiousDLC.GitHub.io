<!DOCTYPE html>
<html>
<head>
  <title>AI Builder Ultimate</title>
  <style>
    body { margin: 0; overflow: hidden; background: #111; color: white; font-family: Arial, sans-serif; }
    #title {
      position: absolute;
      top: 10px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 32px;
      font-weight: bold;
      color: #fff;
      user-select: none;
    }
    #title sup {
      font-size: 12px;
      vertical-align: top;
      cursor: help;
    }
    #ui {
      position: absolute;
      bottom: 10px;
      left: 10px;
      width: 340px;
    }
    input {
      width: 100%;
      padding: 12px;
      font-size: 16px;
    }
  </style>
</head>
<body>

<!-- TITLE -->
<div id="title">
  LCAI<sup title="Leo’s Creative Artificial Intelligence™">™</sup>
</div>

<!-- INPUT UI -->
<div id="ui">
  <input id="command" placeholder="e.g. blue cylinder a1 layer 2" />
</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.152.2/build/three.min.js"></script>

<script>
// ============================
// SCENE SETUP
// ============================
const scene = new THREE.Scene();

const camera = new THREE.PerspectiveCamera(
  75, window.innerWidth / window.innerHeight, 0.1, 1000
);
camera.position.set(6, 12, 12);
camera.lookAt(3.5, 0, 3.5);

const renderer = new THREE.WebGLRenderer();
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// LIGHT
const light = new THREE.DirectionalLight(0xffffff, 1);
light.position.set(10, 15, 10);
scene.add(light);

// ============================
// GRID SETUP (8x8, shifted left/back)
// ============================
const gridSize = 8;
const letters = "abcdefgh".split("");
const gridOffsetX = -1;
const gridOffsetZ = -1;

for (let x = 0; x < gridSize; x++) {
  for (let z = 0; z < gridSize; z++) {
    const tile = new THREE.Mesh(
      new THREE.PlaneGeometry(1, 1),
      new THREE.MeshBasicMaterial({
        color: (x + z) % 2 ? 0x333333 : 0x555555,
        side: THREE.DoubleSide
      })
    );
    tile.rotation.x = Math.PI / 2;
    tile.position.set(x + gridOffsetX, 0, z + gridOffsetZ);
    scene.add(tile);
  }
}

// ============================
// LABELS
// ============================
function makeText(text) {
  const canvas = document.createElement("canvas");
  const ctx = canvas.getContext("2d");
  ctx.font = "28px Arial";
  ctx.fillStyle = "white";
  ctx.fillText(text, 10, 40);

  const texture = new THREE.CanvasTexture(canvas);
  const sprite = new THREE.Sprite(new THREE.SpriteMaterial({ map: texture }));
  sprite.scale.set(1.5, 0.7, 1);
  return sprite;
}

letters.forEach((l, i) => {
  let label = makeText(l.toUpperCase());
  label.position.set(i + gridOffsetX, 0.1, -1 + gridOffsetZ);
  scene.add(label);
});

for (let i = 0; i < gridSize; i++) {
  let label = makeText((i + 1).toString());
  label.position.set(-1 + gridOffsetX, 0.1, i + gridOffsetZ);
  scene.add(label);
}

// ============================
// SHAPES
// ============================
function createShape(type) {
  switch(type) {
    case "sphere": return new THREE.SphereGeometry(0.4, 16, 16);
    case "cylinder": return new THREE.CylinderGeometry(0.4, 0.4, 0.8, 16);
    case "rectangle":
    case "cuboid": return new THREE.BoxGeometry(1.2, 0.6, 0.8);
    case "pyramid":
    case "triangle": return new THREE.ConeGeometry(0.5, 0.8, 4);
    case "diamond": return new THREE.OctahedronGeometry(0.5);
    case "kite":
      const kite = new THREE.Shape();
      kite.moveTo(0, 0.6);
      kite.lineTo(0.4, 0);
      kite.lineTo(0, -0.6);
      kite.lineTo(-0.4, 0);
      kite.lineTo(0, 0.6);
      return new THREE.ExtrudeGeometry(kite, { depth: 0.3, bevelEnabled: false });
    case "star":
      const star = new THREE.Shape();
      star.moveTo(0, 0.5);
      star.lineTo(0.2, 0.2);
      star.lineTo(0.5, 0.2);
      star.lineTo(0.25, 0);
      star.lineTo(0.35, -0.4);
      star.lineTo(0, -0.2);
      star.lineTo(-0.35, -0.4);
      star.lineTo(-0.25, 0);
      star.lineTo(-0.5, 0.2);
      star.lineTo(-0.2, 0.2);
      star.lineTo(0, 0.5);
      return new THREE.ExtrudeGeometry(star, { depth: 0.3, bevelEnabled: false });
    default: return new THREE.BoxGeometry(0.8, 0.8, 0.8);
  }
}

// ============================
// COLORS
// ============================
function getColor(text) {
  let hexMatch = text.match(/#([0-9a-f]{6})/i);
  if (hexMatch) return parseInt(hexMatch[1], 16);

  const colors = {
    red: 0xff0000,
    blue: 0x0000ff,
    green: 0x00ff00,
    yellow: 0xffff00,
    purple: 0x800080,
    pink: 0xff69b4,
    orange: 0xff8800,
    white: 0xffffff,
    black: 0x000000,
    cyan: 0x00ffff
  };

  for (let c in colors) if (text.includes(c)) return colors[c];
  return 0xffffff;
}

// ============================
// COMMAND PARSER WITH LAYERS
// ============================
function parseCommand(text) {
  text = text.toLowerCase();

  let pos = text.match(/([a-h])(1[0-8]|[1-8])/);
  if (!pos) return null;

  let x = letters.indexOf(pos[1]);
  let z = parseInt(pos[2]) - 1;

  let shape = "cube";
  if (text.includes("sphere")) shape = "sphere";
  else if (text.includes("cylinder")) shape = "cylinder";
  else if (text.includes("rectangle") || text.includes("cuboid")) shape = "rectangle";
  else if (text.includes("pyramid") || text.includes("triangle")) shape = "pyramid";
  else if (text.includes("diamond")) shape = "diamond";
  else if (text.includes("kite")) shape = "kite";
  else if (text.includes("star")) shape = "star";

  let color = getColor(text);

  let layerMatch = text.match(/layer (\d+)/);
  let layer = layerMatch ? parseInt(layerMatch[1]) : 1;

  return { x, z, shape, color, layer };
}

// ============================
// SPAWN OBJECT
// ============================
function spawn(obj) {
  const mesh = new THREE.Mesh(
    createShape(obj.shape),
    new THREE.MeshStandardMaterial({ color: obj.color })
  );

  const yPos = 0.5 + (obj.layer - 1);
  mesh.position.set(obj.x + gridOffsetX, yPos, obj.z + gridOffsetZ);
  scene.add(mesh);
}

// ============================
// INPUT HANDLER
// ============================
document.getElementById("command").addEventListener("keydown", e => {
  if (e.key === "Enter") {
    let cmd = e.target.value;
    e.target.value = "";

    let result = parseCommand(cmd);
    if (result) spawn(result);
    else alert("Try: 'orange rectangle a1 layer 2'");
  }
});

// ============================
// ANIMATION LOOP
// ============================
function animate() {
  requestAnimationFrame(animate);
  renderer.render(scene, camera);
}
animate();
</script>

</body>
</html>
