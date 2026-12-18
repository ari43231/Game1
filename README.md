
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Lucky Jackpot</title>
<style>
* { box-sizing: border-box; }

body {
  background: linear-gradient(135deg,#10091f,#351052);
  color: white;
  font-family: Arial,sans-serif;
  text-align: center;
  padding: 15px;
}

.container {
  max-width: 500px;
  margin: 20px auto;
  padding: 25px;
  background: #211535;
  border: 2px solid gold;
  border-radius: 20px;
  box-shadow: 0 0 25px #a855f7;
}

h1 { color: gold; }

input {
  padding: 13px;
  border-radius: 10px;
  border: none;
  margin: 10px;
  width: 85%;
  font-size: 18px;
  text-align: center;
}

button {
  background: linear-gradient(90deg,#ffbd00,#ff6900);
  border: none;
  padding: 15px 25px;
  border-radius: 12px;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  margin: 10px;
}

button:disabled {
  opacity: .4;
  cursor: not-allowed;
}

.balance {
  color: #39ff9c;
  font-size: 24px;
  margin: 15px;
}

.jackpot {
  color: gold;
  font-size: 24px;
  margin: 20px;
}

.machine {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin: 25px 0;
}

.reel {
  background: white;
  color: #222;
  width: 90px;
  height: 95px;
  border-radius: 15px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 43px;
}

#message {
  min-height: 60px;
  font-size: 19px;
  margin: 20px;
}

.hidden { display:none; }

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}

td, th {
  padding: 8px;
  border-bottom: 1px solid #554366;
}

small { color: #cbbbdc; }
</style>
</head>

<body>

<div class="container">

<h1>🎰 LUCKY JACKPOT 🎰</h1>

<div id="login">
  <h2>Willkommen!</h2>
  <input id="username" maxlength="20"
  placeholder="Dein Name">
  <br>
  <button onclick="login()">ANMELDEN</button>
</div>

<div id="game" class="hidden">

  <h2>Hallo <span id="player"></span>!</h2>

  <div class="balance">
    Guthaben: <span id="money">1000</span> Punkte
  </div>

  <div class="jackpot">
    🏆 JACKPOT: 10.000 Punkte
  </div>

  <div class="machine">
    <div class="reel" id="r1">🍒</div>
    <div class="reel" id="r2">🍋</div>
    <div class="reel" id="r3">🍇</div>
  </div>

  <h3>Deine Punktezahl</h3>

  <input
    type="number"
    id="stake"
    min="1"
    max="1000"
    step="1"
    value="10"
  >

  <br>

  <button id="spin" onclick="spin()">
    🎰 DREHEN
  </button>

  <div id="message">Viel Glück!</div>

  <h3>🏆 Gewinnübersicht</h3>

  <table>
    <tr><th>Ergebnis</th><th>Bonus</th></tr>
    <tr><td>🍒🍒🍒</td><td>2x</td></tr>
    <tr><td>🍋🍋🍋</td><td>3x</td></tr>
    <tr><td>🍇🍇🍇</td><td>4x</td></tr>
    <tr><td>🍉🍉🍉</td><td>5x</td></tr>
    <tr><td>⭐⭐⭐</td><td>7x</td></tr>
    <tr><td>💎💎💎</td><td>10x</td></tr>
    <tr><td>7️⃣7️⃣7️⃣</td><td>Jackpot</td></tr>
  </table>

  <br>
  <small>
    7 % Jackpot-Chance pro Dreh.<br>
    Nur virtuelle Spielpunkte.
  </small>

</div>
</div>

<script>

let balance = 1000;
let name = "";
let spinning = false;

const symbols = [
  "🍒","🍋","🍇","🍉","⭐","💎","7️⃣"
];

const multipliers = {
  "🍒": 2,
  "🍋": 3,
  "🍇": 4,
  "🍉": 5,
  "⭐": 7,
  "💎": 10
};

function login() {
  name = document.getElementById("username")
    .value.trim();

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
}

function randomSymbol() {
  return symbols[Math.floor(Math.random()*symbols.length)];
}

function wait(ms) {
  return new Promise(resolve => setTimeout(resolve,ms));
}

async function spin() {

  if (spinning) return;

  const stake = Number(
    document.getElementById("stake").value
  );

  if (!Number.isSafeInteger(stake) ||
      stake < 1 ||
      stake > balance) {
    alert("Bitte gib eine gültige Punktezahl ein!");
    return;
  }

  spinning = true;

  const button = document.getElementById("spin");
  button.disabled = true;
  button.textContent = "⏳ DREHT...";

  document.getElementById("stake").disabled = true;

  const reels = [
    document.getElementById("r1"),
    document.getElementById("r2"),
    document.getElementById("r3")
  ];

  balance -= stake;
  updateBalance();

  document.getElementById("message").textContent =
    "Die Walzen drehen sich...";

  const animation = setInterval(() => {
    reels.forEach(reel => {
      reel.textContent = randomSymbol();
    });
  },80);

  await wait(1200);
  clearInterval(animation);

  const result = [
    randomSymbol(),
    randomSymbol(),
    randomSymbol()
  ];

  for (let i=0; i<3; i++) {
    reels[i].textContent = result[i];
    await wait(250);
  }

  finishSpin(result, stake);

  await wait(2000);

  spinning = false;
  button.disabled = false;
  button.textContent = "🎰 ERNEUT DREHEN";
  document.getElementById("stake").disabled = false;
}

function finishSpin(result, stake) {

  let win = 0;
  let message = "";

  // Jackpot: 7 %
  if (Math.random() < 0.07) {

    win = Math.min(10000, stake * 10);
    message = "🏆 JACKPOT! +" +
      win.toLocaleString("de-DE") + " Punkte!";

  } else {

    const equal =
      result[0] === result[1] &&
      result[1] === result[2];

    if (equal && Math.random() < 0.20) {

      if (result[0] === "7️⃣") {
        win = 10000;
      } else {
        win = stake * 2;
      }

      message = "⭐ DREI GLEICHE! +" +
        win.toLocaleString("de-DE") + " Punkte!";

    } else if (equal &&
               multipliers[result[0]]) {

      const multiplier = multipliers[result[0]];
      win = stake * multiplier;

      message = "🎉 GEWINN! " + multiplier +
        "x = +" + win.toLocaleString("de-DE") +
        " Punkte!";

    } else {

      message = "Diesmal leider kein Gewinn!";
    }
  }

  balance += win;
  updateBalance();

  document.getElementById("message").textContent =
    message;
}

</script>

</body>
</html>
