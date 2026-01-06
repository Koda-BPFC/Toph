# Toph
Um "app" de criar e assistir vídeos

<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TOPH - Sistema de Controle</title>
    <style>
        :root { --accent: #ff0000; --bg: #000; --card: #121212; --text: #fff; --toph-blue: #0080ff; }
        body { font-family: 'Segoe UI', sans-serif; margin: 0; background: var(--bg); color: var(--text); overflow: hidden; }

        /* SELO VERIFICADO */
        .toph-check { display: inline-block; width: 14px; height: 14px; background: black; border-radius: 50%; position: relative; border: 2px solid black; vertical-align: middle; margin-left: 5px; }
        .toph-check::before { content: ''; position: absolute; inset: 2px; background: var(--toph-blue); border-radius: 50%; }
        .toph-check::after { content: ''; position: absolute; inset: 4px; background: #000080; border-radius: 50%; }

        /* TELA DE LOGIN COM IA E SEGURANÇA */
        #auth-screen { position: fixed; inset: 0; background: #000; z-index: 9999; display: flex; flex-direction: column; align-items: center; justify-content: center; }
        .cam-circle { width: 160px; height: 160px; border: 3px solid var(--accent); border-radius: 50%; overflow: hidden; position: relative; margin-bottom: 20px; box-shadow: 0 0 20px red; display: none; }
        #webcam { width: 100%; height: 100%; object-fit: cover; transform: scaleX(-1); }
        .scan-line { position: absolute; width: 100%; height: 2px; background: var(--accent); top: 0; animation: scan 2s infinite; }
        @keyframes scan { 0% { top: 0; } 100% { top: 100%; } }

        #captcha-box { background: #111; padding: 20px; border-radius: 15px; border: 1px solid #333; text-align: center; width: 280px; }
        .dot { width: 35px; height: 35px; border-radius: 50%; display: inline-block; margin: 5px; cursor: pointer; border: 2px solid transparent; }

        /* INTERFACE */
        header { height: 60px; padding: 0 20px; display: flex; align-items: center; justify-content: space-between; border-bottom: 1px solid #222; background: #000; }
        .wrapper { display: flex; height: calc(100vh - 60px); }
        .sidebar { width: 220px; border-right: 1px solid #222; padding: 15px; display: flex; flex-direction: column; gap: 10px; }
        .content { flex: 1; padding: 20px; overflow-y: auto; }

        /* CARDS */
        .v-card { background: var(--card); border-radius: 12px; border: 1px solid #222; margin-bottom: 25px; position: relative; }
        .delete-btn { position: absolute; top: 10px; right: 10px; background: red; color: white; border: none; border-radius: 5px; cursor: pointer; padding: 5px 10px; z-index: 10; font-weight: bold; }
        .comment-area { background: #000; padding: 10px; border-radius: 8px; font-size: 12px; margin-top: 10px; border: 1px solid #333; }

        .btn { padding: 12px; border-radius: 8px; cursor: pointer; border: none; background: #222; color: white; font-weight: bold; text-align: left; }
        .btn-red { background: var(--accent); text-align: center; width: 100%; }
        .hidden { display: none !important; }
        input, select { padding: 12px; background: #111; border: 1px solid #333; color: white; border-radius: 8px; margin-bottom: 10px; width: 100%; box-sizing: border-box; }
    </style>
</head>
<body>

    <div id="auth-screen">
        <h1 id="login-title" style="color:red;">TOPH SECURITY</h1>
        
        <div id="captcha-box">
            <p id="c-instr" style="color:gold; font-weight:bold;"></p>
            <div id="c-options"></div>
        </div>

        <div id="cam-area" class="cam-circle">
            <video id="webcam" autoplay playsinline></video>
            <div class="scan-line"></div>
        </div>

        <div id="login-form" class="hidden" style="width: 280px; margin-top: 15px;">
            <input type="text" id="l-name" placeholder="Nome do Canal">
            <input type="password" id="l-pass" placeholder="Senha do Dono">
            <button class="btn btn-red" onclick="escanearRosto()">ATIVAR BIOMETRIA</button>
        </div>
    </div>

    <header>
        <div style="font-size: 24px; font-weight: bold; color: red;">TOPH</div>
        <div id="user-header"></div>
    </header>

    <div class="wrapper">
        <nav class="sidebar">
            <button class="btn" onclick="aba('home')">🏠 Início</button>
            <button class="btn" onclick="aba('shorts')">🩳 Shorts</button>
            <button class="btn" onclick="aba('post')">📤 Postar Vídeo</button>
            <button class="btn" onclick="aba('painel')" style="border: 1px solid red; color: red;">🛠️ PAINEL DE BONE</button>
        </nav>

        <main class="content">
            <div id="aba-home"></div>
            <div id="aba-shorts" class="hidden"></div>
            
            <div id="aba-post" class="hidden">
                <div style="max-width:400px; background:#111; padding:20px; border-radius:15px;">
                    <h3>Novo Vídeo</h3>
                    <input type="text" id="v-title" placeholder="Título">
                    <select id="v-type"><option value="normal">Vídeo</option><option value="short">Shorts</option></select>
                    <input type="file" id="v-file" accept="video/*">
                    <button class="btn btn-red" onclick="subir()">IA ANALISAR</button>
                </div>
            </div>

            <div id="aba-painel" class="hidden">
                <h2>Controle Geral (Modo Bone)</h2>
                <div id="painel-info" style="background:#111; padding:20px; border-radius:10px;">
                    <p>Aqui você pode ver todos os vídeos e apagar qualquer um do sistema.</p>
                </div>
            </div>
        </main>
    </div>

    <script>
        let me = { name: "", age: 0, coins: 0, isBoss: false };
        let videos = [];
        const selo = '<span class="toph-check"></span>';

        // 1. MINI GAME (NÃO ROBÔ)
        function initCaptcha() {
            const colors = [{n:'Vermelho', c:'red'}, {n:'Azul', c:'blue'}, {n:'Verde', c:'green'}];
            const target = colors[Math.floor(Math.random()*colors.length)];
            document.getElementById('c-instr').innerText = `CLIQUE NA COR: ${target.n}`;
            const box = document.getElementById('c-options'); box.innerHTML = "";
            colors.sort(()=>Math.random()-0.5).forEach(col => {
                const d = document.createElement('div');
                d.className = 'dot'; d.style.background = col.c;
                d.onclick = () => {
                    if(col.c === target.c) {
                        document.getElementById('captcha-box').classList.add('hidden');
                        document.getElementById('cam-area').style.display = 'block';
                        document.getElementById('login-form').classList.remove('hidden');
                        document.getElementById('login-title').innerText = "IA BIOMETRY";
                        abrirCam();
                    } else { alert("Robô detectado!"); initCaptcha(); }
                };
                box.appendChild(d);
            });
        }
        initCaptcha();

        function abrirCam() {
            navigator.mediaDevices.getUserMedia({video:true}).then(s=>document.getElementById('webcam').srcObject=s);
        }

        // 2. IA DETECTAR ROSTO
        function escanearRosto() {
            const n = document.getElementById('l-name').value;
            const p = document.getElementById('l-pass').value;
            if(!n) return alert("Dê um nome!");

            if(p === "NEToph") {
                me = { name: n, age: "100000000000000000000", isBoss: true };
            } else {
                me = { name: n, age: Math.floor(Math.random()*20)+12, isBoss: false };
            }

            alert(`SISTEMA TOPH:\nRosto Escaneado!\nIdade: ${me.age}`);
            document.getElementById('auth-screen').style.display = 'none';
            document.getElementById('user-header').innerHTML = `@${me.name} ${me.isBoss ? selo : ''}`;
            render();
        }

        function aba(id) {
            document.querySelectorAll('main > div').forEach(d=>d.classList.add('hidden'));
            document.getElementById('aba-'+id).classList.remove('hidden');
        }

        function subir() {
            const t = document.getElementById('v-title').value;
            const f = document.getElementById('v-file').files[0];
            const type = document.getElementById('v-type').value;
            if(!t || !f) return;

            let idadeIA = t.toLowerCase().includes("+18") ? 18 : 0;
            videos.push({ id:Date.now(), title:t, url:URL.createObjectURL(f), type, author:me.name, age:idadeIA, likes:0, boss:me.isBoss, comments:[] });
            aba(type === 'short' ? 'shorts' : 'home'); render();
        }

        // 3. PAINEL DE BONE (APAGAR TUDO)
        function excluir(id) {
            if(confirm("MODO BONE: Deseja deletar este vídeo do sistema?")) {
                videos = videos.filter(v => v.id !== id);
                render();
            }
        }

        function darLike(id) {
            const v = videos.find(x=>x.id===id);
            v.likes++; render();
        }

        function comentar(id) {
            const msg = prompt("Escreva seu comentário:");
            if(msg) {
                videos.find(x=>x.id===id).comments.push({ u:me.name, t:msg, boss:me.isBoss });
                render();
            }
        }

        function render() {
            const h = document.getElementById('aba-home'); h.innerHTML = "";
            const s = document.getElementById('aba-shorts'); s.innerHTML = "";

            videos.forEach(v => {
                const comms = v.comments.map(c => `<div><b>@${c.u}${c.boss?selo:''}:</b> ${c.t}</div>`).join('');
                
                // Botão de excluir aparece para o dono ou criador do vídeo
                const btnExcluir = (me.isBoss || v.author === me.name) ? `<button class="delete-btn" onclick="excluir(${v.id})">Deletar</button>` : '';

                const videoTemplate = `
                    <div style="background:red; font-size:10px; padding:4px; text-align:center;">IA AVISA: +${v.age}</div>
                    ${btnExcluir}
                    <video src="${v.url}" controls style="width:100%"></video>
                    <div style="padding:15px;">
                        <b>${v.title}</b><br><small>@${v.author} ${v.boss?selo:''}</small>
                        <div style="margin-top:10px; display:flex; gap:10px;">
                            <button class="btn" style="text-align:center; flex:1;" onclick="darLike(${v.id})">❤️ ${v.likes}</button>
                            <button class="btn" style="text-align:center; flex:1;" onclick="comentar(${v.id})">💬 Comentar</button>
                        </div>
                        <div class="comment-area">${comms || 'Sem comentários.'}</div>
                    </div>`;

                if(v.type === 'normal') {
                    const div = document.createElement('div'); div.className = 'v-card'; div.innerHTML = videoTemplate; h.appendChild(div);
                } else {
                    const div = document.createElement('div'); div.className = 'short-card';
                    div.innerHTML = `
                        <div style="position:absolute; top:0; width:100%; background:red; z-index:5; font-size:10px; text-align:center;">IA: +${v.age}</div>
                        ${btnExcluir}
                        <video src="${v.url}" class="short-video" loop autoplay muted></video>
                        <div style="position:absolute; right:10px; bottom:80px; display:flex; flex-direction:column; gap:10px;">
                            <button class="btn" style="border-radius:50%;" onclick="darLike(${v.id})">❤️</button>
                            <button class="btn" style="border-radius:50%;" onclick="comentar(${v.id})">💬</button>
                        </div>
                        <div style="position:absolute; bottom:20px; left:15px; width:70%;">
                            <b>${v.title}</b><br><small>@${v.author}</small>
                            <div class="comment-area" style="background:rgba(0,0,0,0.6);">${comms}</div>
                        </div>`;
                    s.appendChild(div);
                }
            });
        }
    </script>
</body>
</html>
