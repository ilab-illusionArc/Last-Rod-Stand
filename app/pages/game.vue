<template>
  <div class="wrap">
    <canvas ref="c"></canvas>

    <div class="hud">
      <div class="title">Last Rod Standing</div>
      <div class="sub">Tap <b>Space</b> / Click rapidly</div>

      <div class="bar">
        <div class="label">
          Bend <span class="hint">(Pressure)</span>
        </div>
        <div class="meter">
          <div class="fill" :style="bendStyle"></div>
        </div>
      </div>

      <div class="bar">
        <div class="label">
          Fracture <span class="hint">(Damage)</span>
        </div>
        <div class="meter">
          <div class="fill2" :style="fracStyle"></div>
        </div>
      </div>

      <div class="sub" v-if="mode === 'play'">
        Keep pressure in <b>yellow</b> zone and tap fast to push into <b>red</b> to snap
      </div>
      <div class="sub" v-else-if="mode === 'broken'"><b>Broken!</b> Press Restart</div>
      <div class="sub tiny">Sprite: <b>{{ spriteStatus }}</b></div>
    </div>

    <div class="overlay" v-if="mode !== 'play'">
      <div class="card">
        <div class="h" v-if="mode === 'ready'">Break Test</div>
        <div class="h" v-if="mode === 'broken'">SNAPPED ✅</div>

        <div class="p" v-if="mode === 'ready'">
          Akij Ispat is tough. Build pressure + rapid taps to reach the red zone and snap.
        </div>
        <div class="p" v-if="mode === 'broken'">
          Nice. You snapped the rod! Akij Ispat rods are designed to withstand high stress,
          but with enough pressure and damage, even they can break.
        </div>

        <button class="btn" v-if="mode === 'ready'" @click="start">Start</button>
        <button class="btn" v-else @click="restart">Restart</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, onBeforeUnmount, computed } from "vue";

const c = ref(null);
let ctx, raf = 0;

let rodImg = null;
const spriteStatus = ref("Loading...");

const mode = ref("ready"); // ready | play | broken

// ===== Tunables (kept in your style) =====
const S = reactive({
  w: 0,
  h: 0,
  dpr: 1,
  arenaR: 0,

  // rod
  rodLen: 0,
  rodThick: 34,

  // sprite slicing
  slices: 40,
  spriteScale: 10,
  sliceOverlap: 1.55,

  // elastic bend (spring)
  bend: 0,
  bendVel: 0,
  recover: 1.10,
  damping: 4.7,

  // tap behavior (NO HOLD)
  tapImpulse: 0.28,
  tapCooldown: 0.08,
  tapCoolLeft: 0,

  // fracture
  fracture: 0,
  fracGrow: 0.55,
  fracRecover: 0.10,

  // tap rate estimation (for fracture)
  tapWindow: 0.38,
  tapTimes: [],

  // breaking threshold (we will break by PRESSURE reaching red)
  breakAt: 1.0,
  brokenTime: 0,
  shake: 0,

  // particles
  sparks: [],
  burstPieces: [],
  lastTs: 0
});

const bendPct = computed(() => Math.round(S.bend * 100));
const fracPct = computed(() => Math.round(Math.min(1, S.fracture) * 100));

// ===== NEW: unified pressure (0..1) that drives color + breaking =====
// pressure comes mostly from bend, plus a bit from fracture (feels like "damage under pressure")
const pressure = computed(() => {
  return Math.min(1, S.bend * 0.75 + Math.min(1, S.fracture) * 0.25);
});
const pressurePct = computed(() => Math.round(pressure.value * 100));

// ===== NEW: meter styles with green->yellow->red indicator =====
const bendStyle = computed(() => ({
  width: bendPct.value + "%",
  background: `linear-gradient(90deg,
    #22c55e 0%,
    #a3e635 35%,
    #facc15 60%,
    #f97316 78%,
    #ef4444 100%)`
}));

const fracStyle = computed(() => ({
  width: fracPct.value + "%",
  background: `linear-gradient(90deg,
    #22c55e 0%,
    #a3e635 35%,
    #facc15 60%,
    #f97316 78%,
    #ef4444 100%)`
}));

