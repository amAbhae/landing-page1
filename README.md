<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Win an Exclusive Gift Card!</title>

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">

  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: 'Inter', sans-serif;
      background: linear-gradient(135deg, #f43f5e, #f59e0b);
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
      color: #fff;
      text-align: center;
    }
    .box {
      max-width: 400px;
      background: rgba(0,0,0,0.6);
      padding: 30px;
      border-radius: 16px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.3);
    }
    h1 {
      font-size: 24px;
      margin-bottom: 12px;
    }
    p {
      font-size: 16px;
      margin-bottom: 20px;
    }
    .countdown {
      font-size: 20px;
      font-weight: 700;
      margin-bottom: 20px;
    }
    .btn {
      display: inline-block;
      background: #22c55e;
      color: #fff;
      padding: 14px 20px;
      font-size: 18px;
      font-weight: 700;
      border-radius: 10px;
      text-decoration: none;
      transition: background 0.2s;
    }
    .btn:hover {
      background: #16a34a;
    }
    .small {
      font-size: 12px;
      margin-top: 12px;
      color: #d1d5db;
    }
  </style>
</head>
<body>

  <div class="box">
    <h1>🎁 Win an Exclusive Gift Card!</h1>
    <p>Enter your email today for a chance to claim instant rewards.<br>⏳ Limited spots available!</p>

    <div class="countdown">Offer expires in <span id="timer">05:00</span></div>

    <!-- Replace link with your OGAds Smartlink -->
    <a href="YOUR_SMARTLINK_HERE" target="_blank" class="btn">Enter Email to Continue</a>

    <div class="small">* By continuing, you confirm you are 18+ and agree to the terms on the next page.</div>
  </div>

  <script>
    // Simple countdown timer (5 minutes)
    let time = 300;
    const timerEl = document.getElementById("timer");
    const interval = setInterval(() => {
      let m = Math.floor(time / 60);
      let s = time % 60;
      if (s < 10) s = "0" + s;
      if (m < 10) m = "0" + m;
      timerEl.textContent = m + ":" + s;
      if (time-- <= 0) clearInterval(interval);
    }, 1000);
  </script>

</body>
</html>
