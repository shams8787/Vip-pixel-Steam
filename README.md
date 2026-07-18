# Vip-pixel-Steam
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🗂️ حساباتي - بكسل ستيم</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Courier New', monospace;
        }

        body {
            background: #0b0e14;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            padding: 30px 10px;
        }

        .container {
            max-width: 1000px;
            width: 100%;
            background: #1a1f2a;
            border: 4px solid #4e5b6e;
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 0 30px #3a8cff55, inset 0 0 20px #2a4f7a33;
            position: relative;
            overflow: hidden;
        }

        .pixel-bg {
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background-image: 
                linear-gradient(rgba(60, 140, 255, 0.03) 1px, transparent 1px),
                linear-gradient(90deg, rgba(60, 140, 255, 0.03) 1px, transparent 1px);
            background-size: 30px 30px;
            animation: moveGrid 12s linear infinite;
            z-index: 0;
            pointer-events: none;
        }

        @keyframes moveGrid {
            0% { transform: translate(0, 0); }
            100% { transform: translate(60px, 60px); }
        }

        .glitch-dots {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            z-index: 0;
            pointer-events: none;
            overflow: hidden;
        }

        .glitch-dots span {
            position: absolute;
            width: 6px;
            height: 6px;
            background: #6aaaff;
            border-radius: 2px;
            box-shadow: 0 0 10px #3a8cff;
            animation: floatDot 6s infinite alternate ease-in-out;
            opacity: 0.5;
        }

        .glitch-dots span:nth-child(1) { top: 10%; left: 5%; animation-duration: 7s; }
        .glitch-dots span:nth-child(2) { top: 80%; left: 90%; animation-duration: 5s; }
        .glitch-dots span:nth-child(3) { top: 40%; left: 20%; animation-duration: 8s; }
        .glitch-dots span:nth-child(4) { top: 70%; left: 60%; animation-duration: 6s; }
        .glitch-dots span:nth-child(5) { top: 20%; left: 85%; animation-duration: 9s; }

        @keyframes floatDot {
            0% { transform: translate(0, 0) scale(1); opacity: 0.3; }
            100% { transform: translate(40px, -30px) scale(1.8); opacity: 0.9; }
        }

        .content {
            position: relative;
            z-index: 1;
        }

        h1 {
            color: #b8d4ff;
            text-shadow: 0 0 10px #3a8cff, 0 0 30px #1a4f8a;
            font-size: 2.2rem;
            text-align: center;
            letter-spacing: 4px;
            border-bottom: 3px solid #3a6a9a;
            padding-bottom: 15px;
            margin-bottom: 25px;
            font-weight: bold;
            image-rendering: pixelated;
            background: #0f141e;
            border-radius: 40px;
            padding: 15px 20px;
        }

        .account-grid {
            display: flex;
            flex-direction: column;
            gap: 18px;
        }

        .account-card {
            background: #131a26;
            border: 2px solid #3a5f7a;
            border-radius: 14px;
            padding: 18px 22px;
            transition: all 0.2s ease;
            box-shadow: 0 0 15px #1f3f5f55;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            backdrop-filter: blur(2px);
        }

        .account-card:hover {
            border-color: #7ab8ff;
            box-shadow: 0 0 30px #3a8cff77, inset 0 0 15px #3a8cff33;
            transform: scale(1.01);
        }

        .account-info {
            display: flex;
            flex-wrap: wrap;
            gap: 15px 30px;
            align-items: center;
        }

        .account-info .label {
            color: #8aadcc;
            font-weight: bold;
            font-size: 0.9rem;
            letter-spacing: 1px;
        }

        .account-info .value {
            color: #e0f0ff;
            font-weight: bold;
            font-size: 1rem;
            background: #0c121c;
            padding: 5px 14px;
            border-radius: 30px;
            border: 1px solid #3a6a8a;
            word-break: break-all;
        }

        .account-badge {
            background: #1f334a;
            padding: 8px 20px;
            border-radius: 40px;
            color: #b0d4ff;
            font-size: 0.8rem;
            border: 1px solid #4a7aaa;
            box-shadow: 0 0 12px #2a5f8a55;
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }

        .account-badge span {
            background: #2a4f6a;
            padding: 3px 12px;
            border-radius: 30px;
            color: #cce4ff;
            font-weight: bold;
        }

        .games-tag {
            background: #0d1a2a;
            border-radius: 30px;
            padding: 4px 16px;
            color: #9fc4e6;
            border: 1px solid #3a6a8a;
            font-size: 0.8rem;
        }

        .steam-icon {
            font-size: 1.6rem;
            filter: drop-shadow(0 0 8px #3a8cff);
            margin-right: 5px;
        }

        @media (max-width: 700px) {
            .account-card {
                flex-direction: column;
                align-items: stretch;
                gap: 12px;
            }
            .account-info {
                flex-direction: column;
                align-items: flex-start;
            }
        }

        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.3; }
        }

        .footer {
            margin-top: 35px;
            text-align: center;
            color: #4f6f8a;
            border-top: 2px solid #2a3f5a;
            padding-top: 20px;
            font-size: 0.9rem;
            letter-spacing: 2px;
        }
    </style>
