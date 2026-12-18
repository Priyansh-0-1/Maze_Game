# Maze Game

A maze game drawn on an HTML canvas. Pick a difficulty, press **Start**, and use the arrow keys to move the key through the randomly generated maze to the house. Reaching the end shows a congratulations message with your move count.

**Live demo:** https://maze-0-1.netlify.app/

## Features

- Four difficulty levels — Easy, Medium, Hard and Extreme — which change the maze size
- A newly generated maze every game
- Move counter and a victory message when you finish
- Keyboard controls, with touch-swipe support via the jQuery TouchSwipe plugin

## How to play

1. Choose a difficulty from the dropdown.
2. Press **Start**.
3. Use the **arrow keys** to move the key to the house.

## Built with

- HTML canvas
- CSS
- JavaScript with jQuery and jQuery TouchSwipe (loaded from CDNs, so an internet connection is needed)

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Difficulty menu, canvas, instructions and victory message. |
| `style.css` | Page and maze styling. |
| `script.js` | Maze generation, drawing, player movement and win detection. |
| `home.png`, `key.png` | The house and key sprites. |

## Run it

Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server
```

Then visit `http://localhost:8000`.

## Author

Priyansh Liya — [Priyansh-0-1](https://github.com/Priyansh-0-1)
