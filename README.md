<!DOCTYPE html>
<html>
<head>
  <title>AI Builder Ultimate</title>
  <style>
    body { margin:0; overflow:hidden; background:#111; color:white; font-family:Arial, sans-serif; }
    #splash {
      position:absolute;
      top:0; left:0; width:100%; height:100%;
      display:flex; flex-direction:column; align-items:center; justify-content:center;
      background:#e6d8b7;
      cursor:pointer;
    }
    #splashText {
      color:black;
      font-size:32px;
      margin-top:20px;
      user-select:none;
    }
    #ui { position:absolute; bottom:10px; left:10px; width:340px; display:none; }
    input { width:100%; padding:12px; font-size:16px; }
    #title {
      position:absolute;
      top:10px;
      left:50%;
      transform:translateX(-50%);
      font-size:32px;
      font-weight:bold;
      color:#fff;
      user-select:none;
      display:none;
    }
    #title sup { font-size:12px; vertical-align:top; cursor:help; }
  </style>
</head>
<body>

<div id="splash">
  <canvas id="splashCanvas" width="400" height="200"></canvas>
  <div id="splashText">LCAI.file</div>
</div>

<div id="title">
  LCAI<sup title="Leo’s Creative Artificial Intelligence™">™</sup>
</div>

<div id="ui">
  <input id="command" placeholder="e.g. blue cylinder a1 layer 2 or fill layer 1 green blocks" />
</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.152.2/build/three.min.js"></script>
<script>
// ============================
// SPLASH SCREEN SETUP
// ============================
const splash = document.getElementById("splash");
const splashCanvas = document.getElementById("splashCanvas");
const ctx = splashCanvas.getContext("2d");

// Draw beige box background
ctx.fillStyle = "#f5f0d7";
ctx.fillRect(50,50,300,100);

// Red square
ctx.fillStyle = "red";
ctx.fillRect(70,70,40,40);

// Yellow circle
ctx.fillStyle = "yellow";
ctx.beginPath();
ctx.arc(200,90,20,0,Math.PI*2);
ctx.fill();

// Blue triangle
ctx.fillStyle = "blue";
ctx.beginPath();
ctx.moveTo(300,130);
ctx.lineTo(280,70);
ctx.lineTo(320,70);
ctx.closePath();
ctx.fill();

// Click to start main app
splash.addEventListener("click",()=>{
  splash.style.display="none";
  document.getElementById("ui").style.display="block";
  document.getElementById("title").style.display="block";
  startMainApp();
});