</head>
<body>
<div class="container">
    <div class="pixel-bg"></div>
    <div class="glitch-dots">
        <span></span><span></span><span></span><span></span><span></span>
    </div>

    <div class="content">
        <h1>
            <span class="steam-icon">🕹️</span> 
            <span style="color: #7ab8ff;">بكسل</span><span style="color: #b0d4ff;">ستيم</span>
            <span style="font-size: 1.2rem; margin-left: 10px;">⚡</span>
        </h1>

        <div class="account-grid" id="accountsList"></div>

        <div class="footer">
            ✦  حسابي الشخصي  ✦  عدد الحسابات: <span id="countDisplay">0</span>  ✦
        </div>
    </div>
</div>

<script>
    const rawAccounts = [
        { name: "zMartins2", pass: "viniciussilvadelima12072008" },
        { name: "awaki_in", pass: "Lenny1209" },
        { name: "lwbh89436", pass: "Steam-steam-Mluiggi1234Azer!" },
        { name: "Tm2Sb5Je1Wa7", pass: "Iq7Dv2Rl7Eo3" },
        { name: "jnabf66580", pass: "U11SWgFfmYeAal" },
        { name: "metromaax00432", pass: "MeAvaliaAbaixoMhlg" },
        { name: "sztywny1990", pass: "kmarkevicius" },
        { name: "pdflv158", pass: "steamok15678" },
        { name: "otecko701", pass: "Sara2004@" },
        { name: "xclpq52334", pass: "rwop18309F" },
        { name: "zlr19x7t6tt8v", pass: "" },
        { name: "lukaimatija2", pass: "HHWGVUkd" },
        { name: "pablo79911", pass: "F552YFK7K5B9" },
        { name: "sfsefawd", pass: "sef435$%#" },
        { name: "klimflain234", pass: "crTf(T%yY'sN-62" },
        { name: "kagqg46840", pass: "igik8626" },
        { name: "xqeyx789", pass: "steamok4040" },
        { name: "ay5ej9rm8yi3", pass: "Ny21qslRKE" },
        { name: "fantastciowl5170", pass: "5d3d9ea25f6a0d271!aZ" },
        { name: "forzaesporarena172", pass: "Safak3535" },
        { name: "hrtxu279863", pass: "TqHVW060233" },
        { name: "ykxhs29020", pass: "" },
        { name: "VvDad763386", pass: "23285658" },
        { name: "sf757376", pass: "Juj22485" },
        { name: "diversehorse6347", pass: "p4406vqzk361fhr!fck71" },
        { name: "ocgg21869", pass: "Jx6Hz7Xw5Cq3" },
        { name: "fogmool", pass: "Nutersonk43!" }
    ];

    const gamesList = ["🎮 CS:GO", "🎯 Dota 2", "⚔️ Rust", "🚀 Apex", "🏎️ Forza", "🧩 Portal 2", "🔥 PUBG", "🎲 GTA V", "🕵️ Hitman", "🧙 Witcher 3"];

    function getRandomGames(count = 3) {
        const shuffled = [...gamesList].sort(() => 0.5 - Math.random());
        return shuffled.slice(0, count).join(' · ');
    }

    const container = document.getElementById('accountsList');
    const countSpan = document.getElementById('countDisplay');

    rawAccounts.forEach((acc, index) => {
        const card = document.createElement('div');
        card.className = 'account-card';

        const passDisplay = acc.pass ? acc.pass : '🔒 (بدون كلمة)';
        const userGames = getRandomGames(3);

        card.innerHTML = `
            <div class="account-info">
                <div>
                    <span class="label">👤 #${index+1}</span>
                    <span class="value">${acc.name}</span>
                </div>
                <div>
                    <span class="label">🔑</span>
                    <span class="value" style="background:#0d1a2a; border-color:#4a6a8a;">${passDisplay}</span>
                </div>
                <div class="games-tag">
                    🎯 ${userGames}
                </div>
            </div>
            <div class="account-badge">
                <span>✦</span> حساب <span>${index+1}</span> من ${rawAccounts.length}
                <span style="margin-left:8px;">⚡</span>
            </div>
        `;

        container.appendChild(card);
    });

    countSpan.textContent = rawAccounts.length;

    const firstCard = container.querySelector('.account-card');
    if (firstCard) {
        firstCard.style.borderColor = '#7ac8ff';
        firstCard.style.boxShadow = '0 0 40px #3a8cffaa, inset 0 0 20px #3a8cff55';
    }
</script>

</body>
</html>
