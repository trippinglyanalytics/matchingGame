# Star Wars Matching Game - Complete Recreation Guide

A comprehensive, beginner-friendly guide to recreating this HTML5, CSS, and JavaScript matching card game from scratch.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [File Structure](#file-structure)
3. [Step-by-Step Rebuild Process](#step-by-step-rebuild-process)
4. [Game Logic Explained](#game-logic-explained)
5. [Testing](#testing)
6. [Enhancement Ideas](#enhancement-ideas)

---

## Project Overview

### What the Matching Game Does
The **Star Wars Matching Game** is a classic memory card game where players flip cards to find matching pairs. The game features:
- 12 cards arranged in a 4x3 grid
- 6 unique Star Wars character images (each appears twice)
- A flip counter to track total card flips
- A match counter to track successful pairs
- Audio feedback for card clicks, matches, and winning
- Visual animations when cards flip and match
- A reset button to start a new game

### How the Star Wars Theme is Used
The game incorporates the Star Wars universe through:
- **Background**: Space-themed background image
- **Card Backs**: Star Wars logo design
- **Card Faces**: 6 different Star Wars character images (Darth Vader, Yoda, Stormtrooper, etc.)
- **Typography**: Retro pixel-style "Press Start 2P" font
- **Colors**: Classic Star Wars gold/yellow text with green shadow
- **Tagline**: "May the Force Be With You"

### The Goal of the Game
Players must:
1. Click cards to flip them and reveal the character images
2. Find all 6 matching pairs by remembering card positions
3. Complete the game in as few flips as possible
4. When all 6 pairs are matched, a winning sound plays

---

## File Structure

Your project should have the following structure:

```
matching-game/
├── index.html           # Main HTML page
├── style.css            # All styling and animations
├── script.js            # Game logic and functionality
├── provided.js          # Helper functions and testing suite
├── img/                 # Image assets folder
│   ├── starwars.jpg            # Background image
│   ├── backcardStarWars.png    # Card back design
│   ├── image-1.png             # Character 1 (pair)
│   ├── image-2.png             # Character 2 (pair)
│   ├── image-3.png             # Character 3 (pair)
│   ├── image-4.png             # Character 4 (pair)
│   ├── image-5.png             # Character 5 (pair)
│   └── image-6.png             # Character 6 (pair)
└── audio/               # Sound effects folder
    ├── click.wav        # Card flip sound
    ├── match.wav        # Match found sound
    └── win.wav          # Game won sound
```

### File Purposes

**index.html**
- Defines the page structure
- Contains the header, game container, and reset button
- Links to external CSS frameworks (Bootstrap) and fonts
- Loads all JavaScript files in the correct order

**style.css**
- Defines card dimensions and layout
- Creates card flip animations using CSS transforms
- Styles the 6 different card face images
- Implements the background and color scheme
- Adds glow effects for matched cards

**script.js**
- Contains all game logic functions
- Creates and manages card elements
- Handles card flipping and matching
- Updates counters and plays sounds
- Determines win conditions

**provided.js**
- Contains helper functions (already provided)
- Sets up audio objects
- Includes testing suite for debugging
- Handles the click event setup for cards

**img/ folder**
- Stores all Star Wars-themed visual assets
- Background image for the game board
- Card back design (seen when cards are face-down)
- Six unique character images for matching pairs

**audio/ folder**
- Contains sound effects for game interactions
- Provides audio feedback for player actions

---

## Step-by-Step Rebuild Process

### Step 1: Create the HTML Structure

Create `index.html` with the following structure:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>Matching StarWars Game</title>

  <!-- CSS Libraries -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="style.css" rel="stylesheet" type="text/css" />

  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
</head>

<body>
  <!-- Game Header -->
  <header>
    <h1>StarWars Game</h1>
    <h4><center>May the Force Be With You</center></h4>
  </header>

  <!-- Game Container -->
  <section id="game-container">
    <!-- Counters Display -->
    <div id="ui-container">
      <h3>Flips: <span id="flip-count">0</span></h3>
      <h3>Matches: <span id="match-count">0</span></h3>
    </div>

    <!-- Card Container (cards will be added here by JavaScript) -->
    <div id="card-container"></div>
  </section>

  <!-- Reset Button -->
  <form id="resetCards">
    <center>
      <button type="submit" id="resetGame" class="btn btn-primary btn-md"
              onclick="window.location.reload()">
        Reset
      </button>
    </center>
  </form>

  <!-- Footer -->
  <footer><center>©YourName 2024</center></footer>

  <!-- JavaScript Libraries (order matters!) -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/js/bootstrap.bundle.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/underscore.js/1.4.1/underscore-min.js"></script>
  <script src="provided.js"></script>
  <script src="script.js"></script>
</body>
</html>
```

**Key Points:**
- The `#card-container` div starts empty; cards are added by JavaScript
- Bootstrap provides button styling
- Underscore.js is used for shuffling cards (must load before script.js)
- Google Fonts loads the retro "Press Start 2P" font

---

### Step 2: Build the Card Grid with CSS

Create `style.css` to style the game:

```css
/* CSS Variables for easy card size adjustments */
:root {
  --card-width: 125px;
  --card-height: 175px;
}

/* Body Background and Typography */
body {
  margin: 0;
  background: url("img/starwars.jpg");
  background-position: center;
  background-size: cover;
  color: #ffbd59;  /* Star Wars gold */
  font-family: "Press Start 2P", cursive;
  text-shadow: 3px 3px #2b9940;  /* Green shadow */
}

h1 {
  font-size: 60px;
  text-align: center;
}

/* Counter Display */
#ui-container {
  text-align: center;
}

#ui-container h3 {
  margin: 0;
  display: inline-block;
  font-size: 40px;
}

#ui-container h3:first-child {
  margin-right: 40px;
}

/* Card Grid Container */
#card-container {
  font-size: 0;  /* Removes spacing between inline-block elements */
  margin: 50px auto;
  width: calc((var(--card-width) + 24px) * 4);  /* 4 cards wide */
}

/* Reset Button Styling */
#resetCards {
  margin: 60px;
  text-align: center;
  border: 2px solid transparent;
}

/* Individual Card Container */
.card {
  display: inline-block;
  position: relative;
  margin: 10px;
  width: var(--card-width);
  height: var(--card-height);
  border: 2px solid transparent;
  overflow: hidden;
}

/* Card Face Styling (Front and Back) */
.card-down,
.card-up {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;  /* Hide when rotated away */
  -webkit-backface-visibility: hidden;
  border-radius: 5px;
  transition-duration: 0.3s;  /* Smooth flip animation */
}

/* Card Back (Default State) */
.card-down {
  background-image: url(img/backcardStarWars.png);
  background-position: center;
  background-size: cover;
}

/* Card Front (Flipped State) */
.card-up {
  background-position: center;
  background-size: cover;
  transform: rotateY(180deg);  /* Start rotated */
}

/* Flipped State Transforms */
.flipped .card-down {
  transform: rotateY(180deg);  /* Rotate back away */
}

.flipped .card-up {
  transform: rotateY(0deg);  /* Rotate front forward */
}

/* Image Classes for Each Character */
.image-1 .card-up {
  background-image: url(img/image-1.png), linear-gradient(#72dbf4, #72dbf4);
}

.image-2 .card-up {
  background-image: url(img/image-2.png), linear-gradient(#72dbf4, #72dbf4);
}

.image-3 .card-up {
  background-image: url(img/image-3.png), linear-gradient(#72dbf4, #72dbf4);
}

.image-4 .card-up {
  background-image: url(img/image-4.png), linear-gradient(#72dbf4, #72dbf4);
}

.image-5 .card-up {
  background-image: url(img/image-5.png), linear-gradient(#72dbf4, #72dbf4);
}

.image-6 .card-up {
  background-image: url(img/image-6.png), linear-gradient(#72dbf4, #72dbf4);
}

/* Glow Effect for Matched Cards */
@keyframes border-glow {
  from {
    border: 2px solid transparent;
    box-shadow: none;
  }
  80% {
    border-color: blue;
    box-shadow: 0 0 10px blue;
  }
  to {
    border: 2px solid transparent;
    box-shadow: none;
  }
}

.border-glow {
  animation: border-glow 1s;
}
```

**Key CSS Concepts:**
- **CSS Variables**: Make card dimensions easy to adjust
- **3D Transforms**: `rotateY()` creates the flip effect
- **backface-visibility**: Hides the opposite side when a card flips
- **Position Absolute**: Overlays card-up and card-down in the same space
- **Linear Gradient Fallback**: Provides background color if image fails to load

---

### Step 3: Write the JavaScript Game Logic

Create `script.js` with the following functions:

#### Function 1: Create a New Card Element

```javascript
function createNewCard() {
  // Create a div element for the card
  let cardElement = document.createElement("div");

  // Add the "card" class
  cardElement.classList.add("card");

  // Add the HTML structure for card faces
  cardElement.innerHTML = '<div class="card-down"></div><div class="card-up"></div>';

  // Return the card element
  return cardElement;
}
```

**What it does**: Creates a new card DOM element with the proper structure for flipping.

---

#### Function 2: Append a Card to the DOM

```javascript
function appendNewCard(parentElement) {
  // Create a new card
  let cardElement = createNewCard();

  // Append it to the parent element
  parentElement.appendChild(cardElement);

  // Return the card element
  return cardElement;
}
```

**What it does**: Adds a new card to the game board.

---

#### Function 3: Shuffle Card Images

```javascript
function shuffleCardImageClasses() {
  // Create array with two of each image class
  let cardClasses = [
    "image-1", "image-1",
    "image-2", "image-2",
    "image-3", "image-3",
    "image-4", "image-4",
    "image-5", "image-5",
    "image-6", "image-6"
  ];

  // Shuffle using underscore.js
  cardClasses = _.shuffle(cardClasses);

  // Return shuffled array
  return cardClasses;
}
```

**What it does**: Creates and randomizes the order of card images for each new game.

---

#### Function 4: Create All 12 Cards

```javascript
function createCards(parentElement, shuffledImageClasses) {
  // Array to hold card objects
  let cardHolders = [];

  // Loop 12 times to create all cards
  for (let i = 0; i < 12; i++) {
    // Create and append a new card
    let newCard = appendNewCard(parentElement);

    // Add the shuffled image class
    newCard.classList.add(shuffledImageClasses[i]);

    // Create a card object with metadata
    let cards = {
      index: i,
      element: newCard,
      imageClass: shuffledImageClasses[i]
    };

    // Add to array
    cardHolders.push(cards);
  }

  // Return array of card objects
  return cardHolders;
}
```

**What it does**: Generates all 12 cards with random images and returns data for tracking.

---

#### Function 5: Check If Two Cards Match

```javascript
function doCardsMatch(cardObject1, cardObject2) {
  // Compare the imageClass property of both cards
  if (cardObject1.imageClass === cardObject2.imageClass) {
    return true;
  } else {
    return false;
  }
}
```

**What it does**: Determines if two flipped cards show the same character.

---

#### Function 6: Update Counters

```javascript
// Global object to store counter values
let counters = {};

function incrementCounter(counterName, parentElement) {
  // Initialize counter if it doesn't exist
  if (counters[counterName] === undefined) {
    counters[counterName] = 0;
  }

  // Increment the counter
  counters[counterName]++;

  // Update the display
  parentElement.innerHTML = counters[counterName];
}
```

**What it does**: Increases flip or match counts and updates the UI.

---

#### Function 7: Handle Card Flipping Logic (Most Complex)

```javascript
// Variable to track the first card flipped
let lastCardFlipped = null;

function onCardFlipped(newlyFlippedCard) {
  // Increment flip counter
  incrementCounter("flips", document.getElementById("flip-count"));

  // If this is the first card, store it and wait for second card
  if (lastCardFlipped === null) {
    lastCardFlipped = newlyFlippedCard;
    return;
  }

  // Two cards are now flipped - check if they match
  if (doCardsMatch(lastCardFlipped, newlyFlippedCard) === false) {
    // Cards don't match - flip them back
    lastCardFlipped.element.classList.remove("flipped");
    newlyFlippedCard.element.classList.remove("flipped");
    lastCardFlipped = null;
    return;
  }

  // Cards match!
  incrementCounter("matches", document.getElementById("match-count"));

  // Add visual glow effect
  lastCardFlipped.element.classList.add("border-glow");
  newlyFlippedCard.element.classList.add("border-glow");

  // Play appropriate sound
  if (counters["matches"] === 6) {
    winAudio.play();  // All pairs found - player wins!
  } else {
    matchAudio.play();  // Match found, but game continues
  }

  // Reset for next pair
  lastCardFlipped = null;
}
```

**What it does**:
- Tracks which cards have been flipped
- Compares pairs and determines matches
- Updates UI and plays sounds
- Detects win condition

---

#### Game Initialization Code

```javascript
// Set up the game when page loads
let cardObjects = createCards(
  document.getElementById("card-container"),
  shuffleCardImageClasses()
);

// Make each card clickable
if (cardObjects != null) {
  for (let i = 0; i < cardObjects.length; i++) {
    flipCardWhenClicked(cardObjects[i]);
  }
}
```

**What it does**: Initializes the game by creating all cards and making them interactive.

---

### Step 4: Add the Provided Helper Functions

Create `provided.js` (this handles audio and click events):

```javascript
// Audio objects for sound effects
let clickAudio = new Audio('audio/click.wav');
let matchAudio = new Audio('audio/match.wav');
let winAudio = new Audio('audio/win.wav');

// Make cards clickable and handle flip animation
function flipCardWhenClicked(cardObject) {
  cardObject.element.onclick = function() {
    // Don't flip if already flipped
    if (cardObject.element.classList.contains("flipped")) {
      return;
    }

    // Play click sound
    clickAudio.play();

    // Add flipped class for CSS animation
    cardObject.element.classList.add("flipped");

    // Wait for flip animation, then run game logic
    setTimeout(function() {
      onCardFlipped(cardObject);
    }, 500);
  };
}
```

---

### Step 5: Gather Star Wars Assets

**Image Requirements:**
- `starwars.jpg` - Space/galaxy background (large, ~1920x1080)
- `backcardStarWars.png` - Star Wars logo for card backs
- `image-1.png` through `image-6.png` - Six different Star Wars characters

**Audio Requirements:**
- `click.wav` - Short click/beep sound
- `match.wav` - Success sound (1-2 seconds)
- `win.wav` - Victory fanfare (3-5 seconds)

**Where to find assets:**
- Create your own or use royalty-free Star Wars fan art
- Search for "Star Wars icons PNG" or "Star Wars characters transparent"
- Use free sound effect libraries (freesound.org, zapsplat.com)
- Ensure all assets respect copyright/fair use

---

## Game Logic Explained

### How Cards Are Randomized

1. **shuffleCardImageClasses()** creates an array: `["image-1", "image-1", "image-2", "image-2", ...]`
2. **_.shuffle()** (from underscore.js) randomly reorders the array
3. **createCards()** assigns these shuffled classes to cards in order
4. Result: Each game has cards in different random positions

**Example shuffle:**
```
Before: [1, 1, 2, 2, 3, 3, 4, 4, 5, 5, 6, 6]
After:  [3, 5, 1, 2, 6, 1, 4, 3, 2, 5, 4, 6]
```

---

### How Matched Pairs Are Detected

1. Player clicks first card
   - `onCardFlipped()` is called
   - Card is stored in `lastCardFlipped`
   - Function exits

2. Player clicks second card
   - `onCardFlipped()` is called again
   - Now `lastCardFlipped` is NOT null
   - `doCardsMatch()` compares `imageClass` properties

3. **If match**:
   - `"image-3" === "image-3"` → returns `true`
   - Cards stay flipped
   - Match counter increases
   - Glow animation plays

4. **If no match**:
   - `"image-3" === "image-5"` → returns `false`
   - "flipped" class is removed from both cards
   - Cards flip back face-down

---

### What Happens When Cards Don't Match

```javascript
if (doCardsMatch(lastCardFlipped, newlyFlippedCard) === false) {
  // Remove the "flipped" class
  lastCardFlipped.element.classList.remove("flipped");
  newlyFlippedCard.element.classList.remove("flipped");

  // Reset tracker
  lastCardFlipped = null;

  // Exit function
  return;
}
```

**Visual Effect:**
- CSS detects class removal
- `transition-duration: 0.3s` makes cards smoothly flip back
- Cards return to showing the Star Wars logo back

**Technical Note:** The flip happens instantly in JavaScript, but CSS animations make it smooth visually.

---

### How the Win Condition Works

```javascript
if (counters["matches"] === 6) {
  winAudio.play();  // Victory!
} else {
  matchAudio.play();  // Keep playing
}
```

**Logic:**
- There are 12 cards total = 6 pairs
- Each successful match increments `counters["matches"]`
- When `counters["matches"]` reaches 6, all pairs are found
- Win audio plays instead of match audio
- Game is complete!

**Current Limitation:** The game doesn't prevent further clicks after winning. See Enhancement Ideas for how to improve this.

---

## Testing

### How to Open and Test the Game

1. **Open in Browser**
   - Navigate to your project folder
   - Double-click `index.html`
   - OR right-click → "Open with" → Choose your browser
   - OR use a local server (recommended):
     ```bash
     # Python 3
     python -m http.server 8000

     # Node.js
     npx http-server
     ```
   - Navigate to `http://localhost:8000`

2. **First Load Checks**
   - ✓ Background image appears
   - ✓ Header says "StarWars Game" with subtitle
   - ✓ 12 cards appear in a 4x3 grid
   - ✓ All cards show the Star Wars logo back
   - ✓ Counters show "Flips: 0" and "Matches: 0"
   - ✓ Reset button is visible

---

### Common Bugs to Check For

#### Cards Not Flipping
**Symptoms:** Clicking cards does nothing

**Possible Causes:**
- JavaScript files not loading (check browser console - F12)
- `flipCardWhenClicked()` not called
- Click event listener not attached
- CSS transition not defined

**Debug:**
```javascript
// Add to onCardFlipped() to test
console.log("Card flipped:", newlyFlippedCard);
```

---

#### Duplicate Cards or Wrong Images
**Symptoms:** More than two cards have the same image, or images don't match

**Possible Causes:**
- Array in `shuffleCardImageClasses()` has typos
- Wrong class names (e.g., "img-1" instead of "image-1")
- CSS image classes don't match JavaScript strings

**Debug:**
```javascript
// Add to createCards() loop
console.log("Card", i, "class:", shuffledImageClasses[i]);
```

---

#### Broken Images
**Symptoms:** Cards show blank or broken image icon

**Possible Causes:**
- Image files not in `img/` folder
- Incorrect file paths in CSS
- File names don't match CSS references
- Image files corrupted

**Fix:**
- Check file paths: `url(img/image-1.png)` not `url(images/image-1.png)`
- Ensure case-sensitive names match: `starwars.jpg` not `StarWars.jpg`
- Verify images open independently

---

#### Reset Button Not Working
**Symptoms:** Clicking Reset does nothing

**Possible Causes:**
- `onclick="window.location.reload()"` missing
- Form submission prevented by JavaScript

**Quick Fix:**
```html
<button onclick="window.location.reload(); return false;">Reset</button>
```

---

#### Cards Flip Back Immediately
**Symptoms:** Cards flip but instantly return to face-down

**Possible Causes:**
- `lastCardFlipped` not being set correctly
- `return` statement missing after first card flip
- Logic error in `onCardFlipped()`

**Debug:**
```javascript
function onCardFlipped(newlyFlippedCard) {
  console.log("lastCardFlipped:", lastCardFlipped);
  console.log("newlyFlippedCard:", newlyFlippedCard);
  // ... rest of function
}
```

---

#### Match Counter Not Incrementing
**Symptoms:** Cards match but counter stays at 0

**Possible Causes:**
- `doCardsMatch()` always returns false
- `incrementCounter()` not called
- Wrong element ID passed to `incrementCounter()`

**Fix:**
```javascript
// Verify element exists
console.log(document.getElementById("match-count"));  // Should not be null
```

---

#### Sound Not Playing
**Symptoms:** No audio when clicking/matching cards

**Possible Causes:**
- Audio files not in `audio/` folder
- File paths incorrect in `provided.js`
- Browser autoplay policy (requires user interaction)
- Audio files corrupted

**Debug:**
```javascript
// Test audio manually in console
clickAudio.play();
```

---

#### Win Condition Not Triggering
**Symptoms:** After 6 matches, match sound plays instead of win sound

**Possible Causes:**
- Comparison uses `==` instead of `===`
- Counter increments after sound check
- Counter initialized at 1 instead of 0

**Fix:**
```javascript
// Add debug statement
console.log("Matches:", counters["matches"]);
if (counters["matches"] === 6) {
  console.log("WINNER!");
  winAudio.play();
}
```

---

### Browser Console Debugging

**Open Developer Tools:**
- Chrome/Edge: F12 or Ctrl+Shift+I (Cmd+Option+I on Mac)
- Firefox: F12 or Ctrl+Shift+I (Cmd+Option+I on Mac)
- Safari: Cmd+Option+I (enable Developer menu first)

**Useful Console Commands:**
```javascript
// Check if functions exist
typeof createNewCard  // Should be "function"

// Test individual functions
createNewCard()  // Should return a card element

// Inspect card objects
console.log(cardObjects);

// Check counters
console.log(counters);

// Check last flipped card
console.log(lastCardFlipped);
```

---

## Enhancement Ideas

### 1. Add a Timer

**Difficulty:** Easy

Track how long it takes to complete the game:

```javascript
// At the top of script.js
let startTime = Date.now();
let timerInterval = null;

// In HTML, add:
// <h3>Time: <span id="timer">0</span>s</h3>

// Start timer on first flip
function onCardFlipped(newlyFlippedCard) {
  if (counters["flips"] === undefined && timerInterval === null) {
    timerInterval = setInterval(() => {
      let elapsed = Math.floor((Date.now() - startTime) / 1000);
      document.getElementById("timer").innerHTML = elapsed;
    }, 1000);
  }
  // ... rest of function
}

// Stop timer on win
if (counters["matches"] === 6) {
  clearInterval(timerInterval);
  winAudio.play();
}
```

---

### 2. Add Move Counting (vs. Flip Counting)

**Difficulty:** Easy

Track pairs of flips instead of individual flips:

```javascript
function onCardFlipped(newlyFlippedCard) {
  // Only increment when second card is flipped
  if (lastCardFlipped !== null) {
    incrementCounter("moves", document.getElementById("move-count"));
  }
  // ... rest of function
}
```

Update HTML:
```html
<h3>Moves: <span id="move-count">0</span></h3>
```

---

### 3. Add Sound Effect Controls

**Difficulty:** Easy to Medium

Add mute button:

```html
<button id="mute-button" onclick="toggleMute()">🔊 Sound On</button>
```

```javascript
let soundEnabled = true;

function toggleMute() {
  soundEnabled = !soundEnabled;
  document.getElementById("mute-button").innerHTML =
    soundEnabled ? "🔊 Sound On" : "🔇 Sound Off";
}

// Modify sound playing
function playSound(audio) {
  if (soundEnabled) {
    audio.play();
  }
}

// Use throughout code
playSound(clickAudio);
playSound(matchAudio);
```

---

### 4. Add Difficulty Levels

**Difficulty:** Medium

Add easy (8 cards), medium (12 cards), hard (16 cards):

```javascript
let difficulty = "medium";  // "easy", "medium", "hard"

function shuffleCardImageClasses() {
  let pairs;
  if (difficulty === "easy") {
    pairs = ["image-1", "image-1", "image-2", "image-2",
             "image-3", "image-3", "image-4", "image-4"];
  } else if (difficulty === "hard") {
    pairs = ["image-1", "image-1", "image-2", "image-2",
             "image-3", "image-3", "image-4", "image-4",
             "image-5", "image-5", "image-6", "image-6",
             "image-7", "image-7", "image-8", "image-8"];
  } else {
    // Medium (default)
    pairs = ["image-1", "image-1", /* ... */ "image-6", "image-6"];
  }
  return _.shuffle(pairs);
}

// Adjust grid width in CSS based on difficulty
```

---

### 5. Add Card Flip Animation Improvements

**Difficulty:** Medium

Make cards flip on the Y-axis with 3D perspective:

```css
.card {
  perspective: 1000px;  /* Add 3D depth */
}

.card-down,
.card-up {
  transition: transform 0.6s cubic-bezier(0.4, 0.0, 0.2, 1);
}

/* Add bounce effect */
.flipped .card-up {
  animation: flipBounce 0.6s;
}

@keyframes flipBounce {
  0% { transform: rotateY(180deg); }
  50% { transform: rotateY(170deg); }
  100% { transform: rotateY(0deg); }
}
```

---

### 6. Improve Mobile Responsiveness

**Difficulty:** Medium

Make cards resize for smaller screens:

```css
/* Mobile devices */
@media (max-width: 768px) {
  :root {
    --card-width: 80px;
    --card-height: 112px;
  }

  h1 {
    font-size: 30px;
  }

  #ui-container h3 {
    font-size: 20px;
  }

  #card-container {
    width: calc((var(--card-width) + 16px) * 3);  /* 3 cards wide */
  }
}

/* Very small devices */
@media (max-width: 480px) {
  :root {
    --card-width: 60px;
    --card-height: 84px;
  }

  #card-container {
    width: calc((var(--card-width) + 12px) * 3);
  }
}
```

---

### 7. Add Accessibility Features

**Difficulty:** Medium

Make the game keyboard-navigable:

```javascript
// Add keyboard support
function makeCardKeyboardAccessible(cardObject, index) {
  cardObject.element.setAttribute("tabindex", "0");
  cardObject.element.setAttribute("role", "button");
  cardObject.element.setAttribute("aria-label", `Card ${index + 1}`);

  cardObject.element.addEventListener("keypress", function(e) {
    if (e.key === "Enter" || e.key === " ") {
      e.preventDefault();
      cardObject.element.click();
    }
  });
}

// Call in initialization
for (let i = 0; i < cardObjects.length; i++) {
  flipCardWhenClicked(cardObjects[i]);
  makeCardKeyboardAccessible(cardObjects[i], i);
}
```

Add ARIA announcements:

```javascript
function announceToScreenReader(message) {
  let announcement = document.getElementById("aria-announcements");
  if (!announcement) {
    announcement = document.createElement("div");
    announcement.id = "aria-announcements";
    announcement.setAttribute("aria-live", "polite");
    announcement.style.position = "absolute";
    announcement.style.left = "-10000px";
    document.body.appendChild(announcement);
  }
  announcement.textContent = message;
}

// Use in game:
announceToScreenReader(`Match found! ${counters["matches"]} of 6 pairs matched.`);
announceToScreenReader("You won! All pairs matched!");
```

---

### 8. Add Particle Effects on Match

**Difficulty:** Hard

Create confetti when cards match:

```javascript
function createConfetti(element) {
  for (let i = 0; i < 20; i++) {
    let particle = document.createElement("div");
    particle.className = "confetti-particle";
    particle.style.left = Math.random() * 100 + "%";
    particle.style.animationDelay = Math.random() * 0.5 + "s";
    element.appendChild(particle);

    setTimeout(() => particle.remove(), 1000);
  }
}

// Call when match found
lastCardFlipped.element.classList.add("border-glow");
newlyFlippedCard.element.classList.add("border-glow");
createConfetti(lastCardFlipped.element);
createConfetti(newlyFlippedCard.element);
```

CSS:
```css
.confetti-particle {
  position: absolute;
  width: 10px;
  height: 10px;
  background: gold;
  animation: confettiFall 1s ease-out forwards;
}

@keyframes confettiFall {
  to {
    transform: translateY(200px) rotate(360deg);
    opacity: 0;
  }
}
```

---

### 9. Add High Score Tracking

**Difficulty:** Medium

Use localStorage to save best times:

```javascript
function saveHighScore() {
  let score = {
    flips: counters["flips"],
    time: Math.floor((Date.now() - startTime) / 1000)
  };

  let highScore = localStorage.getItem("matchGameHighScore");
  if (!highScore || score.flips < JSON.parse(highScore).flips) {
    localStorage.setItem("matchGameHighScore", JSON.stringify(score));
    alert(`New high score! ${score.flips} flips in ${score.time} seconds!`);
  }
}

// Call on win
if (counters["matches"] === 6) {
  saveHighScore();
  winAudio.play();
}

// Display on page load
window.onload = function() {
  let highScore = localStorage.getItem("matchGameHighScore");
  if (highScore) {
    let score = JSON.parse(highScore);
    document.getElementById("high-score").innerHTML =
      `Best: ${score.flips} flips in ${score.time}s`;
  }
};
```

---

### 10. Add Card Flip Delay (Prevent Quick Flips)

**Difficulty:** Easy

Prevent clicking while cards are flipping:

```javascript
let isFlipping = false;

function flipCardWhenClicked(cardObject) {
  cardObject.element.onclick = function() {
    if (cardObject.element.classList.contains("flipped") || isFlipping) {
      return;  // Prevent clicks while animating
    }

    isFlipping = true;
    clickAudio.play();
    cardObject.element.classList.add("flipped");

    setTimeout(function() {
      onCardFlipped(cardObject);
      isFlipping = false;  // Allow clicks again
    }, 500);
  };
}
```

---

## Congratulations!

You've now learned how to build a complete Star Wars Matching Game using HTML5, CSS, and JavaScript! This project demonstrates:

- DOM manipulation
- Event handling
- CSS animations
- Game state management
- Audio integration
- Array manipulation
- Conditional logic

**Next Steps:**
1. Customize the theme (change to Marvel, Pokemon, etc.)
2. Implement your favorite enhancements
3. Share your game with friends
4. Add it to your portfolio!

**May the Force Be With You!** 🌟
