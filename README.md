# Multilingual Handwriting AI

## About the Project

This is a simple web application that turns handwriting into digital text. You can draw words on the screen using a mouse, stylus, or finger, and it suggests matching text in real time.

It supports over 70 languages, including Hindi, Bengali, Marathi, Tamil, Telugu, English, and many other global languages. The whole app runs inside a single HTML file without any backend server or build tools.

## Features

- **Handwriting Canvas:** Draw characters or words smoothly with a mouse or touch screen.
- **Multilingual Support:** Choose from 70+ Indian and international languages using a searchable dropdown.
- **Top 3 Suggestions:** Shows up to three word suggestions for what you wrote. Click any suggestion to add it to your text.
- **Paragraph and Split Modes:** View your recognized text as a normal paragraph or switch to Split mode to copy or delete individual words.
- **Copy and Clear Tools:** Copy all recognized text in one click, clear the text box, or clear the drawing canvas anytime.
- **Responsive Layout:** Works on both desktop screens and mobile devices.

## Technologies Used

- **HTML5** (including the Canvas API for drawing)
- **CSS3** (responsive layout and styling)
- **JavaScript** (stroke tracking, UI updates, and network requests)
- **Google Fonts & Material Symbols** (typography and icons)
- **Google Input Tools Handwriting Service** (for text recognition)

## How It Works

1. **Capturing Handwriting:** When you draw on the canvas, JavaScript records the `x` and `y` coordinates along with the time for each stroke.
2. **Sending Data to Google:** As soon as you finish a stroke, the app sends the recorded stroke data and the selected language code in a POST request to Google's Input Tools endpoint (`inputtools.google.com`).
3. **Displaying Recognized Text:** The service returns a JSON response with up to three word predictions. These predictions appear in the suggestion cards. Clicking a card adds that word to the result area and clears the canvas for the next word.

## How to Run Locally

You do not need Node.js, Python, or any extra setup to run this project.

1. Clone the repository:
   ```bash
   git clone https://github.com/Arpit-codex/Text-Recognition.git
   ```
2. Open the project folder (`Multilingual-Handwriting-AI` or `Text-Recognition`).
3. Open `index.html` in any modern web browser.

> **Note:** An active internet connection is required for handwriting recognition to work, because the app sends stroke data to Google's servers.

## Project Structure

```text
.
├── index.html        # Complete application (HTML, CSS, and JavaScript)
├── README.md         # Project documentation
├── LICENSE           # MIT License
└── screenshot.png    # App preview image
```

## Important Notes

- This project uses Google Input Tools' public, undocumented handwriting recognition endpoint. It is **not** an officially supported Google Cloud API.
- Because it relies on an external service, the app does not work offline for recognition.
- Avoid writing sensitive or private information on the canvas, as stroke data is sent to Google's servers for processing.
- This project is meant for learning and personal use.
