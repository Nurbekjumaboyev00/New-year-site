# New-year-site
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>🎄 Yangi Yil Muborak</title>

  <!-- Bootstrap -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

  <!-- Animate.css -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>

  <style>
    body {
      background: linear-gradient(to bottom, #0f2027, #203a43, #2c5364);
      color: white;
      height: 100vh;
      overflow: hidden;
    }

    .snow {
      position: absolute;
      top: -10px;
      color: white;
      font-size: 20px;
      animation: fall linear infinite;
    }

    @keyframes fall {
      to {
        transform: translateY(100vh);
      }
    }
  </style>
</head>
<body class="d-flex justify-content-center align-items-center text-center">

<div>
  <h1 class="animate__animated animate__bounce">
    🎆 Yangi Yil Muborak! 🎆
  </h1>

  <p class="animate__animated animate__fadeInUp animate__delay-1s">
    2026-yil omad va quvonch olib kelsin!
  </p>

  <button class="btn btn-success mt-3 animate__animated animate__pulse animate__infinite">
    🎁 Bayram tabrigi
  </button>
</div>

<script>
  function createSnow() {
    const snow = document.createElement("div");
    snow.innerHTML = "❄";
    snow.classList.add("snow");
    snow.style.left = Math.random() * window.innerWidth + "px";
    snow.style.animationDuration = Math.random() * 3 + 2 + "s";
    document.body.appendChild(snow);

    setTimeout(() => {
      snow.remove();
    }, 5000);
  }

  setInterval(createSnow, 200);
</script>

</body>
</html>
