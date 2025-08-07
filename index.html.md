Welcome to the test1 wiki!
<!DOCTYPE html>
<html lang="mn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Чи миний зүрхэнд</title>
  <style>
    html, body {
      margin: 0;
      padding: 0;
      height: 100%;
      font-family: 'Segoe UI', sans-serif;
      background: radial-gradient(circle, #1e1f4a, #0c0e23);
      color: white;
      overflow: hidden;
    }

    .container {
      text-align: center;
      padding: 80px 20px 30px;
      z-index: 2;
      position: relative;
    }

    .title {
      font-size: 2.8em;
      color: #ffccd5;
      margin-bottom: 10px;
      text-shadow: 0 0 8px #ff6b81;
    }

    .typewriter {
      font-size: 1.5em;
      color: #fce4ec;
      height: 60px;
    }

    .letter {
      max-width: 700px;
      margin: 40px auto;
      background: rgba(255, 255, 255, 0.1);
      border-radius: 20px;
      padding: 30px;
      box-shadow: 0 0 15px rgba(255, 255, 255, 0.2);
      backdrop-filter: blur(10px);
      font-size: 1.2em;
      line-height: 1.7;
      animation: fadeIn 2s ease-in;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .heart {
      position: fixed;
      width: 20px;
      height: 20px;
      background: url('https://cdn-icons-png.flaticon.com/512/833/833472.png') no-repeat center;
      background-size: contain;
      top: 100%;
      left: 50%;
      opacity: 0.7;
      animation: floatUp 5s linear infinite;
    }

    @keyframes floatUp {
      0% {
        transform: translateY(0) scale(1);
        opacity: 0.9;
      }
      100% {
        transform: translateY(-120vh) scale(1.5);
        opacity: 0;
      }
    }

    .glow-button {
      margin-top: 30px;
      padding: 14px 32px;
      font-size: 1.1em;
      background: #ff6b81;
      border: none;
      border-radius: 50px;
      color: white;
      cursor: pointer;
      box-shadow: 0 0 12px #ff6b81;
      transition: 0.3s ease;
    }

    .glow-button:hover {
      box-shadow: 0 0 24px #ff6b81;
      transform: scale(1.05);
    }

    audio {
      display: none;
    }
  </style>
</head>
<body>

<div class="container">
  <h1 class="title">Сайн уу, миний зүрх ээ 💖</h1>
  <div class="typewriter" id="typewriterText"></div>

  <div class="letter">
    Хайрт минь,  
    <br><br>
    Энэ ертөнц дээрх хамгийн азтай хүн бол би. Учир нь би чамайг олсон.  
    Чиний инээмсэглэл миний зүрхийг дүүргэж,  
    чиний дуу хоолой намайг тайвшруулдаг.  
    <br><br>
    Хүсэл мөрөөдөл, зовлон жаргал бүхнээ чамтай хамт хуваалцахыг л хүсэж байна.  
    Би чамд үүрд хайртай шүү. ❤️  
    <br><br>
    Чинийх,  
    <br>
    <strong>Санаа</strong>
  </div>

  <button class="glow-button" onclick="createHeart()">Надаас чамд 💌</button>
</div>

<audio autoplay loop>
  <source src="https://cdn.pixabay.com/audio/2022/08/15/audio_9b047c6d8e.mp3" type="audio/mp3">
</audio>

<script>
  const text = "Энэ хуудас бол зөвхөн чамд зориулсан... 💘";
  let index = 0;
  const typewriter = document.getElementById('typewriterText');

  function type() {
    if (index < text.length) {
      typewriter.innerHTML += text.charAt(index);
      index++;
      setTimeout(type, 100);
    }
  }
  type();

  function createHeart() {
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.style.left = Math.random() * 100 + "vw";
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 5000);
  }

  // Rain of hearts
  setInterval(createHeart, 300);
</script>

</body>
</html>