function clamp(v, a, b) { return Math.max(a, Math.min(b, v)); }
function lerp(a, b, t) { return a + (b - a) * t; }

function resize() {
  if (!c.value) return;

  S.dpr = Math.max(1, window.devicePixelRatio || 1);
  S.w = window.innerWidth;
  S.h = window.innerHeight;

  c.value.width = Math.floor(S.w * S.dpr);
  c.value.height = Math.floor(S.h * S.dpr);
  c.value.style.width = S.w + "px";
  c.value.style.height = S.h + "px";

  ctx = c.value.getContext("2d");
  ctx.setTransform(S.dpr, 0, 0, S.dpr, 0, 0);

  S.arenaR = Math.min(S.w, S.h) * 0.28;

  // keep your current values
  S.rodLen = (S.arenaR * 2) * 0.78;
  S.rodThick = Math.max(20, Math.min(42, S.w * 0.035));
}

function loadSprite() {
  return new Promise((resolve, reject) => {
    const im = new Image();
    im.onload = () => resolve(im);
    im.onerror = reject;
    im.src = "/sprites/ispat.png";
  });
}

function drawArena() {
  ctx.fillStyle = "#0b0f17";
  ctx.fillRect(0, 0, S.w, S.h);

  const g = ctx.createRadialGradient(
    S.w * 0.5, S.h * 0.55, 10,
    S.w * 0.5, S.h * 0.55, S.arenaR * 2
  );
  g.addColorStop(0, "rgba(255,255,255,0.04)");
  g.addColorStop(1, "rgba(0,0,0,0)");
  ctx.fillStyle = g;
  ctx.fillRect(0, 0, S.w, S.h);

  ctx.strokeStyle = "rgba(231,238,252,0.35)";
  ctx.lineWidth = 4;
  ctx.beginPath();
  ctx.arc(S.w * 0.5, S.h * 0.55, S.arenaR, 0, Math.PI * 2);
  ctx.stroke();

  ctx.strokeStyle = "rgba(231,238,252,0.10)";
  ctx.lineWidth = 14;
  ctx.beginPath();
  ctx.arc(S.w * 0.5, S.h * 0.55, S.arenaR - 10, 0, Math.PI * 2);
  ctx.stroke();

  // NEW: small pressure indicator text (optional but helpful)
  ctx.fillStyle = "rgba(231,238,252,0.85)";
  ctx.font = "14px system-ui";
  ctx.fillText(`Pressure: ${pressurePct.value}% (red = break)`, 16, 28);
}

// ===== Smooth C-bend =====
function curvePointAt(t) {
  const cx = S.w * 0.5;
  const cy = S.h * 0.55;
  const half = S.rodLen / 2;

  const x0 = cx, y0 = cy - half;
  const x2 = cx, y2 = cy + half;

  const curve = (S.arenaR * 0.85) * S.bend;
  const x1 = cx + curve;
  const y1 = cy;

  const xa = lerp(x0, x1, t);
  const ya = lerp(y0, y1, t);
  const xb = lerp(x1, x2, t);
  const yb = lerp(y1, y2, t);

  return { x: lerp(xa, xb, t), y: lerp(ya, yb, t), cx, cy };
}

function getCurvePolyline() {
  const pts = [];
  const N = 48;
  for (let i = 0; i <= N; i++) pts.push(curvePointAt(i / N));
  return pts;
}

