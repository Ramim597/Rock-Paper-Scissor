🎮 Rock–Paper–Scissors Game

A simple and beginner-friendly Rock–Paper–Scissors game built using HTML and JavaScript.
The user selects Rock, Paper, or Scissors and the computer randomly picks a move.
The result is shown using an alert message.

---

🔥 Features

✔️ Pure HTML + JavaScript
✔️ Random computer move using `Math.random()`
✔️ Easy and clean game logic
✔️ Beginner-friendly project
✔️ Works on both mobile and desktop

---

🧠 How It Works

The game uses:

1. Random number (0 to 1)

```js
const randomNumber = Math.random();
```
2. Computer picks a move

```js
if (randomNumber < 1/3) computerMove = "Rock";
else if (randomNumber < 2/3) computerMove = "Paper";
else computerMove = "Scissors";
```

3. Compare result and show final message

```js
alert(`You picked Rock. Computer picked ${computerMove}. ${result}`);
```

---

🚀 Future Improvements (optional)

You can add:

* 🎨 Better UI with CSS
* 🏆 Scoreboard
* 🔄 Play Again button
* 📱 Responsive design
* 🌐 Host using GitHub Pages

---

 📂 Project Structure

index.html
README.md

📸 Demo

(You can add a screenshot later if you want.)

📜 License

This project is free to use. Feel free to modify and improve it!

Just tell me!
