# 🎮 Game Glitch Investigator: The Impossible Guesser

## 🚨 The Situation

You asked an AI to build a simple "Number Guessing Game" using Streamlit.
It wrote the code, ran away, and now the game is unplayable. 

- You can't win.
- The hints lie to you.
- The secret number seems to have commitment issues.

## 🛠️ Setup

1. Install dependencies: `pip install -r requirements.txt`
2. Run the broken app: `python -m streamlit run app.py`

## 🕵️‍♂️ Your Mission

1. **Play the game.** Open the "Developer Debug Info" tab in the app to see the secret number. Try to win.
2. **Find the State Bug.** Why does the secret number change every time you click "Submit"? Ask ChatGPT: *"How do I keep a variable from resetting in Streamlit when I click a button?"*
3. **Fix the Logic.** The hints ("Higher/Lower") are wrong. Fix them.
4. **Refactor & Test.** - Move the logic into `logic_utils.py`.
   - Run `pytest` in your terminal.
   - Keep fixing until all tests pass!

## 📝 Document Your Experience

- [ ] Describe the game's purpose. 
   The games purpose is to entertain users with a number guessing checker with a limit to 7 tries. With this, when the user guesses correctly, a score is given based on the amount of tries. 
- [ ] Detail which bugs you found.
   Some of the bugs I found were due to the variables not being reset after each round, and some of the if/else statements contradicted each other thus producing confusing hints. 
- [ ] Explain what fixes you applied.
   Some fo the fixes I applied were correcting if/else statements, resetting variables, and rewording some of the number statements to produce a more logical response. 

## 📸 Demo Walkthrough

Describe your fixed game in numbered steps so a reader can follow along without watching a video:

1. I fixed the function which kept producing hints to go higher, even when the number 100 was typed in. The mathematical statement was set up incorrectly. 
2. I fixed the "new game"reset issue- I identified that when the "new game" button was clicked. I added a resetGame() function that make the statement true thus reintializing all game state variables. 
3. I fixed the game over condition because the game was incorrectly ending the round when attempts reached 0, but it wasn't checking if attempts were actually used. I added a conditional check: if attemptsRemaining > 0, the player should still be allowed to guess.
4. I fixed the "new Attempt" button as it was not connected to the reset function.
5. I fixed the score to yield positive values instead of negative proportion (e.g. -15 as the final score).


**Screenshot** *(optional)*: <!-- Insert a screenshot of your fixed, winning game here -->

## 🧪 Test Results

```
# Paste your pytest output here, e.g.:
# pytest tests/
# ========================= X passed in 0.XXs =========================


## 🚀 Stretch Features

- [ ] [If you choose to complete Challenge 4, describe the Enhanced UI changes here — a screenshot is optional]