// ===== Sprite slicing draw =====
function drawRodSliced() {
  if (!rodImg) return;

  const pts = getCurvePolyline();
  const mid = pts[Math.floor(pts.length / 2)];
  const cx = mid.cx, cy = mid.cy;

  const shakeMag = S.shake;
  const sx = (Math.random() - 0.5) * shakeMag;
  const sy = (Math.random() - 0.5) * shakeMag;

  ctx.save();
  ctx.translate(sx, sy);

  ctx.lineCap = "round";
  ctx.lineJoin = "round";
  ctx.strokeStyle = "rgba(0,0,0,0.45)";
  ctx.lineWidth = S.rodThick + 18;
  ctx.beginPath();
  ctx.moveTo(pts[0].x, pts[0].y);
  for (let i = 1; i < pts.length; i++) ctx.lineTo(pts[i].x, pts[i].y);
  ctx.stroke();

  const img = rodImg;
  const segCount = S.slices;

  const baseSliceH = S.rodLen / segCount;
  const sliceH = baseSliceH * S.sliceOverlap;
  const sliceW = S.rodThick * S.spriteScale;

  const safeTop = Math.floor(img.height * 0.06);
  const safeBottom = Math.floor(img.height * 0.94);
  const safeH = safeBottom - safeTop;
  const shBase = safeH / segCount;

  for (let i = 0; i < segCount; i++) {
    const t = i / (segCount - 1);
    const p = curvePointAt(t);
    const p2 = curvePointAt(Math.min(1, t + 1 / (segCount - 1)));

    const dx = p2.x - p.x;
    const dy = p2.y - p.y;
    const ang = Math.atan2(dy, dx) + Math.PI / 2;

    const sySrc = Math.floor(safeTop + i * shBase);
    const shSrc = Math.ceil(shBase + 2);

    ctx.save();
    ctx.translate(p.x, p.y);
    ctx.rotate(ang);
    ctx.globalAlpha = 1;

    ctx.drawImage(
      img,
      0, sySrc, img.width, shSrc,
      -sliceW / 2, -sliceH / 2,
      sliceW, sliceH
    );

    ctx.restore();
  }

  // stress glow (based on pressure)
  const stressAlpha = 0.06 + pressure.value * 0.35;
  ctx.fillStyle = `rgba(255,255,255,${stressAlpha})`;
  ctx.beginPath();
  ctx.arc(cx, cy, Math.max(10, S.rodThick * 0.6), 0, Math.PI * 2);
  ctx.fill();

  ctx.restore();
}

// ===== Sparks =====
function spawnSparks(x, y, amount = 24) {
  for (let i = 0; i < amount; i++) {
    const a = Math.random() * Math.PI * 2;
    const sp = 90 + Math.random() * 300;
    S.sparks.push({
      x,
      y,
      vx: Math.cos(a) * sp,
      vy: Math.sin(a) * sp - 60,
      life: 0.35 + Math.random() * 0.35
    });
  }
}

function drawSparks(dt) {
  for (let i = S.sparks.length - 1; i >= 0; i--) {
    const p = S.sparks[i];
    p.life -= dt;
    if (p.life <= 0) { S.sparks.splice(i, 1); continue; }
    p.vy += 520 * dt;
    p.x += p.vx * dt;
    p.y += p.vy * dt;

    const a = clamp(p.life / 0.7, 0, 1);
    ctx.fillStyle = `rgba(255,255,255,${0.65 * a})`;
    ctx.beginPath();
    ctx.arc(p.x, p.y, 2.2, 0, Math.PI * 2);
    ctx.fill();
  }
}

// ===== Slice-burst breaking animation =====
function burstRodSlices() {
  if (!rodImg) return;

  const img = rodImg;
  const segCount = S.slices;

  const baseSliceH = S.rodLen / segCount;
  const sliceH = baseSliceH * S.sliceOverlap;
  const sliceW = S.rodThick * S.spriteScale;

  const safeTop = Math.floor(img.height * 0.06);
  const safeBottom = Math.floor(img.height * 0.94);
  const safeH = safeBottom - safeTop;
  const shBase = safeH / segCount;

  const centerX = S.w * 0.5;
  const centerY = S.h * 0.55;

  S.burstPieces = [];
  for (let i = 0; i < segCount; i++) {
    const t = i / (segCount - 1);
    const p = curvePointAt(t);
    const p2 = curvePointAt(Math.min(1, t + 1 / (segCount - 1)));

    const dx = p2.x - p.x;
    const dy = p2.y - p.y;
    const baseAng = Math.atan2(dy, dx) + Math.PI / 2;

    const sySrc = Math.floor(safeTop + i * shBase);
    const shSrc = Math.ceil(shBase + 2);

    const ox = p.x - centerX;
    const oy = p.y - centerY;
    const d = Math.max(1, Math.hypot(ox, oy));
    const nx = ox / d;
    const ny = oy / d;

    const kick = 280 + Math.random() * 640;
    const swirl = (Math.random() - 0.5) * 280;

    const vx = nx * kick + (-ny) * swirl;
    const vy = ny * kick + (nx) * swirl - (160 + Math.random() * 220);

    S.burstPieces.push({
      x: p.x,
      y: p.y,
      vx,
      vy,
      a: baseAng,
      va: (Math.random() - 0.5) * 10,
      sx: 0,
      sy: sySrc,
      sw: img.width,
      sh: shSrc,
      dw: sliceW,
      dh: sliceH,
      life: 0.9 + Math.random() * 0.35
    });
  }
}

