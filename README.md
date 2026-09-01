# 🔢 Guess the Number — Game

## About This Project

This game was built entirely using a **single prompt to Claude (Anthropic's AI model)** — the game logic, UI, and styling were all generated as one self-contained HTML file, with no manual coding required. It's a small demonstration of rapid prototyping with AI-assisted / prompt-based development.

---

A simple browser-based number-guessing game built entirely with an HTML file. No installation, no server, no dependencies — just download the index.html file and open it browser and play.

## How to Run

1. Locate the `.html` file for the game.
2. Double-click it (or right-click → **Open with** → your browser).
3. It opens directly in your browser — that's it, you're ready to play!

## Goal

The app is thinking of a secret **4-digit number**. Your job is to guess it correctly within **4 attempts**, using the clues given after each guess.

## How to Play

1. Type any 4-digit number (e.g. `1234`) into the input box.
2. Submit your guess.
3. The app responds with **4 symbols** — one for each digit you entered, in the same order/position.

## Reading the Clues

For each digit you typed, the app shows one of these symbols:

| Symbol | Meaning |
|--------|---------|
| `*` | This digit is correct **and** in the correct position |
| `+` | This digit exists in the secret number, but in a **different** position |
| `-` | This digit does **not** exist anywhere in the secret number |

### Example

You guess: **1234**
App returns: **- + * -**

This means:
- **1** → not present anywhere in the secret number
- **2** → present, but not in position 2
- **3** → correct digit, correct position (position 3)
- **4** → not present anywhere in the secret number

## Strategy Tips

- Use your first guess to test a spread of different digits and learn as much as possible.
- Keep track of which digits are ruled out (`-`) so you don't waste future guesses on them.
- Use `+` clues to try that digit in a new position next time.
- Lock in digits marked `*` — keep them in the same spot for future guesses.
- You have only **4 attempts total**, so use each guess to narrow things down as efficiently as possible.

## Winning

If all 4 symbols come back as `*`, congratulations — you've cracked the number! 🎉
<img width="788" height="723" alt="image" src="https://github.com/user-attachments/assets/239d4200-ecfd-4ae6-9775-02a439059588" />

## License

Free to use, just drop a note to me kaasiein@yahoo.co.in

If you use all 4 attempts without guessing correctly, the app will reveal the secret number.


*Built with the help of Claude.*
