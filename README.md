<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lucky Jackpot</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  background: linear-gradient(135deg, #120b27, #30104a);
  color: white;
  font-family: Arial, sans-serif;
  text-align: center;
  padding: 25px 15px;
}

.container {
  max-width: 500px;
  margin: 30px auto;
  padding: 25px;
  background: #211535;
  border: 2px solid gold;
  border-radius: 20px;
  box-shadow: 0 0 30px #a855f7;
}

h1 {
  color: gold;
  font-size: 34px;
}

input {
  padding: 14px;
  width: 90%;
  border-radius: 10px;
  border: none;
  margin: 10px;
  font-size: 17px;
}

button {
  background: linear-gradient(90deg, #ffb700, #ff6a00);
  border: none;
  padding: 15px 25px;
  border-radius: 12px;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  margin: 10px;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.machine {
  display: flex;
  justify-content: center;
  gap: 12px;
  margin: 30px 0;
}

.reel {
  background: white;
  color: #20102c;
  width: 90px;
  height: 95px;
  border-radius: 15px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 48px;
  box-shadow: inset 0 0 12px #999;
}

.balance {
  color: #39ff9c;
  font-size: 25px;
  font-weight: bold;
}

.jackpot {
  color: gold;
  font-size: 25px;
  font-weight: bold;
  margin: 20px;
}

#message {
  min-height: 55px;
  font-size: 20px;
  margin: 20px 0;
}

.hidden {
  display: none;
}

small {
  color: #c8b7dd;
}
</style>
</head>

<body>

<div class="container">

  <h1>🎰 LUCKY JACKPOT 🎰</h1>

  <div id="login">
    <h2>Willkommen!</h2>
    <p>Wie heißt du?</p>
    <input id="username"
      type="text"
      maxlength="20"
      placeholder="Dein Name eingeben">

    <br>
    <button onclick="login()">ANMELDEN</button>
  </div>

  <div id="game" class="hidden">

    <h2>Hallo <span id="player"></span>!</h2>

    <div class="balance">
      Guthaben: <span id="money">1000</span> €
    </div>

    <div class="jackpot">
      🏆 JACKPOT: 10.000 €
    </div>

    <div class="machine">
      <div class="reel" id="r1">🍒</div>
      <div class="reel" id="r2">🍋</div>
      <div class="reel" id="r3">🍇</div>
    </div>

    <button id="spin" onclick="spin()">
      🎰 DREHEN (10 €)
    </button>

    <div id="message">
      Viel Glück!
    </div>

    <small>
      Jackpot-Chance: 20 % pro Dreh<br>
      Alle Beträge sind virtuelle Spielpunkte.
    </small>

  </div>
</div>

<script>

let balance = 1000;
let name = "";

const symbols = [
  "🍒", "🍋", "🍇", "🍉",
  "⭐", "💎", "7️⃣"
];

function login() {
  const input = document.getElementById("username");
  name = input.value.trim();

  if (!name) {
    alert("Bitte gib deinen Namen ein!");
    return;
  }

  document.getElementById("player").textContent = name;
  document.getElementById("login").classList.add("hidden");
  document.getElementById("game").classList.remove("hidden");

  updateBalance();
}

function updateBalance() {
  document.getElementById("money").textContent =
    balance.toLocaleString("de-DE");

  document.getElementById("spin").disabled =
    balance < 10;
}

function randomSymbol() {
  return symbols[Math.floor(Math.random() * symbols.length)];
}

function spin() {
  if (balance < 10) {
    document.getElementById("message").textContent =
      "Dein Guthaben reicht nicht mehr!";
    return;
  }

  const button = document.getElementById("spin");
  button.disabled = true;

  balance -= 10;
  updateBalance();

  document.getElementById("message").textContent =
    "Die Walzen drehen sich...";

  // Animation
  let count = 0;

  const animation = setInterval(() => {
    document.getElementById("r1").textContent = randomSymbol();
    document.getElementById("r2").textContent = randomSymbol();
    document.getElementById("r3").textContent = randomSymbol();

    count++;

    if (count >= 12) {
      clearInterval(animation);
      finishSpin();
    }
  }, 120);
}

function finishSpin() {

  const jackpotRoll = Math.random() * 100;
  let win = 0;
  let result = "";

  // 20 % Jackpot-Chance
  if (jackpotRoll < 20) {

    win = 10000;

    document.getElementById("r1").textContent = "7️⃣";
    document.getElementById("r2").textContent = "7️⃣";
    document.getElementById("r3").textContent = "7️⃣";

    result = "🏆 JACKPOT!!! Du gewinnst 10.000 €!";

  } else {

    // Die übrigen 80 % werden aufgeteilt
    const roll = Math.random() * 100;

    if (roll < 25) {
      win = 0;
      result = "Leider kein Gewinn. Versuch es erneut!";
    }
    else if (roll < 50) {
      win = 50;
      result = "🍒 Kleiner Gewinn: 50 €!";
    }
    else if (roll < 70) {
      win = 100;
      result = "⭐ Super! Du gewinnst 100 €!";
    }
    else if (roll < 90) {
      win = 250;
      result = "💎 Stark! Du gewinnst 250 €!";
    }
    else {
      win = 500;
      result = "🔥 MEGA! Du gewinnst 500 €!";
    }

    document.getElementById("r1").textContent = randomSymbol();
    document.getElementById("r2").textContent = randomSymbol();
    document.getElementById("r3").textContent = randomSymbol();
  }

  balance += win;

  document.getElementById("message").textContent = result;

  updateBalance();

  document.getElementById("spin").disabled =
    balance < 10;
}

</script>

</body>
</html>
