import * as THREE from "three";

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x9fc6d3);
scene.fog = new THREE.Fog(0x9fc6d3, 90, 260);

const camera = new THREE.PerspectiveCamera(65, innerWidth/innerHeight, .1, 500);
const renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.15;
document.querySelector("#game").appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xe4f4ff,0x64704b,2.0));
const sun = new THREE.DirectionalLight(0xffedc8,2.6);
sun.position.set(-45,80,35); sun.castShadow=true;
sun.shadow.mapSize.set(2048,2048);
sun.shadow.camera.left=-100; sun.shadow.camera.right=100;
sun.shadow.camera.top=100; sun.shadow.camera.bottom=-100;
scene.add(sun);

const mat=(color,roughness=.8)=>new THREE.MeshStandardMaterial({color,roughness});
const groundMat=mat(0x627b4c), roadMat=mat(0x30363a), lineMat=mat(0xe9dfb9);
const ground=new THREE.Mesh(new THREE.PlaneGeometry(500,500),groundMat);
ground.rotation.x=-Math.PI/2; ground.position.y=-.08; ground.receiveShadow=true; scene.add(ground);

function box(parent,w,h,d,material,x,y,z){
 const m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),material);
 m.position.set(x,y,z); m.castShadow=true; m.receiveShadow=true; parent.add(m); return m;
}
function cylinder(parent,rt,rb,h,material,x,y,z,segments=12){
 const m=new THREE.Mesh(new THREE.CylinderGeometry(rt,rb,h,segments),material);
 m.position.set(x,y,z);m.castShadow=true;m.receiveShadow=true;parent.add(m);return m;
}

// City blocks: wide streets, sidewalks, lane markings, buildings and street trees.
for(let i=-4;i<=4;i++){
 const z=i*42;
 const road=new THREE.Mesh(new THREE.PlaneGeometry(500,13),roadMat);
 road.rotation.x=-Math.PI/2;road.position.set(0,.005,z);road.receiveShadow=true;scene.add(road);
 const dashMat=lineMat;
 for(let x=-235;x<240;x+=14){
  const dash=new THREE.Mesh(new THREE.PlaneGeometry(6,.16),dashMat);
  dash.rotation.x=-Math.PI/2;dash.position.set(x,.025,z);scene.add(dash);
 }
 const x=i*42;
 const cross=new THREE.Mesh(new THREE.PlaneGeometry(13,500),roadMat);
 cross.rotation.x=-Math.PI/2;cross.position.set(x,.006,0);cross.receiveShadow=true;scene.add(cross);
}
const buildingColors=[0xb8a58b,0xc6c0ae,0x9bacae,0xb1a0a0,0xd0b77e,0x7d9295,0xc1c5b8];
for(let gx=-4;gx<=4;gx++) for(let gz=-4;gz<=4;gz++){
 if(Math.abs(gx)%1===0 && Math.abs(gz)%1===0){
  const bx=gx*42+(gx<0?-12:12), bz=gz*42+(gz<0?-12:12);
  if(Math.abs(bx)<17 || Math.abs(bz)<17) continue;
  const w=12+Math.random()*10,d=12+Math.random()*10,h=8+Math.random()*28;
  const bmat=mat(buildingColors[Math.floor(Math.random()*buildingColors.length)]);
  const b=new THREE.Group(); b.position.set(bx,0,bz);scene.add(b);
  box(b,w,h,d,bmat,0,h/2,0);
  box(b,w+.5,.5,d+.5,mat(0x4a5150),0,h,0);
  // repeated windows on front face
  const winmat=mat(0x344b55,.35);
  for(let yy=3;yy<h-1;yy+=3.2) for(let xx=-w/2+1.4;xx<w/2-1;xx+=3){
   box(b,1.25,1.45,.08,winmat,xx,yy,d/2+.05);
  }
  // shopfront strip
  if(h<17) box(b,w*.75,2.2,.12,mat(0x354b52),0,2,d/2+.08);
 }
}
// Parks, trees, lamp posts
const trunk=mat(0x59412c), leaves=mat(0x315d3c);
for(let i=0;i<85;i++){
 const x=(Math.random()-.5)*390,z=(Math.random()-.5)*390;
 if(Math.abs((z/42)-Math.round(z/42))<.17 || Math.abs((x/42)-Math.round(x/42))<.17) continue;
 cylinder(scene,.28,.4,3,trunk,x,1.5,z,8);
 const crown=new THREE.Mesh(new THREE.IcosahedronGeometry(2.2,1),leaves);
 crown.position.set(x,4,z);crown.castShadow=true;scene.add(crown);
}
const lampMat=mat(0x252b2c), glowMat=new THREE.MeshBasicMaterial({color:0xffe4a3});
for(let x=-180;x<=180;x+=42) for(let z=-180;z<=180;z+=42){
 if(Math.random()>.55) continue;
 cylinder(scene,.12,.16,6,lampMat,x+8,3,z+8,8);
 box(scene,.9,.16,.25,lampMat,x+8.35,5.9,z+8);
 const bulb=new THREE.Mesh(new THREE.SphereGeometry(.18,8,8),glowMat);
 bulb.position.set(x+8.75,5.75,z+8);scene.add(bulb);
}

