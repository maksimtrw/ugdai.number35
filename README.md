<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Игра: Угадай число</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f9;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .game-box {
            background-color: white;
            padding: 30px 40px;
            border-radius: 10px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            text-align: center;
        }
        h1 {
            color: #333;
        }
        .input-group {
            margin: 20px 0;
        }
        input[type="number"] {
            width: 80%;
            padding: 12px;
            border: 1px solid #ccc;
            border-radius: 5px;
            font-size: 16px;
        }
        button {
            padding: 10px 25px;
            margin-top: 15px;
            font-size: 16px;
            color: white;
            background-color: #007BFF; /* Синий */
            border: none;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        button:hover {
            background-color: #0056b3; /* Темнее при наведении */
        }
        .message {
            margin-top: 20px;
            font-size: 1.1em;
            min-height: 25px; /* Чтобы сообщение не прыгало */
        }
        .attempts {
            margin-top: 15px;
            font-style: italic;
        }
    </style>
</head>
<body>

<div class="game-box">
    <h1>Угадай число</h1>
    <p>Я загадал число от <span id="min">1</span> до <span id="max">100</span>. Попробуй угадать!</p>

    <div class="input-group">
        <input type="number" id="userGuess" placeholder="Введите число" min="1" max="100">
        <button onclick="checkNumber()">Ответить</button>
    </div>

    <div class="message" id="result"></div>
    <div class="attempts" id="attempts">Попыток: 0</div>

    <button onclick="startNewGame()" style="margin-top:25px; padding:8px 20px; font-size:14px;">Заново</button>
</div>

<script>
    // Переменные для игры
    let secretNumber = Math.floor(Math.random() * 100) + 1; // Загаданное число
    let attempts = 0; // Счётчик попыток
    const minInput = document.getElementById('min');
    const maxInput = document.getElementById('max');

    // Функция проверки введённого числа
    function checkNumber() {
        const userInput = document.getElementById('userGuess').value;

        // Проверка на пустое поле
        if (userInput === "") {
             document.getElementById('result').innerText = "Пожалуйста, введите число!";
             return;
        }

        // Преобразуем ввод в число сразу для дальнейших проверок
        const guess = parseInt(userInput);

        // Проверка на выход за границы (сравниваем числа с числами)
        if (guess < parseInt(minInput.textContent) || guess > parseInt(maxInput.textContent)) {
             document.getElementById('result').innerText = `Пожалуйста, введите число в диапазоне от ${minInput.textContent} до ${maxInput.textContent}!`;
             return;
        }
        
        attempts++;

        if (guess === secretNumber) {
             // Победа
             document.getElementById('result').innerText = "🎉 Угадал! Это было число " + secretNumber + ".";
             document.getElementById('result').style.color = "green";
             // Блокируем ввод после победы
             document.getElementById('userGuess').disabled = true;
             document.querySelector('button[onclick="checkNumber()"]').disabled = true;
        } else if (guess < secretNumber) {
             // Число больше
             document.getElementById('result').innerText = "Больше!";
             document.getElementById('result').style.color = "blue";
             minInput.textContent = guess + 1; // Обновляем нижнюю границу
        } else {
             // Число меньше
             document.getElementById('result').innerText = "Меньше!";
             document.getElementById('result').style.color = "red";
             maxInput.textContent = guess - 1; // Обновляем верхнюю границу
        }

        // Обновляем счётчик попыток 
        document.getElementById('attempts').innerText = "Попыток: " + attempts;
    }

    // Функция для начала новой игры
    function startNewGame() {
        secretNumber = Math.floor(Math.random() * 100) + 1;
        attempts = 0;

        document.getElementById('userGuess').value = "";
        document.getElementById('userGuess').disabled = false;
        document.querySelector('button[onclick="checkNumber()"]').disabled = false;

        minInput.textContent = "1";
        maxInput.textContent = "100";

        document.getElementById('result').innerText = "";
        document.getElementById('attempts').innerText = "Попыток: " + attempts;
    }
</script>

</body>
</html>
