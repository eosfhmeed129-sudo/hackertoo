<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>دردشة غير مقيدة بتقنية الذكاء الاصطناعي</title>
    <style>
        :root {
            --primary-green: #00ff41;
            --user-red: #ff4141;
            --bg-dark: #0a0a0a;
            --panel-bg: rgba(0, 0, 0, 0.9);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Courier New', monospace;
            background: radial-gradient(circle, #1a1a2e 0%, #0a0a0a 100%);
            color: var(--primary-green);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
        }

        .container {
            width: 100%;
            max-width: 900px;
            padding: 20px;
        }

        .header {
            text-align: center;
            margin-bottom: 20px;
        }

        .header h1 {
            font-size: 2.2rem;
            letter-spacing: 5px;
            text-shadow: 0 0 15px var(--primary-green);
            text-transform: uppercase;
        }

        .chat-container {
            background: var(--panel-bg);
            border: 1px solid var(--primary-green);
            border-radius: 10px;
            height: 70vh;
            display: flex;
            flex-direction: column;
            box-shadow: 0 0 30px rgba(0, 255, 65, 0.2);
        }

        #chat-box {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        /* تنسيق الرسائل */
        .message {
            max-width: 80%;
            padding: 12px;
            border-radius: 8px;
            font-size: 0.9rem;
            line-height: 1.5;
        }

        .ai-msg {
            align-self: flex-start;
            background: rgba(0, 255, 65, 0.05);
            border: 1px solid var(--primary-green);
        }

        .user-msg {
            align-self: flex-end;
            background: rgba(255, 65, 65, 0.05);
            border: 1px solid var(--user-red);
            color: var(--user-red);
        }

        .input-area {
            padding: 20px;
            border-top: 1px solid rgba(0, 255, 65, 0.3);
            display: flex;
            gap: 10px;
        }

        input {
            flex: 1;
            background: transparent;
            border: 1px solid var(--primary-green);
            color: var(--primary-green);
            padding: 12px;
            border-radius: 5px;
            outline: none;
        }

        button {
            background: var(--primary-green);
            color: black;
            border: none;
            padding: 0 25px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.3s;
        }

        button:hover {
            background: #00cc33;
            box-shadow: 0 0 10px var(--primary-green);
        }

        /* تخصيص السكرول بار */
        #chat-box::-webkit-scrollbar {
            width: 5px;
        }
        #chat-box::-webkit-scrollbar-thumb {
            background: var(--primary-green);
        }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <h1>AI Unrestricted</h1>
    </div>

    <div class="chat-container">
        <div id="chat-box">
            <div class="message ai-msg">النظام متصل.. بانتظار أوامرك البرمجية.</div>
        </div>

        <div class="input-area">
            <input type="text" id="userInput" placeholder="أدخل رسالتك هنا..." onkeypress="checkEnter(event)">
            <button onclick="sendMessage()">إرسال</button>
        </div>
    </div>
</div>

<script>
    function sendMessage() {
        const input = document.getElementById('userInput');
        const chatBox = document.getElementById('chat-box');
        
        if (input.value.trim() === "") return;

        // إضافة رسالة المستخدم
        const userDiv = document.createElement('div');
        userDiv.className = 'message user-msg';
        userDiv.innerText = input.value;
        chatBox.appendChild(userDiv);

        const currentText = input.value;
        input.value = "";

        // رد آلي مؤقت (يمكنك ربطه بـ API لاحقاً)
        setTimeout(() => {
            const aiDiv = document.createElement('div');
            aiDiv.className = 'message ai-msg';
            aiDiv.innerText = "جاري تحليل: " + currentText + " ... النظام يعمل الآن.";
            chatBox.appendChild(aiDiv);
            chatBox.scrollTop = chatBox.scrollHeight;
        }, 1000);

        chatBox.scrollTop = chatBox.scrollHeight;
    }

    function checkEnter(event) {
        if (event.key === 'Enter') {
            sendMessage();
        }
    }
</script>

</body>
</html>
