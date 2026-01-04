<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sach Btao! 😂</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fredoka+One&family=Poppins:wght@600&display=swap');
        body { margin: 0; height: 100vh; overflow: hidden; background: #1a1a2e; display: flex; align-items: center; justify-content: center; font-family: 'Poppins', sans-serif; touch-action: manipulation; }
        .container { text-align: center; z-index: 10; background: rgba(255, 255, 255, 0.1); padding: 35px; border-radius: 30px; border: 2px solid #ffcc00; backdrop-filter: blur(15px); width: 330px; box-shadow: 0 0 30px rgba(255, 204, 0, 0.2); }
        h1 { color: #fff; font-size: 1.4rem; margin-bottom: 30px; font-family: 'Fredoka One', cursive; min-height: 80px; animation: popIn 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275); text-shadow: 0 0 10px rgba(255, 255, 255, 0.3); }
        @keyframes popIn { 0% { transform: scale(0.5); opacity: 0; } 100% { transform: scale(1); opacity: 1; } }
        .float-text { display: inline-block; animation: float 3s ease-in-out infinite; }
        @keyframes float { 0%, 100% { transform: translateY(0px); } 50% { transform: translateY(-10px); } }
        .btn-wrap { display: flex; flex-direction: column; gap: 15px; align-items: center; height: 150px; position: relative; }
        .btn { padding: 15px; border: none; border-radius: 15px; font-weight: bold; cursor: pointer; font-size: 1.1rem; width: 90%; transition: 0.1s; font-family: 'Poppins', sans-serif; }
        #yesBtn { background: #00f2fe; color: #0f0c29; box-shadow: 0 5px 15px rgba(0,242,254,0.3); }
        #noBtn { background: #ff007f; color: white; box-shadow: 0 5px 15px rgba(255,0,127,0.3); z-index: 100; }
        .poop-rain { position: absolute; font-size: 25px; animation: fall 3s linear forwards; pointer-events: none; z-index: 1; }
        @keyframes fall { to { transform: translateY(110vh); } }
    </style>
</head>
<body>
    <audio id="boing"><source src="https://www.myinstants.com/media/sounds/boing_poing.mp3" type="audio/mpeg"></audio>
    <audio id="laugh"><source src="https://www.myinstants.com/media/sounds/crazy-laugh.mp3" type="audio/mpeg"></audio>

    <div class="container" id="mainBox">
        <h1 id="question" class="float-text">Sawal 1: <br>Kya tum pagal ho? 🥴</h1>
        <div class="btn-wrap">
            <button class="btn" id="yesBtn" onclick="nextStep()">Haan! 🙋‍♂️</button>
            <button class="btn" id="noBtn" onmouseover="runAway()" onclick="runAway()">Nahi 🙅‍♂️</button>
        </div>
    </div>

    <script>
        let step = 1;
        function runAway() {
            const btn = document.getElementById('noBtn');
            try { document.getElementById('boing').play(); } catch(e){}
            btn.style.position = 'fixed';
            const x = Math.random() * (window.innerWidth - btn.offsetWidth - 40) + 20;
            const y = Math.random() * (window.innerHeight - btn.offsetHeight - 40) + 20;
            btn.style.left = x + 'px';
            btn.style.top = y + 'px';
        }
        function nextStep() {
            if(step === 1) {
                step = 2;
                const q = document.getElementById('question');
                const noBtn = document.getElementById('noBtn');
                noBtn.style.position = 'relative';
                noBtn.style.left = '0'; noBtn.style.top = '0';
                q.innerHTML = "Sawal 2: <br>Tumhe kya pasand hai? 🤔";
                document.getElementById('yesBtn').innerText = "Guuu khana 💩";
                document.getElementById('noBtn').innerText = "Khana khana 🍱";
                document.getElementById('yesBtn').onclick = finish;
            }
        }
        function finish() {
            document.getElementById('noBtn').style.display = 'none';
            try { document.getElementById('laugh').play(); } catch(e){}
            const mainBox = document.getElementById('mainBox');
            mainBox.innerHTML = `
                <h1 class="float-text" style="color: #ffcc00;">Pakde Gaye! 😂</h1>
                <p style="color: white; font-size: 1.1rem;">Pehle bola <b>Pagal</b> ho,<br>phir bola <b>Guuu</b> khate ho! 💩🤢</p>
                <p style="color: #00f2fe; font-weight: bold; font-size: 1.3rem;">FULL BEZZATI! 🤣</p>
                <button onclick="location.reload()" style="background:transparent; color:gray; border:1px solid gray; margin-top:20px; border-radius:10px; padding:5px 15px;">Restart</button>
            `;
            setInterval(() => {
                const p = document.createElement('div');
                p.innerHTML = '💩'; p.className = 'poop-rain';
                p.style.left = Math.random() * 100 + 'vw'; p.style.top = '-50px';
                document.body.appendChild(p);
                setTimeout(() => p.remove(), 3000);
            }, 150);
        }
    </script>
</body>
</html>