function updateBurstPieces(dt) {
  for (let i = S.burstPieces.length - 1; i >= 0; i--) {
    const p = S.burstPieces[i];
    p.life -= dt;
    if (p.life <= 0) { S.burstPieces.splice(i, 1); continue; }

    p.vy += 920 * dt;
    p.x += p.vx * dt;
    p.y += p.vy * dt;
    p.a += p.va * dt;

    p.vx *= (1 - 1.8 * dt);
    p.vy *= (1 - 0.6 * dt);
    p.va *= (1 - 1.2 * dt);
  }
}

function drawBurstPieces() {
  if (!rodImg || !S.burstPieces.length) return;

  const shakeMag = S.shake;
  const sx = (Math.random() - 0.5) * shakeMag;
  const sy = (Math.random() - 0.5) * shakeMag;

  ctx.save();
  ctx.translate(sx, sy);

  for (const p of S.burstPieces) {
    const a = clamp(p.life / 1.2, 0, 1);
    ctx.save();
    ctx.translate(p.x, p.y);
    ctx.rotate(p.a);
    ctx.globalAlpha = 0.95 * a;

    ctx.drawImage(
      rodImg,
      p.sx, p.sy, p.sw, p.sh,
      -p.dw / 2, -p.dh / 2,
      p.dw, p.dh
    );

    ctx.restore();
  }

  ctx.globalAlpha = 1;
  ctx.restore();
}

// ===== INPUT =====
function onKeyDown(e) {
  if (e.code !== "Space") return;
  e.preventDefault();
  if (e.repeat) return;
  registerTap(performance.now() / 1000);
}
function onPointerDown() {
  registerTap(performance.now() / 1000);
}

function registerTap(nowSec) {
  if (mode.value !== "play") return;
  if (S.tapCoolLeft > 0) return;

  S.bendVel += S.tapImpulse;

  S.tapTimes.push(nowSec);
  const cutoff = nowSec - S.tapWindow;
  while (S.tapTimes.length && S.tapTimes[0] < cutoff) S.tapTimes.shift();

  S.tapCoolLeft = S.tapCooldown;
}

// ===== Update loop =====
function update(dt, nowSec) {
  S.tapCoolLeft = Math.max(0, S.tapCoolLeft - dt);

  if (mode.value === "play") {
    // spring
    S.bendVel += (-S.recover * S.bend - S.damping * S.bendVel) * dt;
    S.bend += S.bendVel * dt;
    S.bend = clamp(S.bend, 0, 1);

    // fracture (damage)
    const tps = S.tapTimes.length / S.tapWindow;
    const bendGate = clamp((S.bend - 0.22) / 0.78, 0, 1);
    const rateGate = clamp((tps - 2.2) / 7.5, 0, 1);

    const grow = S.fracGrow * bendGate * rateGate;
    const heal = S.fracRecover * (1 - bendGate);

    S.fracture += (grow - heal) * dt;
    S.fracture = clamp(S.fracture, 0, 1.2);

    // shake based on pressure
    S.shake = lerp(S.shake, pressure.value * 7, 0.10);

    // ✅ BREAK CONDITION: pressure reaches red zone
    // You can change threshold: 0.92 = start of "red"
    const redThreshold = 0.92;
    if (pressure.value >= redThreshold) {
      mode.value = "broken";
      S.brokenTime = 0;
      S.shake = 16;

      burstRodSlices();
      spawnSparks(S.w * 0.5, S.h * 0.55, 56);
    }
  } else if (mode.value === "broken") {
    S.brokenTime += dt;
    S.shake = lerp(S.shake, 0, 0.08);
    updateBurstPieces(dt);
  } else {
    // ready
    S.bend = lerp(S.bend, 0, 0.10);
    S.bendVel = lerp(S.bendVel, 0, 0.10);
    S.fracture = lerp(S.fracture, 0, 0.10);
    S.shake = lerp(S.shake, 0, 0.10);
  }

  const cutoff = nowSec - S.tapWindow;
  while (S.tapTimes.length && S.tapTimes[0] < cutoff) S.tapTimes.shift();
}

