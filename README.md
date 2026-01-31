<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>รับเครดิตฟรี 500</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Kanit', sans-serif;
      background: radial-gradient(circle, #1a1a2e 0%, #16213e 100%);
      color: white;
      overflow: hidden;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .glass-card {
      background: rgba(255, 255, 255, 0.1);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255, 255, 255, 0.2);
      border-radius: 1.5rem;
      box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.37);
    }

    /* Gift Animation */
    .gift-container {
      position: relative;
      cursor: pointer;
      transition: transform 0.3s ease;
    }

    .gift-container:hover {
      transform: scale(1.05);
    }

    .gift-box {
      font-size: 8rem;
      filter: drop-shadow(0 0 20px rgba(255, 215, 0, 0.5));
      animation: shake 0.5s infinite;
    }

    @keyframes shake {
      0% { transform: rotate(0deg); }
      25% { transform: rotate(5deg); }
      50% { transform: rotate(0deg); }
      75% { transform: rotate(-5deg); }
      100% { transform: rotate(0deg); }
    }

    .open-animation {
      animation: openUp 0.6s forwards;
    }

    @keyframes openUp {
      0% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.5); opacity: 0.5; }
      100% { transform: scale(0); opacity: 0; }
    }

    .confetti {
      position: absolute;
      width: 10px;
      height: 10px;
      background-color: #f00;
      opacity: 0;
    }

    /* Success Message Animation */
    .fade-in-up {
      animation: fadeInUp 0.8s ease-out forwards;
    }

    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

  <div id="app" class="w-full max-w-md px-6">

    <!-- หน้า 1: กรอกเลข 10 หลัก -->
    <div id="step1" class="glass-card p-8 text-center">
      <h1 class="text-3xl font-bold mb-6 text-yellow-400">ลงทะเบียนรับสิทธิ์</h1>
      <p class="mb-6 text-gray-300">กรุณากรอกหมายเลขโทรศัพท์หรือรหัส 10 หลักของคุณ</p>
      <input
        type="text"
        id="userInput"
        maxlength="10"
        placeholder="กรอกตัวเลข 10 หลัก"
        class="w-full p-4 rounded-xl bg-gray-900 border border-gray-700 text-center text-2xl tracking-widest focus:outline-none focus:border-yellow-400 transition-all mb-6"
        oninput="this.value = this.value.replace(/[^0-9]/g, '')"
      >
      <button
        onclick="goToStep2()"
        class="w-full bg-yellow-500 hover:bg-yellow-600 text-black font-bold py-4 rounded-xl text-xl shadow-lg transform active:scale-95 transition-all"
      >
        ถัดไป
      </button>
    </div>

    <!-- หน้า 2: กล่องของขวัญและผลลัพธ์ -->
    <div id="step2" class="hidden text-center">

      <!-- ช่วงลุ้น (กล่องของขวัญ) -->
      <div id="giftView" class="flex flex-col items-center">
        <h2 class="text-2xl mb-8">แตะที่กล่องเพื่อลุ้นรับรางวัล!</h2>
        <div class="gift-container" onclick="revealReward()">
          <div class="gift-box">🎁</div>
        </div>
      </div>

      <!-- ช่วงแสดงความยินดี -->
      <div id="resultView" class="hidden glass-card p-8 fade-in-up">
        <div class="text-6xl mb-4">🎉</div>
        <h2 class="text-3xl font-bold text-yellow-400 mb-2">ยินดีด้วย!</h2>
        <p class="text-gray-300 mb-4">หมายเลขของคุณคือ</p>
        <div id="displayNumber" class="text-4xl font-mono font-bold text-white mb-6 tracking-wider"></div>

        <div class="bg-white/10 p-4 rounded-lg mb-6">
          <p class="text-sm text-gray-400">คุณได้รับเครดิตฟรี</p>
          <p class="text-5xl font-bold text-green-400">500</p>
          <p class="text-xl">เครดิต</p>
        </div>

        <button
          onclick="exitApp()"
          class="w-full bg-green-500 hover:bg-green-600 text-white font-bold py-4 rounded-xl text-xl shadow-lg"
        >
          ยืนยันรับสิทธิ์
        </button>
      </div>

    </div>

  </div>

<script>
  let savedNumber = "";

  function goToStep2() {
    const input = document.getElementById('userInput').value;
    if (input.length !== 10) {
      alert("กรุณากรอกตัวเลขให้ครบ 10 หลัก");
      return;
    }
    savedNumber = input;
    document.getElementById('step1').classList.add('hidden');
    document.getElementById('step2').classList.remove('hidden');
  }

  function revealReward() {
    const giftBox = document.querySelector('.gift-box');
    giftBox.classList.add('open-animation');

    // สร้างเอฟเฟกต์พลุ/Confetti แบบง่าย
    createConfetti();

    setTimeout(() => {
      document.getElementById('giftView').classList.add('hidden');
      document.getElementById('resultView').classList.remove('hidden');
      document.getElementById('displayNumber').innerText = savedNumber;
    }, 600);
  }

  function createConfetti() {
    for (let i = 0; i < 50; i++) {
      const confetti = document.createElement('div');
      confetti.className = 'confetti';
      confetti.style.left = '50%';
      confetti.style.top = '50%';
      confetti.style.backgroundColor = ['#ff0', '#0f0', '#0ff', '#f0f', '#fff'][Math.floor(Math.random() * 5)];
      confetti.style.borderRadius = '50%';
      confetti.style.width = Math.random() * 10 + 5 + 'px';
      confetti.style.height = confetti.style.width;
      document.body.appendChild(confetti);

      const angle = Math.random() * Math.PI * 2;
      const velocity = Math.random() * 15 + 5;
      const destinationX = Math.cos(angle) * 200 * Math.random();
      const destinationY = Math.sin(angle) * 200 * Math.random();

      confetti.animate([
        { transform: 'translate(0, 0) scale(1)', opacity: 1 },
        { transform: `translate(${destinationX}px, ${destinationY}px) scale(0)`, opacity: 0 }
      ], {
        duration: 1000,
        easing: 'ease-out',
        fill: 'forwards'
      });

      setTimeout(() => confetti.remove(), 1000);
    }
  }

  function exitApp() {
    // จำลองการออกจากโปรแกรมโดยการเคลียร์หน้าจอ หรือปิดหน้าต่าง (ถ้าเบราว์เซอร์อนุญาต)
    document.body.innerHTML = `
      <div class="text-center p-10">
        <h1 class="text-2xl">บันทึกข้อมูลเรียบร้อยแล้ว</h1>
        <p class="text-gray-400 mt-4">กำลังออกจากระบบ...</p>
      </div>
    `;
    setTimeout(() => {
      window.close(); // อาจไม่ทำงานในบางเบราว์เซอร์ถ้าไม่ได้เปิดด้วย script
      window.location.href = "about:blank";
    }, 1500);
  }
</script>

</body>
</html>
