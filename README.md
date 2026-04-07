[quidditchfangame.html](https://github.com/user-attachments/files/26529583/quidditchfangame.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Who's the famous fan?</title>
<style>
  /* Body and layout */
  body { 
    font-family: Georgia, serif; 
    display: flex; 
    flex-direction: column; 
    align-items: center; 
    padding: 30px; 
    background: #f5f1e8; 
  }

  /* Title */
  h1 { 
    margin-bottom: 20px; 
    font-family: "Georgia", Charcoal, serif; 
    color: #4b2e83; 
    text-shadow: 1px 1px 2px #d1c4e9;
    text-align: center;
  }

  /* Score display */
  .score { 
    font-size: 20px; 
    margin-bottom: 20px; 
    color: #3e1f5b;
  }

  /* Reset button */
  button { 
    padding: 10px 20px; 
    font-size: 16px; 
    margin-bottom: 20px; 
    cursor: pointer; 
    border-radius: 5px; 
    border: none; 
    background: #6a1b9a; 
    color: white; 
    font-family: Georgia, serif;
  }

  /* Container grid */
  .container { 
    display: grid; 
    grid-template-columns: 1fr 1fr; 
    gap: 40px; 
    width: 100%;
    max-width: 600px;
  }

  /* Columns */
  .column { 
    display: flex; 
    flex-direction: column; 
    gap: 10px; 
  }

  /* Cards */
  .card { 
    background: #fff8dc; 
    padding: 15px; 
    border-radius: 8px; 
    cursor: pointer; 
    text-align: center; 
    box-shadow: 0 2px 5px rgba(0,0,0,0.2); 
    transition: background 0.3s, transform 0.2s;
    font-family: Georgia, serif;
    font-size: 16px;
    position: relative;
    overflow: hidden;
  }

  .card:hover { 
    transform: scale(1.03); 
    background: #fff0b3;
  }

  .matched { 
    background: #a0e6a0; 
    cursor: default; 
  }

  /* Win message */
  #winMessage { 
    display: none; 
    font-family: "Georgia", Charcoal, serif; 
    font-size: 28px; 
    color: #d35400; 
    text-shadow: 2px 2px 5px #f9e79f; 
    margin-top: 20px;
    text-align: center;
  }

  /* Sparkle effect */
  .sparkle {
    position: absolute;
    width: 15px;
    height: 15px;
    background: blue;
    border-radius: 100%;
    pointer-events: none;
    animation: sparkleAnim 0.6s ease-out forwards;
  }

  @keyframes sparkleAnim {
    0% { opacity: 1; transform: scale(0.5) translate(0,0); }
    50% { opacity: 1; transform: scale(1.2) translate(5px,-10px); }
    100% { opacity: 0; transform: scale(0) translate(10px,-20px); }
  }

  /* Mobile responsiveness */
  @media (max-width: 600px) {
    .container {
      grid-template-columns: 1fr; /* stack columns vertically */
      gap: 20px;
    }
    .card {
      font-size: 18px;
      padding: 20px;
    }
    .score { font-size: 24px; }
    #winMessage { font-size: 32px; }
    button { font-size: 18px; padding: 12px 25px; }
  }
</style>
</head>
<body>

<h1>Who's the famous fan?</h1>
<div class="score">Score: <span id="score">0</span></div>
<button id="resetBtn">Reset Game</button>

<div class="container">
  <div class="column" id="teams"></div>
  <div class="column" id="fans"></div>
</div>

<div id="winMessage">✨ You Win! ✨</div>

<script>
// Data for the game
const teams = [
  {name: "Chudley Cannons", pair: 1},
  {name: "Holyhead Harpies", pair: 2},
  {name: "Kenmare Kestrals", pair: 3},
  {name: "Montrose Magpies", pair: 4},
  {name: "Puddlemere United", pair: 5},
  {name: "Tutshill Tornadoes", pair: 6},
  {name: "Wimbourne Wasps", pair: 7}
];

const fans = [
  {name: "Ron Weasley", pair: 1},
  {name: "Horace Slughorn", pair: 2},
  {name: "Seamus Finnegan", pair: 3},
  {name: "Minerva McGonagall", pair: 4},
  {name: "Albus Dumbledore", pair: 5},
  {name: "Cho Chang", pair: 6},
  {name: "Kennilworthy Whisp (JK Rowling)", pair: 7}
];

// Shuffle function
function shuffle(array) {
  for (let i = array.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [array[i], array[j]] = [array[j], array[i]];
  }
  return array;
}

// Render cards
function renderCards() {
  const teamsCol = document.getElementById('teams');
  const fansCol = document.getElementById('fans');
  teamsCol.innerHTML = '';
  fansCol.innerHTML = '';
  shuffle(teams).forEach(item => {
    const div = document.createElement('div');
    div.classList.add('card');
    div.dataset.pair = item.pair;
    div.textContent = item.name;
    teamsCol.appendChild(div);
  });
  shuffle(fans).forEach(item => {
    const div = document.createElement('div');
    div.classList.add('card');
    div.dataset.pair = item.pair;
    div.textContent = item.name;
    fansCol.appendChild(div);
  });
}

// Sparkle effect
function createSparkle(card) {
  const sparkle = document.createElement('div');
  sparkle.className = 'sparkle';
  sparkle.style.left = Math.random() * 80 + '%';
  sparkle.style.top = Math.random() * 80 + '%';
  card.appendChild(sparkle);
  setTimeout(() => sparkle.remove(), 600);
}

// Game logic
let firstCard = null;
let score = 0;
const totalPairs = teams.length;

function addCardListeners() {
  document.querySelectorAll('.card').forEach(card => {
    card.addEventListener('click', () => {
      if (card.classList.contains('matched') || card === firstCard) return;

      card.style.backgroundColor = '#ffe680';
      if (!firstCard) {
        firstCard = card;
      } else {
        if (firstCard.dataset.pair === card.dataset.pair) {
          firstCard.classList.add('matched');
          card.classList.add('matched');
          // Add sparkles
          createSparkle(firstCard);
          createSparkle(card);

          score++;
          document.getElementById('score').textContent = score;

          if (score === totalPairs) {
            document.getElementById('winMessage').style.display = 'block';
          }
        } else {
          setTimeout(() => {
            firstCard.style.backgroundColor = '#fff8dc';
            card.style.backgroundColor = '#fff8dc';
          }, 800);
        }
        firstCard = null;
      }
    });
  });
}

// Reset game
function resetGame() {
  score = 0;
  document.getElementById('score').textContent = score;
  document.getElementById('winMessage').style.display = 'none';
  renderCards();
  addCardListeners();
}

// Initialize game
resetGame();
document.getElementById('resetBtn').addEventListener('click', resetGame);
</script>

</body>
</html>