// Human-proportioned player, with articulated limbs (not a block/LEGO figure).
const player=new THREE.Group();scene.add(player);
const skin=mat(0x986b4c), shirt=mat(0x2e5660), pants=mat(0x29323c), shoes=mat(0x17191b), hair=mat(0x211b18);
const torso= new THREE.Group(); torso.position.y=1.18;player.add(torso);
const body=new THREE.Mesh(new THREE.CapsuleGeometry(.34,.58,5,10),shirt);
body.scale.set(1,.92,.72);body.castShadow=true;torso.add(body);
const neck=cylinder(torso,.095,.11,.18,skin,0,.47,0,10);
const head=new THREE.Mesh(new THREE.SphereGeometry(.235,16,14),skin);
head.position.set(0,.77,0);head.scale.set(.88,1.18,.92);head.castShadow=true;torso.add(head);
const hairCap=new THREE.Mesh(new THREE.SphereGeometry(.24,14,10,0,Math.PI*2,0,Math.PI*.52),hair);
hairCap.position.set(0,.88,0);torso.add(hairCap);
const eyeMat=new THREE.MeshBasicMaterial({color:0x171717});
for(const side of [-1,1]){
 const eye=new THREE.Mesh(new THREE.SphereGeometry(.025,8,8),eyeMat);
 eye.position.set(side*.085,.79,.195);torso.add(eye);
}
// limbs pivot at shoulders/hips; capsule limbs give natural tapered silhouette
function limb(parent, length, radius, material, x,y){
 const pivot=new THREE.Group();pivot.position.set(x,y,0);parent.add(pivot);
 const mesh=new THREE.Mesh(new THREE.CapsuleGeometry(radius,length*.72,4,8),material);
 mesh.position.y=-length*.42;mesh.castShadow=true;pivot.add(mesh);
 return pivot;
}
const arms=[limb(torso,.68,.105,shirt,-.39,.34),limb(torso,.68,.105,shirt,.39,.34)];
const legs=[limb(player,.82,.14,pants,-.17,.9),limb(player,.82,.14,pants,.17,.9)];
for(let i=0;i<2;i++){
 const foot=box(legs[i],.25,.13,.42,shoes,0,-.69,.09);
}
const hand1=new THREE.Mesh(new THREE.SphereGeometry(.105,10,8),skin);hand1.position.y=-.7;arms[0].add(hand1);
const hand2=hand1.clone();arms[1].add(hand2);
player.position.set(0,0,4);

