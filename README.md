# KGL
DESCRIP
# RETROLENS - efek gestur tangan (Google Colab)
# Jalankan sel ini, lalu klik "Mulai Kamera" dan pilih Allow.
from IPython.display import HTML, display

KODE = r"""
<div id="rl" style="font-family:sans-serif;max-width:880px">
  <div style="margin-bottom:8px">
    <button data-a="start" style="padding:8px 16px;background:#f5c542;border:0;border-radius:6px;font-weight:bold;cursor:pointer">▶ Mulai Kamera</button>
    <button data-a="stop" style="padding:8px 16px;border:0;border-radius:6px;cursor:pointer">■ Stop</button>
    <span data-a="status" style="margin-left:10px;color:#888">Klik "Mulai Kamera"</span>
  </div>
  <canvas width="640" height="480" style="width:100%;background:#111;border-radius:10px"></canvas>
  <div style="margin-top:8px;font-size:13px;color:#888">Tes efek tanpa gestur:
    <button data-t="badai">⛈ Badai</button> <button data-t="love">💖 Love</button>
    <button data-t="disko">🪩 Disko</button> <button data-t="petir">⚡ Petir</button>
    <button data-t="api">🔥 Aura</button> <button data-t="">Auto</button>
  </div>
</div>
<script>
(() => {
// ================= PENGATURAN =================
const TAHAN = 0.25;          // detik gestur harus ditahan
const LEPAS = 0.6;           // detik efek tetap menyala setelah gestur hilang
const AURA_MAX = 2.5;        // detik dua telapak ditahan sampai aura maksimal
const JUMLAH_HUJAN = 450;    // butir hujan (MAX = 2x)
const MAKS_HATI = 90;
const VOLUME = 0.5;
const BPM = 124;
const LABEL_TANGAN = true;
const GUNCANG = true;
// ==============================================
const VER = '0.10.14';
const CDN = `https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@${VER}`;
const MODEL = 'https://storage.googleapis.com/mediapipe-models/';
const root = document.getElementById('rl');
const cv = root.querySelector('canvas'), g = cv.getContext('2d');
const status = root.querySelector('[data-a=status]');
const mk = () => document.createElement('canvas');
const back = mk(), bg = back.getContext('2d');
const maskC = mk(), mg = maskC.getContext('2d');
const auraC = mk(), ag = auraC.getContext('2d');
let W = 640, H = 480, video, stream, hands, seg, running = false, session = 0;
let tangan = [], adaMask = false, paksa = '', frameNo = 0;

// ---------- deteksi gestur ----------
function klasifikasi(lm, w, h) {
  const d = (a, b) => Math.hypot((lm[a].x-lm[b].x)*w, (lm[a].y-lm[b].y)*h);
  const P = d(0, 9) || 1;
  const up = (tip, pip) => d(0, tip) > d(0, pip) * 1.15;
  const t = d(4, 17) / P > 1.2 && d(4, 5) / P > 0.5;
  const i = up(8,6), m = up(12,10), r = up(16,14), k = up(20,18);
  const jari = ['Jempol','Telunjuk','Tengah','Manis','Kelingking'].filter((_, n) => [t,i,m,r,k][n]);
  let nama = '';
  if (i && m && r && k) nama = 'Telapak';
  else if (i && k && !m && !r) nama = 'Metal';
  else if (!m && !r && !k && d(4,8)/P < 0.4 && d(8,0)/P > 0.95) nama = 'Love';
  else if (!i && !m && !r && !k && d(4,17)/P > 1.0 && (lm[4].y-lm[2].y)*h > 0.35*P) nama = 'Jempol bawah';
  else if (i && !m && !r && !k && (lm[5].y-lm[8].y)*h > 0.5*P) nama = 'Telunjuk atas';
  if (nama === 'Jempol bawah') return {nama, jari: ['Jempol']};
  if (nama === 'Love') return {nama, jari: ['Jempol','Telunjuk']};
  return {nama, jari};
}
function efekDari(ts) {
  const n = x => ts.filter(t => t.nama === x).length;
  if (n('Telapak') >= 2) return ['api', 2];
  for (const [ges, ef] of [['Metal','disko'],['Love','love'],['Jempol bawah','badai'],['Telunjuk atas','petir']])
    if (n(ges)) return [ef, n(ges)];
  return ['', 0];
}
let aktif = '', kuat = 1, calon = '', calonSejak = 0, terakhir = 0, mulaiEfek = 0;
function perbaruiEfek(now) {
  let [e, n] = paksa ? [paksa, 2] : efekDari(tangan);
  if (e !== calon) { calon = e; calonSejak = now; }
  if (e && e === aktif) { terakhir = now; kuat = n; }
  else if (e && now - calonSejak > TAHAN) { aktif = e; kuat = n; terakhir = mulaiEfek = now; }
  else if (aktif && now - terakhir > LEPAS) aktif = '';
}

// ---------- suara (dibuat langsung, tanpa file) ----------
let ac, master, noiseBuf, nextBeat = 0, beat = 0, hujanG;
function initAudio() {
  ac = new AudioContext();
  master = ac.createGain(); master.gain.value = VOLUME; master.connect(ac.destination);
  noiseBuf = ac.createBuffer(1, ac.sampleRate*2, ac.sampleRate);
  const a = noiseBuf.getChannelData(0); for (let j=0;j<a.length;j++) a[j] = Math.random()*2-1;
  const s = ac.createBufferSource(); s.buffer = noiseBuf; s.loop = true;
  const f = ac.createBiquadFilter(); f.frequency.value = 1800;
  hujanG = ac.createGain(); hujanG.gain.value = 0;
  s.connect(f); f.connect(hujanG); hujanG.connect(master); s.start();
}
function nada(freq, t, dur, vol, type='sine') {
  const o = ac.createOscillator(), v = ac.createGain();
  o.type = type; o.frequency.value = freq;
  v.gain.setValueAtTime(vol, t); v.gain.exponentialRampToValueAtTime(.001, t+dur);
  o.connect(v); v.connect(master); o.start(t); o.stop(t+dur);
}
function desis(t, dur, vol, freq) {
  const s = ac.createBufferSource(), f = ac.createBiquadFilter(), v = ac.createGain();
  s.buffer = noiseBuf; f.frequency.value = freq;
  v.gain.setValueAtTime(vol, t); v.gain.exponentialRampToValueAtTime(.001, t+dur);
  s.connect(f); f.connect(v); v.connect(master); s.start(t); s.stop(t+dur);
}
function musik() {
  if (!ac) return;
  const t = ac.currentTime;
  hujanG.gain.setTargetAtTime(aktif === 'badai' ? .25 : 0, t, .2);
  if (!aktif || aktif === 'badai') return;
  if (nextBeat < t) nextBeat = t;
  while (nextBeat < t + .1) {
    if (aktif === 'disko') {
      nada(55, nextBeat, .25, .8); desis(nextBeat + 30/BPM, .08, .2, 9000);
      nada([110,110,131,98][(beat>>2)%4], nextBeat + 30/BPM, .18, .15, 'sawtooth');
      nextBeat += 60/BPM;
    } else if (aktif === 'love') {
      nada([523,659,784,1047,784,659][beat%6], nextBeat, .5, .15); nextBeat += .28;
    } else if (aktif === 'petir') {
      desis(nextBeat, .12, .25, 5000); nextBeat += .1 + Math.random()*.2;
    } else {
      desis(nextBeat, .5, .25, 500); nextBeat += .25;
    }
    beat++;
  }
}

// ---------- efek visual ----------
let hujan = [], hati = [], bara = [], kilat = [], flash = 0, nextPetir = 0;
const R = (a, b) => a + Math.random()*(b-a);
const titik = (t, n) => [(1 - t.lm[n].x)*W, t.lm[n].y*H];
function ujung(n, filter) {
  const ts = tangan.filter(t => !filter || t.nama === filter);
  return ts.length ? ts.map(t => titik(t, n)) : [[W*.28, H*.5], [W*.72, H*.5]];
}
function sambar(c, x1, y1, x2, y2, lebar) {
  let p = [[x1,y1],[x2,y2]], off = Math.hypot(x2-x1, y2-y1)*.18;
  for (let l=0;l<5;l++, off/=2) {
    const q = [p[0]];
    for (let j=1;j<p.length;j++) q.push([(p[j-1][0]+p[j][0])/2+R(-off,off), (p[j-1][1]+p[j][1])/2+R(-off,off)], p[j]);
    p = q;
  }
  c.save(); c.globalCompositeOperation = 'lighter'; c.lineJoin = 'round';
  for (const [w, col] of [[lebar*6,'rgba(90,140,255,.15)'],[lebar*2.5,'rgba(170,210,255,.45)'],[lebar,'#fff']]) {
    c.strokeStyle = col; c.lineWidth = w; c.beginPath();
    p.forEach(([x,y]) => c.lineTo(x,y)); c.stroke();
  }
  c.restore();
}
function gambarHati(c, x, y, s, warna) {
  c.fillStyle = warna; c.beginPath(); c.moveTo(x, y+s*.9);
  c.bezierCurveTo(x-s*1.4, y, x-s*.7, y-s, x, y-s*.25);
  c.bezierCurveTo(x+s*.7, y-s, x+s*1.4, y, x, y+s*.9); c.fill();
}
function latar(now, dt) {
  bg.clearRect(0,0,W,H);
  if (aktif === 'badai') {
    bg.fillStyle = 'rgba(10,15,35,.6)'; bg.fillRect(0,0,W,H);
    if (now > nextPetir) {
      kilat.push({x: R(0,W), t: .25}); flash = .7; nextPetir = now + R(.5, 1.8)/kuat;
      if (ac) desis(ac.currentTime, 1.4, .9, 250);
    }
    for (const k of kilat) { sambar(bg, k.x, 0, k.x + R(-120,120), H*R(.55,1), 2.5); k.t -= dt; }
    kilat = kilat.filter(k => k.t > 0);
  } else if (aktif === 'love') {
    const gr = bg.createRadialGradient(W/2,H/2,20, W/2,H/2,W*.75);
    gr.addColorStop(0,'rgba(255,190,225,.55)'); gr.addColorStop(1,'rgba(255,60,160,.65)');
    bg.fillStyle = gr; bg.fillRect(0,0,W,H);
  } else if (aktif === 'disko') {
    bg.fillStyle = 'rgba(8,0,20,.65)'; bg.fillRect(0,0,W,H);
    bg.save(); bg.globalCompositeOperation = 'lighter';
    const src = [[0,0],[W,0],[0,H],[W,H],[W/2,0]];
    src.forEach(([x,y], s) => { for (let j=0;j<6*kuat;j++) {
      const a = Math.atan2(H/2-y, W/2-x) + Math.sin(now*.9+s*2)*.45 + (j-3*kuat)*.11;
      bg.strokeStyle = `hsla(${(s*72+now*60+j*8)%360},100%,58%,.55)`; bg.lineWidth = 2.5;
      bg.beginPath(); bg.moveTo(x,y); bg.lineTo(x+Math.cos(a)*W*2, y+Math.sin(a)*W*2); bg.stroke();
    }});
    for (let j=0;j<5;j++) {
      const x = W*(j/4) + Math.sin(now*.5+j)*40, gr = bg.createRadialGradient(x,H,0,x,H,H*.45);
      gr.addColorStop(0,`hsla(${(j*70+now*40)%360},80%,70%,.3)`); gr.addColorStop(1,'transparent');
      bg.fillStyle = gr; bg.fillRect(0,0,W,H);
    }
    bg.restore();
  } else if (aktif === 'api') {
    const lv = Math.min(1, (now - mulaiEfek)/AURA_MAX);
    bg.fillStyle = `rgba(30,0,0,${.3+.35*lv})`; bg.fillRect(0,0,W,H);
    bg.save(); bg.globalCompositeOperation = 'lighter';
    if (adaMask) {
      ag.clearRect(0,0,W,H); ag.drawImage(maskC,0,0,W,H);
      ag.globalCompositeOperation = 'source-in';
      const gr = ag.createLinearGradient(0,H,0,0);
      gr.addColorStop(0,'#ff2a00'); gr.addColorStop(1,'#ffc400');
      ag.fillStyle = gr; ag.fillRect(0,0,W,H); ag.globalCompositeOperation = 'source-over';
      for (let j=4;j>=1;j--) {
        const s = 1 + j*(.025+.035*lv) + Math.sin(now*9+j)*.008;
        bg.globalAlpha = .5; bg.filter = `blur(${5+j*4}px)`;
        bg.drawImage(auraC, W*(1-s)/2, H*(1-s), W*s, H*s);
      }
      bg.filter = 'none'; bg.globalAlpha = 1;
    }
    for (let j=0;j<6+18*lv;j++) if (bara.length < 450) bara.push({x:R(0,W), y:H+10, v:R(120,380), r:R(2,7), t:1});
    for (const b of bara) {
      b.y -= b.v*dt; b.x += Math.sin(now*4+b.y*.03)*1.5; b.t -= dt*.6;
      bg.fillStyle = `hsla(${15+35*b.t},100%,55%,${Math.max(0,b.t)})`;
      bg.beginPath(); bg.arc(b.x,b.y,b.r,0,7); bg.fill();
    }
    bara = bara.filter(b => b.t > 0); bg.restore();
  }
  if (adaMask && aktif) {   // lubangi bagian badan -> efek tampak di belakang orang
    bg.save(); bg.globalCompositeOperation = 'destination-out';
    bg.globalAlpha = .92; bg.drawImage(maskC,0,0,W,H); bg.restore();
  }
  g.drawImage(back,0,0);
}
function depan(now, dt) {
  if (aktif === 'badai') {
    while (hujan.length < JUMLAH_HUJAN*kuat) hujan.push({x:R(0,W*1.2), y:R(-H,H), v:R(700,1300)});
    hujan.length = JUMLAH_HUJAN*kuat;
    g.strokeStyle = 'rgba(190,215,255,.55)'; g.lineWidth = 1.2; g.beginPath();
    for (const h of hujan) {
      h.y += h.v*dt; h.x -= h.v*dt*.18; if (h.y > H) { h.y = R(-100,0); h.x = R(0,W*1.2); }
      g.moveTo(h.x,h.y); g.lineTo(h.x+4,h.y-22);
    }
    g.stroke();
  }
  if (aktif === 'love' && hati.length < MAKS_HATI)
    for (const [x,y] of ujung(8,'Love')) if (Math.random() < .5*kuat)
      hati.push({x, y, vx:R(-130,130), vy:R(-280,-80), s:R(10,32), t:1, h:R(315,355)});
  for (const h of hati) {
    h.x += h.vx*dt; h.y += h.vy*dt; h.t -= dt*.55;
    g.globalAlpha = Math.max(0,h.t); gambarHati(g, h.x, h.y, h.s, `hsl(${h.h},95%,62%)`);
  }
  g.globalAlpha = 1; hati = hati.filter(h => h.t > 0);
  if (aktif === 'disko') {
    g.save(); g.globalCompositeOperation = 'lighter';
    ujung(8,'Metal').forEach(([x,y], n) => { for (let j=-2;j<=2;j++) {
      g.strokeStyle = `hsla(${(now*100+j*60+n*120)%360},100%,60%,.6)`; g.lineWidth = 3;
      g.beginPath(); g.moveTo(x,y); g.lineTo(x+j*H*.22+Math.sin(now*2)*60, -20); g.stroke();
    }});
    g.restore();
    const r = H*.075, cx = W/2, cy = H*.24;
    g.save(); g.beginPath(); g.arc(cx,cy,r,0,7); g.clip();
    for (let a=0;a<10;a++) for (let b=0;b<10;b++) {
      g.fillStyle = `hsl(${(a*37+b*59+now*120)%360},55%,${45+40*Math.abs(Math.sin(a*3+b*5+now*3))}%)`;
      g.fillRect(cx-r+a*r/5, cy-r+b*r/5, r/5-1, r/5-1);
    }
    g.restore();
  }
  if (aktif === 'petir') {
    for (const [x,y] of ujung(8,'Telunjuk atas')) {
      for (let j=0;j<2+kuat;j++) sambar(g, x, y, x+R(-W*.3,W*.3), j ? R(0,y) : 0, 2);
    }
    flash = Math.max(flash, R(0,.15));
  }
  if (flash > .01) { g.fillStyle = `rgba(220,235,255,${flash})`; g.fillRect(0,0,W,H); flash *= Math.exp(-9*dt); }
  if (aktif) {
    const max = aktif === 'api' ? now - mulaiEfek > AURA_MAX : kuat > 1;
    const judul = {badai:'BADAI PETIR', love:'HUJAN CINTA', disko:'DISKO LASER', petir:'JARI PETIR', api:'AURA API'}[aktif] + (max ? ' MAX!' : '');
    g.font = `900 ${W*.06}px Arial Black, Arial`; g.textAlign = 'center';
    g.lineWidth = 6; g.strokeStyle = 'rgba(0,0,0,.7)'; g.lineJoin = 'round';
    g.strokeText(judul, W/2, H*.12); g.fillStyle = '#fff'; g.fillText(judul, W/2, H*.12);
  }
  if (LABEL_TANGAN) for (const t of tangan) {
    g.strokeStyle = '#ff5a5a'; g.lineWidth = 2; g.beginPath();
    for (const jalur of [[0,1,2,3,4],[0,5,6,7,8],[5,9,10,11,12],[9,13,14,15,16],[13,17,18,19,20],[0,17]]) {
      g.moveTo(...titik(t, jalur[0])); jalur.forEach(n => g.lineTo(...titik(t,n)));
    }
    g.stroke();
    g.fillStyle = '#fff';
    for (let n=0;n<21;n++) { const [x,y] = titik(t,n); g.beginPath(); g.arc(x,y,3,0,7); g.fill(); }
    const [x,y] = titik(t,0);
    g.textAlign = 'center'; g.lineWidth = 3; g.strokeStyle = '#000';
    g.font = 'bold 16px Arial';
    const s = `${t.sisi}: ${t.jari.length} jari` + (t.nama ? ` | ${t.nama}` : '');
    g.strokeText(s, x, y+28); g.fillStyle = '#4dff6a'; g.fillText(s, x, y+28);
    g.font = '12px Arial'; g.fillStyle = '#7cc4ff'; g.fillText(t.jari.join(', '), x, y+45);
  }
}

// ---------- loop utama ----------
let prev = 0, lastVT = -1;
function loop(ms, id) {
  if (!running || id !== session) return;
  if (!document.body.contains(cv)) { stop(); return; }
  const now = ms/1000, dt = Math.min(.05, now - prev); prev = now;
  if (video.readyState >= 2 && video.currentTime !== lastVT) {
    lastVT = video.currentTime;
    const res = hands.detectForVideo(video, ms);
    tangan = res.landmarks.map((lm, j) => ({lm, ...klasifikasi(lm, W, H),
      sisi: (res.handedness || res.handednesses)[j][0].categoryName === 'Left' ? 'Kanan' : 'Kiri'}));
    if (seg && aktif && frameNo++ % 2 === 0) seg.segmentForVideo(video, ms, r => {
      const m = r.confidenceMasks[r.confidenceMasks.length-1], a = m.getAsFloat32Array();
      maskC.width = m.width; maskC.height = m.height;
      const im = mg.createImageData(m.width, m.height);
      for (let y=0;y<m.height;y++) for (let x=0;x<m.width;x++)
        im.data[(y*m.width + m.width-1-x)*4+3] = a[y*m.width+x]*255;
      mg.putImageData(im,0,0); adaMask = true; r.close();
    });
  }
  perbaruiEfek(now); musik();
  g.save();
  if (GUNCANG && flash > .25) g.translate(R(-9,9), R(-9,9));
  g.save(); g.translate(W,0); g.scale(-1,1); g.drawImage(video,0,0,W,H); g.restore();
  latar(now, dt); depan(now, dt);
  g.restore();
  requestAnimationFrame(t => loop(t, id));
}
async function start() {
  if (running) return;
  running = true; const id = ++session;
  try {
    if (!ac) initAudio();
    ac.resume();
    status.textContent = 'Meminta izin kamera...';
    const s = await navigator.mediaDevices.getUserMedia({video: {width:640, height:480}});
    if (id !== session) { s.getTracks().forEach(t => t.stop()); return; }
    stream = s;
    video = document.createElement('video');
    video.srcObject = stream; video.muted = true; video.playsInline = true;
    await video.play();
    W = video.videoWidth; H = video.videoHeight;
    for (const c of [cv, back, auraC]) { c.width = W; c.height = H; }
    if (!hands) {
      status.textContent = 'Memuat model AI (sekali saja)...';
      const V = await import(CDN + '/vision_bundle.mjs');
      const fs = await V.FilesetResolver.forVisionTasks(CDN + '/wasm');
      hands = await V.HandLandmarker.createFromOptions(fs, {
        baseOptions: {modelAssetPath: MODEL + 'hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task', delegate:'GPU'},
        runningMode: 'VIDEO', numHands: 2});
      try {
        seg = await V.ImageSegmenter.createFromOptions(fs, {
          baseOptions: {modelAssetPath: MODEL + 'image_segmenter/selfie_segmenter/float16/latest/selfie_segmenter.tflite', delegate:'GPU'},
          runningMode: 'VIDEO', outputConfidenceMasks: true, outputCategoryMask: false});
      } catch (e) { console.warn('Segmentasi tidak aktif:', e); }
    }
    if (id !== session) return;
    status.textContent = 'Jalan! Coba gestur tanganmu';
    requestAnimationFrame(t => loop(t, id));
  } catch (e) {
    stop();
    status.textContent = 'Error: ' + e.name + ' - ' + e.message;
  }
}
function stop() {
  running = false; session++;
  if (stream) stream.getTracks().forEach(t => t.stop());
  stream = null;
  if (ac) ac.suspend();
  status.textContent = 'Berhenti';
}
root.querySelector('[data-a=start]').onclick = start;
root.querySelector('[data-a=stop]').onclick = stop;
root.querySelectorAll('[data-t]').forEach(b => b.onclick = () => paksa = b.dataset.t);
window.__rl = {klasifikasi, efekDari};
})();
</script>
"""

import json
from IPython.display import Javascript, display

display(Javascript(f"""
(() => {{
  if (window.testCameraStream) {{
    window.testCameraStream.getTracks().forEach(t => t.stop());
  }}

  const old = document.getElementById('retrolens-host');
  if (old) old.remove();

  const host = document.createElement('div');
  host.id = 'retrolens-host';
  host.innerHTML = {json.dumps(KODE)};

  const scripts = [...host.querySelectorAll('script')];
  scripts.forEach(s => s.remove());

  document.body.appendChild(host);

  scripts.forEach(s => {{
    const script = document.createElement('script');
    script.textContent = s.textContent;
    document.body.appendChild(script);
    script.remove();
  }});
}})();
"""))
