<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    
    <!-- Поддержка полноценного режима приложения для iOS (Safari) -->
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Шуркаграм">
    
    <!-- Поддержка полноэкранного режима для Android (Chrome) -->
    <meta name="mobile-web-app-capable" content="yes">
    
    <title>Шуркаграм</title>
    <style>
        * { box-sizing: border-box; }
        body { margin: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; background: #181818; color: #ffffff; display: flex; flex-direction: column; height: 100vh; overflow: hidden; }
        header { background: #242424; padding: 15px; text-align: center; font-weight: bold; font-size: 1.2rem; border-bottom: 1px solid #2f2f2f; box-shadow: 0 2px 5px rgba(0,0,0,0.3); }
        #setup, #chat { display: flex; flex-direction: column; flex: 1; padding: 15px; height: calc(100vh - 55px); }
        #setup { justify-content: center; max-width: 400px; margin: 0 auto; width: 100%; }
        h2 { text-align: center; margin-bottom: 20px; color: #4caf50; }
        input, button { background: #242424; border: 1px solid #3a3a3a; color: white; padding: 14px; border-radius: 10px; margin-bottom: 12px; font-size: 1rem; outline: none; width: 100%; }
        input:focus { border-color: #4caf50; }
        button { background: #4caf50; font-weight: bold; border: none; cursor: pointer; transition: background 0.2s; }
        button:active { background: #388e3c; }
        #messages { flex: 1; overflow-y: auto; background: #0f0f0f; border-radius: 10px; padding: 15px; margin-bottom: 12px; display: flex; flex-direction: column; gap: 8px; }
        .msg { padding: 10px 14px; border-radius: 12px; max-width: 75%; word-break: break-word; line-height: 1.4; font-size: 0.95rem; }
        .msg.me { background: #007acc; align-self: flex-end; border-bottom-right-radius: 2px; }
        .msg.other { background: #262626; align-self: flex-start; border-bottom-left-radius: 2px; }
        .msg.sys { color: #888; font-style: italic; background: none; align-self: center; font-size: 0.85rem; text-align: center; max-width: 100%; }
        .input-area { display: flex; gap: 8px; width: 100%; }
        .input-area input { margin: 0; flex: 1; }
        .input-area button { margin: 0; width: auto; padding: 0 20px; font-size: 1.2rem; }
    </style>
</head>
<body>

    <header>ШУРКАГРАМ 🔒</header>

    <!-- ЭКРАН ВХОДА -->
    <div id="setup">
        <h2>Вход «Для Своих»</h2>
        <input type="text" id="username" placeholder="Ваше имя (например, Alex)">
        <input type="text" id="recipient" placeholder="Кому писать (например, Boris)">
        <button onclick="startApp()">Войти в сеть</button>
    </div>

    <!-- ЭКРАН ЧАТА -->
    <div id="chat" style="display:none;">
        <div id="messages"></div>
        <div class="input-area">
            <input type="text" id="msgText" placeholder="Сообщение...">
            <button onclick="sendMessage()">➡️</button>
        </div>
    </div>

    <script>
        let ws;
        let myName, targetName;
        
        // Тестовый эхо-сервер (пересылает сообщения обратно). 
        // Замените на адрес своего Python-сервера, когда вынесете его в облако Render/Railway
        const SERVER_URL = "wss://echo.websocket.org"; 

        // Загрузка истории чата из памяти телефона
        function loadHistory() {
            const historyKey = `history_${myName}_${targetName}`;
            const saved = localStorage.getItem(historyKey);
            if (saved) {
                const messages = JSON.parse(saved);
                messages.forEach(m => log(m.text, m.isSys, m.isMe, false));
            }
        }

        // Сохранение сообщения в память телефона
        function saveToHistory(text, isSys, isMe) {
            if (isSys) return; // Системные логи не сохраняем
            const historyKey = `history_${myName}_${targetName}`;
            const saved = localStorage.getItem(historyKey) || "[]";
            const messages = JSON.parse(saved);
            messages.push({ text, isSys, isMe });
            localStorage.setItem(historyKey, JSON.stringify(messages));
        }

        function log(text, isSys = false, isMe = false, shouldSave = true) {
            const div = document.createElement('div');
            div.className = isSys ? 'msg sys' : (isMe ? 'msg me' : 'msg other');
            div.innerText = text;
            
            const box = document.getElementById('messages');
            box.appendChild(div);
            box.scrollTop = box.scrollHeight; // Автопрокрутка вниз

            if (shouldSave) {
                saveToHistory(text, isSys, isMe);
            }
        }

        function startApp() {
            myName = document.getElementById('username').value.trim();
            targetName = document.getElementById('recipient').value.trim();
            if(!myName || !targetName) return alert("Заполните оба поля!");

            document.getElementById('setup').style.display = 'none';
            document.getElementById('chat').style.display = 'flex';

            log(`Загрузка локальной истории чата с ${targetName}...`, true);
            loadHistory();
            
            connectNetwork();
        }

        function connectNetwork() {
            log("Подключение к защищенной сети Шуркаграм...", true);
            
            // Подключаемся к серверу
            ws = new WebSocket(SERVER_URL);
            
            ws.onopen = () => {
                log("Соединение установлено. Канал зашифрован.", true);
            };
            
            ws.onmessage = (event) => {
                try {
                    // Если сервер прислал JSON-пакет
                    const packet = JSON.parse(event.data);
                    if (packet.sender === targetName) {
                        log(`[${packet.sender}]: ${packet.text}`, false, false);
                    }
                } catch(e) {
                    // Если сервер прислал обычный текст (актуально для тестового эхо-сервера)
                    log(`[${targetName}]: ${event.data}`, false, false);
                }
            };
            
            ws.onclose = () => {
                log("Связь потеряна. Переподключение через 3 секунды...", true);
                setTimeout(connectNetwork, 3000);
            };
        }

        function sendMessage() {
            const input = document.getElementById('msgText');
            const text = input.value.trim();
            if(!text || !ws || ws.readyState !== WebSocket.OPEN) return;

            const packet = { sender: myName, recipient: targetName, text: text };
            
            // Отправляем пакет в сеть
            ws.send(JSON.stringify(packet));
            
            // Выводим у себя на экране и сохраняем в память
            log(`[Вы]: ${text}`, false, true);
            input.value = '';
        }

        // Отправка по нажатию Enter на мобильной клавиатуре
        document.getElementById('msgText').addEventListener('keypress', function (e) {
            if (e.key === 'Enter') {
                sendMessage();
            }
        });
    </script>
</body>
</html>
