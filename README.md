<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Valentine 💖</title>

  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: #ffd6e8;
      font-family: Arial, sans-serif;
    }

    .card {
      background: white;
      padding: 30px;
      border-radius: 15px;
      text-align: center;
      width: 330px;
      position: relative;
    }

    button {
      padding: 12px 25px;
      border: none;
      border-radius: 20px;
      font-size: 16px;
      cursor: pointer;
      transition: transform 0.2s;
    }

    .yes {
      background: #ff4d88;
      color: white;
    }

    .no {
      background: #eee;
      position: absolute;
      right: 40px;
    }

    .note {
      font-size: 12px;
      color: #888;
      margin-top: 20px;
    }

    .hidden {
      display: none;
      margin-top: 20px;
    }

    .message {
      font-size: 20px;
      color: #ff4d88;
      font-weight: bold;
    }

    .meme {
      margin-top: 15px;
      width: 100%;
      border-radius: 12px;
    }
  </style>

  <!-- 🎉 Confetti -->
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
</head>

<body>

  <div class="card">
    <h2>Simran, will you be my Valentine? 💖</h2>

    <button class="yes">Yes</button>
    <button class="no" id="noBtn">No</button>

    <p class="note">"No" seems a bit shy 😈</p>

    <div id="result" class="hidden">
      <p class="message">💍 Yayyy! Simran said YES! 💖🥰</p>

      <!-- 😍 SRK ROMANTIC REACTION MEME -->
      <img
        class="meme"
        src="https://i.imgflip.com/4/2hgfw.jpg"
        alt="SRK Romantic Reaction"
      >
    </div>
  </div>

  <!-- 🎶 Bollywood Romantic Instrumental -->
  <audio id="music">
    <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_2bff1e6c6b.mp3" type="audio/mpeg">
  </audio>

  <script>
    const noBtn = document.getElementById("noBtn");
    const yesBtn = document.querySelector(".yes");
    const result = document.getElementById("result");
    const music = document.getElementById("music");

    let size = 1;

    // NO button escapes 😈
    noBtn.addEventListener("mouseenter", moveNo);
    noBtn.addEventListener("touchstart", moveNo);

    function moveNo() {
      const x = Math.random() * 220 - 110;
      const y = Math.random() * 220 - 110;
      noBtn.style.transform = `translate(${x}px, ${y}px)`;

      size += 0.15;
      yesBtn.style.transform = `scale(${size})`;
    }

    // YES = SRK MODE ON 💖
    yesBtn.addEventListener("click", () => {
      result.classList.remove("hidden");
      yesBtn.innerText = "😍 YES FOREVER";

      music.play();

      confetti({
        particleCount: 180,
        spread: 80,
        origin: { y: 0.6 }
      });
    });
  </script>

</body>
</html>
