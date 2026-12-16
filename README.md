# beybisumveben
our little love story

<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bizim Hikâyemiz ♡</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #10091b;
  overflow: hidden;
  font-family: monospace;
  touch-action: manipulation;
}

#story {
  width: 100vw;
  height: 100vh;
  height: 100dvh;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  background: #10091b;
  cursor: pointer;
  overflow: hidden;
}

canvas {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
  image-rendering: pixelated;
  transition: opacity .25s ease;
}

#story.fade canvas {
  opacity: 0;
}

#hint, #counter {
  position: absolute;
  color: #ffd0f0;
  background: rgba(24, 10, 35, .93);
  border: 2px solid #dc83c9;
  box-shadow: 0 0 12px #a84e9b;
  z-index: 2;
}

#hint {
  bottom: 18px;
  left: 50%;
  transform: translateX(-50%);
  padding: 10px 14px;
  font-size: 12px;
  white-space: nowrap;
  animation: blink 1.5s infinite;
}

#counter {
  top: 15px;
  right: 15px;
  padding: 7px 10px;
  font-size: 12px;
}

@keyframes blink {
  50% { opacity: .55; }
}
</style>
</head>

<body>

<div id="story" onclick="nextScene()">
  <canvas id="canvas"></canvas>
  <div id="counter">1 / 6</div>
  <div id="hint">♡ Devam etmek için ekrana dokun ♡</div>
</div>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

const story = document.getElementById("story");
const hint = document.getElementById("hint");
const counter = document.getElementById("counter");

const image = new Image();
image.src = "hikayemiz.webp";

let current = 0;
let musicStarted = false;
let audioContext = null;

const scenes = [

  // 1. Mangal
  { x: 0, y: 0, w: 768, h: 333 },

  // 2. Çardak
  { x: 768, y: 0, w: 768, h: 333 },

  // 3. Mesajlaşma
  { x: 0, y: 333, w: 768, h: 273 },

  // 4. Sarılma
  { x: 768, y: 333, w: 768, h: 273 },

  // 5. Anılar ve anlamlı sözler
  { x: 0, y: 606, w: 1000, h: 258 },

  // 6. Final yazısı
  { x: 1000, y: 606, w: 536, h: 258 }

];

function drawScene() {
  if (!image.complete || !image.naturalWidth) return;

  const s = scenes[current];

  canvas.width = s.w;
  canvas.height = s.h;

  ctx.clearRect(0, 0, s.w, s.h);

  ctx.drawImage(
    image,
    s.x, s.y, s.w, s.h,
    0, 0, s.w, s.h
  );

  counter.textContent = (current + 1) + " / 6";

  if (current === 5) {
    hint.textContent = "♡ Hikâyemiz daha yeni başlıyor ♡";
  } else {
    hint.textContent = "♡ Devam etmek için ekrana dokun ♡";
  }
}

image.onload = drawScene;

image.onerror = function() {
  hint.textContent = "Görsel bulunamadı: hikayemiz.webp";
};

function nextScene() {

  if (!image.complete || !image.naturalWidth) return;

  if (!musicStarted) {
    startMusic();
    musicStarted = true;
  }

  // Son sahnede dur
  if (current === scenes.length - 1) return;

  story.classList.add("fade");

  setTimeout(function() {
    current++;
    drawScene();
    story.classList.remove("fade");
  }, 250);
}

// Sözsüz romantik arka plan müziği
function startMusic() {

  audioContext = new (
    window.AudioContext ||
    window.webkitAudioContext
  )();

  const melody = [
    261.63, 329.63, 392.00, 329.63,
    293.66, 349.23, 440.00, 392.00,
    261.63, 329.63, 392.00, 523.25,
    440.00, 392.00, 329.63, 293.66
  ];

  let index = 0;

  function playNote() {

    const osc = audioContext.createOscillator();
    const gain = audioContext.createGain();

    osc.type = "sine";
    osc.frequency.value = melody[index % melody.length];

    gain.gain.setValueAtTime(
      0.0001,
      audioContext.currentTime
    );

    gain.gain.exponentialRampToValueAtTime(
      0.035,
      audioContext.currentTime + 0.15
    );

    gain.gain.exponentialRampToValueAtTime(
      0.0001,
      audioContext.currentTime + 1.2
    );

    osc.connect(gain);
    gain.connect(audioContext.destination);

    osc.start();
    osc.stop(audioContext.currentTime + 1.25);

    index++;
  }

  playNote();
  setInterval(playNote, 650);
}

</script>

</body>
</html>
