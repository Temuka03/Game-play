
<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Advanced Calculator</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg,#101020,#24244b);
    font-family: Arial, sans-serif;
    padding: 20px;
}

.calculator {
    width: 390px;
    max-width: 100%;
    background: #202038;
    padding: 20px;
    border-radius: 25px;
    box-shadow: 0 15px 50px #0008;
}

.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    color: white;
    margin-bottom: 15px;
}

.header h2 {
    font-size: 19px;
}

.header button {
    background: #393957;
    color: white;
    border: none;
    padding: 9px;
    border-radius: 8px;
}

.screen {
    background: #111120;
    border-radius: 15px;
    padding: 15px;
    margin-bottom: 15px;
}

#expression {
    width: 100%;
    background: none;
    border: none;
    outline: none;
    color: #aaa;
    text-align: right;
    font-size: 17px;
}

#display {
    width: 100%;
    background: none;
    border: none;
    outline: none;
    color: white;
    text-align: right;
    font-size: 35px;
    margin-top: 10px;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(5,1fr);
    gap: 8px;
}

button {
    height: 53px;
    border: none;
    border-radius: 12px;
    background: #343451;
    color: white;
    font-size: 16px;
    cursor: pointer;
    transition: .2s;
}

button:hover {
    filter: brightness(1.3);
    transform: scale(1.04);
}

.operator { background: #5555a0; }
.function { background: #41416b; }
.clear { background: #d94b58; }
.equal {
    background: #16a879;
    grid-column: span 2;
}

.history {
    margin-top: 18px;
    color: white;
}

.history h3 {
    font-size: 16px;
}

#historyList {
    max-height: 120px;
    overflow-y: auto;
    color: #bbb;
    font-size: 13px;
}

.history-item {
    padding: 7px;
    border-bottom: 1px solid #444;
    cursor: pointer;
}

.light {
    background: #e9e9f5;
}

.light .calculator {
    background: white;
}

.light .header,
.light .history {
    color: #222;
}

.light .screen {
    background: #eeeeF5;
}

.light #display {
    color: #222;
}

.light button:not(.equal):not(.clear) {
    background: #d8d8e9;
    color: #222;
}
</style>
</head>

<body>

<div class="calculator">

    <div class="header">
        <h2>🧮 SCIENTIFIC CALC</h2>
        <button onclick="toggleTheme()">🌙 / ☀️</button>
    </div>

    <div class="screen">
        <input id="expression" readonly placeholder="Тоо оруулна уу">
        <input id="display" readonly value="0">
    </div>

    <div class="buttons">

        <button class="clear" onclick="clearAll()">AC</button>
        <button onclick="backspace()">⌫</button>
        <button onclick="add('(')">(</button>
        <button onclick="add(')')">)</button>
        <button class="operator" onclick="add('/')">÷</button>

        <button class="function" onclick="scientific('sin')">sin</button>
        <button class="function" onclick="scientific('cos')">cos</button>
        <button class="function" onclick="scientific('tan')">tan</button>
        <button class="function" onclick="scientific('sqrt')">√</button>
        <button class="operator" onclick="add('*')">×</button>

        <button class="function" onclick="scientific('log')">log</button>
        <button class="function" onclick="scientific('ln')">ln</button>
        <button class="function" onclick="add('Math.PI')">π</button>
        <button class="function" onclick="add('Math.E')">e</button>
        <button class="operator" onclick="add('-')">−</button>

        <button onclick="add('7')">7</button>
        <button onclick="add('8')">8</button>
        <button onclick="add('9')">9</button>
        <button class="function" onclick="add('**2')">x²</button>
        <button class="operator" onclick="add('+')">+</button>

        <button onclick="add('4')">4</button>
        <button onclick="add('5')">5</button>
        <button onclick="add('6')">6</button>
        <button class="function" onclick="add('**')">xʸ</button>
        <button class="function" onclick="add('%')">%</button>

        <button onclick="add('1')">1</button>
        <button onclick="add('2')">2</button>
        <button onclick="add('3')">3</button>
        <button class="function" onclick="add('.')">.</button>
        <button class="function" onclick="toggleAngle()">DEG</button>

        <button onclick="add('0')">0</button>
        <button class="function" onclick="add('Math.PI')">π</button>
        <button class="function" onclick="add('**3')">x³</button>
        <button class="equal" onclick="calculate()">=</button>

    </div>

    <div class="history">
        <h3>📜 Тооцооллын түүх</h3>
        <div id="historyList">Одоогоор хоосон байна.</div>
        <button onclick="clearHistory()" style="width:100%;margin-top:8px">
            Түүх арилгах
        </button>
    </div>

</div>

<script>
const display = document.getElementById("display");
const expression = document.getElementById("expression");
const historyList = document.getElementById("historyList");

let angleMode = "DEG";
let history = [];

function add(value) {
    if (display.value === "0" && /^[0-9.]$/.test(value)) {
        expression.value = value;
    } else {
        expression.value += value;
    }
    display.value = expression.value;
}

function clearAll() {
    expression.value = "";
    display.value = "0";
}

function backspace() {
    expression.value = expression.value.slice(0,-1);
    display.value = expression.value || "0";
}

function toggleAngle() {
    angleMode = angleMode === "DEG" ? "RAD" : "DEG";
    document.querySelector(".buttons button:last-of-type").textContent = angleMode;
}

function scientific(fn) {
    const value = Number(display.value);

    if (!Number.isFinite(value)) return;

    let result;

    switch(fn) {
        case "sin":
            result = Math.sin(angleMode === "DEG" ? value*Math.PI/180 : value);
            break;
        case "cos":
            result = Math.cos(angleMode === "DEG" ? value*Math.PI/180 : value);
            break;
        case "tan":
            result = Math.tan(angleMode === "DEG" ? value*Math.PI/180 : value);
            break;
        case "sqrt":
            result = Math.sqrt(value);
            break;
        case "log":
            result = Math.log10(value);
            break;
        case "ln":
            result = Math.log(value);
            break;
    }

    if (!Number.isFinite(result)) {
        display.value = "Алдаа";
        return;
    }

    expression.value = fn + "(" + value + ")";
    display.value = Number(result.toPrecision(12));
}

function calculate() {
    try {
        let exp = expression.value;

        if (!exp || !/^[0-9+\-*/().% ]+$/.test(exp)) {
            throw new Error("Invalid");
        }

        let result = Function(
            '"use strict"; return (' + exp + ')'
        )();

        if (!Number.isFinite(result)) {
            throw new Error("Invalid");
        }

        history.unshift(exp + " = " + result);
        expression.value = String(result);
        display.value = result;
        updateHistory();

    } catch {
        display.value = "Алдаа!";
    }
}

function updateHistory() {
    historyList.innerHTML = "";

    history.forEach(item => {
        const div = document.createElement("div");
        div.className = "history-item";
        div.textContent = item;
        div.onclick = () => {
            expression.value = item.split(" = ")[0];
            display.value = expression.value;
        };
        historyList.appendChild(div);
    });
}

function clearHistory() {
    history = [];
    historyList.textContent = "Одоогоор хоосон байна.";
}

function toggleTheme() {
    document.body.classList.toggle("light");
}

document.addEventListener("keydown", e => {
    if (/^[0-9.+\-*/()%]$/.test(e.key)) {
        add(e.key);
    } else if (e.key === "Enter") {
        calculate();
    } else if (e.key === "Backspace") {
        backspace();
    } else if (e.key === "Escape") {
        clearAll();
    }
});
</script>

</body>
</html>