// ============================
// MAIN 3D APP
// ============================
function startMainApp(){
  // ---------- Scene Setup ----------
  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
  camera.position.set(6,12,12);
  camera.lookAt(3.5,0,3.5);

  const renderer = new THREE.WebGLRenderer();
  renderer.setSize(window.innerWidth, window.innerHeight);
  document.body.appendChild(renderer.domElement);

  const light = new THREE.DirectionalLight(0xffffff,1);
  light.position.set(10,15,10);
  scene.add(light);

  // ---------- Grid ----------
  const gridSize = 8;
  const letters = "abcdefgh".split("");
  const gridOffsetX = -1;
  const gridOffsetZ = -1;

  for(let x=0;x<gridSize;x++){
    for(let z=0;z<gridSize;z++){
      const tile = new THREE.Mesh(
        new THREE.PlaneGeometry(1,1),
        new THREE.MeshBasicMaterial({color:(x+z)%2?0x333333:0x555555,side:THREE.DoubleSide})
      );
      tile.rotation.x = Math.PI/2;
      tile.position.set(x+gridOffsetX,0,z+gridOffsetZ);
      scene.add(tile);
    }
  }

  // ---------- Labels ----------
  function makeText(text){
    const canvas = document.createElement("canvas");
    const ctx = canvas.getContext("2d");
    ctx.font = "28px Arial";
    ctx.fillStyle = "white";
    ctx.fillText(text,10,40);
    const texture = new THREE.CanvasTexture(canvas);
    const sprite = new THREE.Sprite(new THREE.SpriteMaterial({ map: texture }));
    sprite.scale.set(1.5,0.7,1);
    return sprite;
  }
  letters.forEach((l,i)=>{
    const label = makeText(l.toUpperCase());
    label.position.set(i+gridOffsetX,0.1,-1+gridOffsetZ);
    scene.add(label);
  });
  for(let i=0;i<gridSize;i++){
    const label = makeText((i+1).toString());
    label.position.set(-1+gridOffsetX,0.1,i+gridOffsetZ);
    scene.add(label);
  }

  // ---------- Shapes & Colors ----------
  function createShape(type){
    switch(type){
      case "sphere": return new THREE.SphereGeometry(0.4,16,16);
      case "cylinder": return new THREE.CylinderGeometry(0.4,0.4,0.8,16);
      case "rectangle": case "cuboid": return new THREE.BoxGeometry(1.2,0.6,0.8);
      case "pyramid": case "triangle": return new THREE.ConeGeometry(0.5,0.8,4);
      case "diamond": return new THREE.OctahedronGeometry(0.5);
      default: return new THREE.BoxGeometry(0.8,0.8,0.8);
    }
  }

  function getColor(text){
    const hex = text.match(/#([0-9a-f]{6})/i);
    if(hex) return parseInt(hex[1],16);
    const colors = {
      red:0xff0000,blue:0x0000ff,green:0x00ff00,yellow:0xffff00,
      purple:0x800080,pink:0xff69b4,orange:0xff8800,white:0xffffff,
      black:0x000000,cyan:0x00ffff,gray:0x888888,beige:0xf5f0d7
    };
    for(let c in colors) if(text.includes(c)) return colors[c];
    return 0xffffff;
  }

  // ---------- Object Management ----------
  let objects=[];
  function spawnShape(shape,x,z,layer,color){
    const mesh = new THREE.Mesh(createShape(shape),new THREE.MeshStandardMaterial({color:color}));
    mesh.position.set(x+gridOffsetX,0.5+(layer-1),z+gridOffsetZ);
    scene.add(mesh);
    objects.push({mesh,x,z,layer});
  }
  function fillLayer(layer,color,shape){
    for(let x=0;x<gridSize;x++){
      for(let z=0;z<gridSize;z++){
        spawnShape(shape,x,z,layer,color);
      }
    }
  }
  function removeAll(){
    for(let obj of objects) scene.remove(obj.mesh);
    objects=[];
  }
  function removeAt(x,z){
    objects = objects.filter(obj=>{
      if(obj.x===x && obj.z===z){ scene.remove(obj.mesh); return false; }
      return true;
    });
  }

  // ---------- Parser ----------
  function parseCommand(text){
    text=text.toLowerCase();
    const pos=text.match(/([a-h])(1[0-8]|[1-8])/);

    if(text.includes("remove all")||text.includes("clear all")){ removeAll(); return; }
    if(text.includes("remove") && pos){ removeAt(letters.indexOf(pos[1]),parseInt(pos[2])-1); return; }

    if(text.includes("fill")){
      const layerMatch=text.match(/layer (\d+)/);
      let shape="cube";
      if(text.includes("rectangle")||text.includes("cuboid")) shape="rectangle";
      else if(text.includes("sphere")) shape="sphere";
      else if(text.includes("cylinder")) shape="cylinder";
      else if(text.includes("pyramid")||text.includes("triangle")) shape="pyramid";
      const colorMatch=text.match(/red|blue|green|yellow|purple|pink|orange|white|black|cyan|gray/);
      if(layerMatch && colorMatch) fillLayer(parseInt(layerMatch[1]),getColor(colorMatch[0]),shape);
      else alert("Specify both layer and color for fill command.");
      return;
    }

    if(pos){
      const x=letters.indexOf(pos[1]);
      const z=parseInt(pos[2])-1;
      const layerMatch=text.match(/layer (\d+)/);
      const layer=layerMatch?parseInt(layerMatch[1]):1;

      let shape="cube";
      if(text.includes("rectangle")||text.includes("cuboid")) shape="rectangle";
      else if(text.includes("sphere")) shape="sphere";
      else if(text.includes("cylinder")) shape="cylinder";
      else if(text.includes("pyramid")||text.includes("triangle")) shape="pyramid";

      const colorMatch=text.match(/red|blue|green|yellow|purple|pink|orange|white|black|cyan|gray/);
      const color=colorMatch?getColor(colorMatch[0]):0xffffff;
      spawnShape(shape,x,z,layer,color);
      return;
    }

    alert("Command not recognized.");
  }

  // ---------- Input ----------
  document.getElementById("command").addEventListener("keydown",e=>{
    if(e.key==="Enter"){
      const cmd=e.target.value;
      e.target.value="";
      parseCommand(cmd);
    }
  });

  // ---------- Animation Loop ----------
  function animate(){ requestAnimationFrame(animate); renderer.render(scene,camera); }
  animate();
}
</script>

</body>
</html>
