<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Kapsamlı Site - Final</title>
<style>
  body {
    margin: 0;
    background-color: black;
    color: white;
    font-family: Arial, sans-serif;
    user-select: none;
    text-transform: uppercase;
    font-weight: bold;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    flex-direction: column;
  }
  h1, h2 {
    margin: 0 0 40px 0;
    text-align: center;
  }
  h1 {
    font-size: 6vw;
  }
  h2 {
    font-size: 5vw;
    line-height: 1.4;
  }
  .btn-container {
    display: flex;
    gap: 30px;
  }
  button {
    background: none;
    border: 2.5px solid white;
    color: white;
    padding: 18px 50px;
    font-size: 3.5vw;
    cursor: pointer;
    user-select: none;
    transition: background-color 0.3s, color 0.3s;
  }
  button.small {
    font-size: 2.5vw;
  }
  button:hover {
    background-color: white;
    color: black;
  }
</style>
</head>
<body>

<!-- 1. EKRAN -->
<div id="screen1">
  <h1>MERHABA</h1>
  <div class="btn-container">
    <button id="btnMerhaba1" class="small">MERHABA</button>
    <button id="btnKac1" class="small">KAÇ!</button>
  </div>
</div>

<!-- 2. EKRAN -->
<div id="screen2" style="display:none; flex-direction: column; align-items:center;">
  <h1>BENİ BULABİLİR MİSİN?</h1>
  <div class="btn-container">
    <button id="btnEvet" class="small">EVET</button>
    <button id="btnHayir" class="small">HAYIR</button>
  </div>
</div>

<!-- 3. EKRAN -->
<div id="screen3" style="display:none; flex-direction: column; align-items:center;">
  <h1 id="msg3"></h1>
  <div class="btn-container" id="btnContainer3" style="margin-top:40px;"></div>
</div>

<!-- 4. EKRAN -->
<div id="screen4" style="display:none; flex-direction: column; align-items:center;">
  <h2>
    PAZARTESİ<br />
    ÖĞLE ARASI<br />
    ARKA BAHÇE
  </h2>
</div>

<script>
  // Ekran elemanları
  const screen1 = document.getElementById('screen1');
  const screen2 = document.getElementById('screen2');
  const screen3 = document.getElementById('screen3');
  const screen4 = document.getElementById('screen4');

  // Butonlar
  const btnMerhaba1 = document.getElementById('btnMerhaba1');
  const btnKac1 = document.getElementById('btnKac1');
  const btnEvet = document.getElementById('btnEvet');
  const btnHayir = document.getElementById('btnHayir');
  const msg3 = document.getElementById('msg3');
  const btnContainer3 = document.getElementById('btnContainer3');

  // Site kapatma fonksiyonu
  function siteKapat() {
    window.open('', '_self').close();
    // Tarayıcı kapatmazsa sayfayı boşalt
    document.body.innerHTML = '';
  }

  // 1. Ekran MERHABA butonu
  btnMerhaba1.addEventListener('click', () => {
    screen1.style.display = 'none';
    screen2.style.display = 'flex';
  });

  // 1. Ekran KAÇ! butonu
  btnKac1.addEventListener('click', () => {
    siteKapat();
  });

  // 2. Ekran HAYIR butonu
  btnHayir.addEventListener('click', () => {
    screen2.style.display = 'none';
    screen3.style.display = 'flex';
    msg3.textContent = 'BİLİYORDUM';
    btnContainer3.innerHTML = ''; // Buton yok
  });

  // 2. Ekran EVET butonu
  btnEvet.addEventListener('click', () => {
    screen2.style.display = 'none';
    screen3.style.display = 'flex';
    msg3.textContent = 'AFERİN UĞRAŞMAYA DEVAM';

    btnContainer3.innerHTML = '';

    // KAÇ! butonu
    const kacBtn = document.createElement('button');
    kacBtn.textContent = 'KAÇ!';
    kacBtn.classList.add('small');
    kacBtn.onclick = siteKapat;

    // KAHRAMANLIK!? butonu
    const kahramanlikBtn = document.createElement('button');
    kahramanlikBtn.textContent = 'KAHRAMANLIK!?';
    kahramanlikBtn.classList.add('small');
    kahramanlikBtn.onclick = () => {
      screen3.style.display = 'none';
      screen4.style.display = 'flex';
    };

    btnContainer3.appendChild(kacBtn);
    btnContainer3.appendChild(kahramanlikBtn);
  });
</script>

</body>
</html>