// Detailed sedan model with four wheels, glass, lights and cabin.
function makeCar(color=0x9c3030){
 const car=new THREE.Group();
 const paint=mat(color,.35), glass=mat(0x182b35,.22), rubber=mat(0x151719), metal=mat(0x9ca5a8,.35);
 box(car,2.15,.62,4.35,paint,0,.78,0);
 box(car,1.82,.68,2.05,paint,0,1.35,-.18);
 // hood and trunk contours
 box(car,2.08,.13,1.05,paint,0,1.05,1.52);
 box(car,2.08,.13,.78,paint,0,1.05,-1.72);
 // windows
 box(car,1.68,.48,1.72,glass,0,1.43,-.18);
 box(car,1.73,.38,.12,paint,0,1.35,.72);
 // bumpers
 box(car,2.18,.18,.16,metal,0,.62,2.18);
 box(car,2.18,.18,.16,metal,0,.62,-2.18);
 for(const side of [-1,1]){
  for(const z of [-1.35,1.35]){
   const wheel=new THREE.Mesh(new THREE.CylinderGeometry(.43,.43,.22,18),rubber);
   wheel.rotation.z=Math.PI/2;wheel.position.set(side*1.08,.48,z);wheel.castShadow=true;car.add(wheel);
   const hub=new THREE.Mesh(new THREE.CylinderGeometry(.2,.2,.235,12),metal);
   hub.rotation.z=Math.PI/2;hub.position.copy(wheel.position);car.add(hub);
  }
  box(car,.09,.12,.48,mat(0xe8e0c4),side*.78,.86,2.12);
  box(car,.09,.12,.48,mat(0xc63827),side*.78,.86,-2.12);
  box(car,.06,.42,1.05,paint,side*1.08,1.25,-.15);
 }
 // steering wheel visible through windshield
 const steering=new THREE.Mesh(new THREE.TorusGeometry(.19,.035,8,16),rubber);
 steering.position.set(-.48,1.28,.55);steering.rotation.x=Math.PI/2;car.add(steering);
 car.userData.speed=0;car.userData.steering=0;
 return car;
}
const cars=[];
const carSpots=[[-7,0,-7,0xc23d32],[8,0,14,0x315d91],[32,0,-30,0xd2a43c],[-48,0,28,0x47785b],[55,0,52,0x777b83]];
for(const [x,y,z,c] of carSpots){const car=makeCar(c);car.position.set(x,0,z);scene.add(car);cars.push(car)}
let activeCar=null, started=false, paused=false, jumping=0, jumpVelocity=0;
const keys={};
const message=document.querySelector("#message");
const start=document.querySelector("#start"), pause=document.querySelector("#pause");
function setMessage(t){message.textContent=t}
function keyName(e){return e.key.toLowerCase()===" "?" ":e.key.toLowerCase()}
addEventListener("keydown",e=>{const k=keyName(e);keys[k]=true;if([" ","arrowup","arrowdown","arrowleft","arrowright"].includes(k))e.preventDefault();if(k==="e")toggleCar();if(k==="escape")togglePause()});
addEventListener("keyup",e=>keys[keyName(e)]=false);
document.querySelectorAll("[data-key]").forEach(btn=>{
 const k=btn.dataset.key;
 const down=e=>{e.preventDefault();keys[k]=true};
 const up=e=>{e.preventDefault();keys[k]=false};
 btn.addEventListener("pointerdown",down);btn.addEventListener("pointerup",up);
 btn.addEventListener("pointercancel",up);btn.addEventListener("pointerleave",up);
});
document.querySelector("#enterCar").addEventListener("click",toggleCar);
function toggleCar(){
 if(!started||paused)return;
 if(activeCar){activeCar.userData.speed=0;activeCar=null;setMessage("On foot — explore the city");return}
 let nearest=null,dist=5;
 for(const c of cars){const d=c.position.distanceTo(player.position);if(d<dist){dist=d;nearest=c}}
 if(nearest){activeCar=nearest;setMessage("Driving — use WASD or arrow keys")}
 else setMessage("Move closer to a parked car to enter");
}
function togglePause(){if(!started)return;paused=!paused;pause.classList.toggle("hidden",!paused)}
document.querySelector("#pauseBtn").onclick=togglePause;
document.querySelector("#resumeBtn").onclick=togglePause;
document.querySelector("#startBtn").onclick=()=>{started=true;start.classList.add("hidden");setMessage("Explore the city — find a car!")};
const clock=new THREE.Clock();
const forward=new THREE.Vector3(), desiredCamera=new THREE.Vector3();
let playerYaw=0;
function update(dt){
 if(!started||paused)return;
 const forwardInput=(keys.w||keys.arrowup?1:0)-(keys.s||keys.arrowdown?1:0);
 const sideInput=(keys.d||keys.arrowright?1:0)-(keys.a||keys.arrowleft?1:0);
 if(activeCar){
  const car=activeCar;
  let speed=car.userData.speed;
  speed+=forwardInput*dt*15;
  speed*=Math.pow(.985,dt*60);
  speed=THREE.MathUtils.clamp(speed,-9,22);
  car.userData.speed=speed;
  car.rotation.y-=sideInput*dt*(.9+Math.abs(speed)*.035)*Math.sign(speed||1);
  car.position.x+=Math.sin(car.rotation.y)*speed*dt;
  car.position.z+=Math.cos(car.rotation.y)*speed*dt;
  player.position.copy(car.position);player.position.y=0;
  playerYaw=car.rotation.y;
 }else{
  const moving=forwardInput!==0||sideInput!==0;
  const speed=keys.shift?8.2:4.8;
  if(moving){
   const camYaw=camera.rotation.y;
   const dir=new THREE.Vector3(sideInput,0,-forwardInput).normalize();
   dir.applyAxisAngle(new THREE.Vector3(0,1,0),camYaw);
   player.position.addScaledVector(dir,speed*dt);
   playerYaw=Math.atan2(dir.x,dir.z);
  }
  if(keys[" "]&&player.position.y<=.01){jumpVelocity=6.3}
  jumpVelocity-=17*dt;player.position.y=Math.max(0,player.position.y+jumpVelocity*dt);
  if(player.position.y===0)jumpVelocity=0;
  player.rotation.y=playerYaw;
  const swing=moving?Math.sin(clock.elapsedTime*11)*.65:0;
  legs[0].rotation.x=swing;legs[1].rotation.x=-swing;
  arms[0].rotation.x=-swing*.75;arms[1].rotation.x=swing*.75;
  torso.rotation.z=moving?sideInput*.035:0;
 }
 // keep player within the designed city
 player.position.x=THREE.MathUtils.clamp(player.position.x,-235,235);
 player.position.z=THREE.MathUtils.clamp(player.position.z,-235,235);
 const focus=activeCar?activeCar.position:player.position;
 const yaw=activeCar?activeCar.rotation.y:playerYaw;
 desiredCamera.set(focus.x-Math.sin(yaw)*8,focus.y+5.2,focus.z-Math.cos(yaw)*8);
 camera.position.lerp(desiredCamera,1-Math.pow(.001,dt));
 camera.lookAt(focus.x,focus.y+1.2,focus.z);
}
function animate(){
 requestAnimationFrame(animate);
 const dt=Math.min(clock.getDelta(),.04);
 update(dt);renderer.render(scene,camera);
}
animate();
addEventListener("resize",()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)});