function render(dt) {
  drawArena();

  if (mode.value === "broken") {
    drawBurstPieces();
    drawSparks(dt);
  } else {
    drawRodSliced();
  }
}

function loop(ts) {
  if (!S.lastTs) S.lastTs = ts;
  const dt = Math.min(0.033, (ts - S.lastTs) / 1000);
  S.lastTs = ts;

  const nowSec = ts / 1000;
  update(dt, nowSec);
  render(dt);

  raf = requestAnimationFrame(loop);
}

// ===== UI buttons =====
function start() {
  mode.value = "play";
  S.lastTs = 0;
}
function restart() {
  mode.value = "ready";
  S.bend = 0;
  S.bendVel = 0;
  S.fracture = 0;
  S.tapTimes = [];
  S.tapCoolLeft = 0;
  S.brokenTime = 0;
  S.shake = 0;
  S.sparks = [];
  S.burstPieces = [];
  S.lastTs = 0;
}

onMounted(async () => {
  resize();
  window.addEventListener("resize", resize);
  window.addEventListener("keydown", onKeyDown);
  window.addEventListener("pointerdown", onPointerDown, { passive: true });

  try {
    rodImg = await loadSprite();
    spriteStatus.value = `Loaded (${rodImg.width}x${rodImg.height})`;
  } catch (e) {
    console.error(e);
    spriteStatus.value = "FAILED (check public/sprites/ispat.png)";
  }

  raf = requestAnimationFrame(loop);
});

onBeforeUnmount(() => {
  window.removeEventListener("resize", resize);
  window.removeEventListener("keydown", onKeyDown);
  window.removeEventListener("pointerdown", onPointerDown);
  cancelAnimationFrame(raf);
});
</script>

<style scoped>
.wrap { position: fixed; inset: 0; overflow: hidden; background: #0b0f17; }
canvas { display: block; }

.hud{
  position: fixed;
  left: 12px; top: 12px;
  width: min(340px, calc(100vw - 24px));
  padding: 10px 12px;
  border-radius: 14px;
  background: rgba(16,24,39,0.78);
  backdrop-filter: blur(8px);
  color: #e7eefc;
  font: 14px system-ui;
}
.title { font-weight: 900; margin-bottom: 6px; }
.sub { opacity: 0.9; font-size: 12px; margin-top: 6px; }
.tiny { opacity: 0.85; font-size: 11px; }
.hint { opacity: 0.7; font-weight: 600; font-size: 11px; margin-left: 6px; }

.bar { margin-top: 10px; }
.label { font-size: 12px; opacity: 0.95; margin-bottom: 4px; }
.meter{
  height: 12px;
  border-radius: 999px;
  background: rgba(231,238,252,0.12);
  overflow: hidden;
  position: relative;
}
.meter::after{
  /* subtle "danger zone" marker near red */
  content: "";
  position: absolute;
  left: 92%;
  top: 0;
  bottom: 0;
  width: 2px;
  background: rgba(255,255,255,0.55);
}
.fill, .fill2{
  height: 100%;
  width: 0%;
  border-radius: 999px;
}

.overlay{
  position: fixed; inset: 0;
  display: grid; place-items: center;
  background: rgba(0,0,0,0.45);
}
.card{
  width: min(380px, calc(100vw - 32px));
  padding: 16px;
  border-radius: 16px;
  background: rgba(16,24,39,0.92);
  color: #e7eefc;
  font: 14px system-ui;
}
.h{ font-size: 18px; font-weight: 900; margin-bottom: 6px; }
.p{ opacity: 0.9; margin-bottom: 12px; }
.btn{
  width: 100%;
  border: 0;
  border-radius: 12px;
  padding: 12px 14px;
  font-weight: 900;
  background: #e7eefc;
  color: #0b0f17;
}
</style>
