# 💬 Gemini Chatbot

A minimalist and interactive web-based chatbot built with **HTML, CSS, and vanilla JavaScript**, leveraging the **Google Gemini API** for generating conversational responses. This chatbot features a clean, responsive interface, dark/light theme toggling, chat history, and the ability to handle file and image uploads.

## ✨ Features

* **Generative AI Core:** Powered by the **Gemini 2.5 Flash** model via the Google Generative Language API.
* **Multimodal Input:** Supports sending text prompts along with **attached files** (including images, which are handled as Base64 encoded strings) for contextual queries.
* **Conversational Memory:** Maintains context using the `chatHistory` array for fluid, ongoing conversations.
* **Theming:** Persistent **Dark/Light Mode** toggling using Local Storage.
* **User Experience:** Includes a realistic **typing effect** and a loading avatar animation for better feedback.
* **Control Panel:** Buttons to **stop** an active response generation and **clear** the entire chat history.
* **Responsive Design:** Optimized for seamless use on desktop and mobile devices.

---

## 🛠️ Setup and Installation

Follow these steps to get your local copy up and running.

### 1. Prerequisites

You'll need a modern web browser to run the application and a **Gemini API Key**.

1.  Go to the **Google AI Studio** and generate your **Gemini API Key**.
2.  Your key should be a string starting with `AIzaSy...`.

### 2. Configure the API Key

1.  **Clone or Download** the project files (`index.html`, `style.css`, `script.js`).
2.  Open the **`script.js`** file.
3.  Locate the following line near the top:

    ```javascript
    const API_KEY=""; //add your API key here
    ```

4.  **Replace the empty string** with your actual Gemini API key:

    ```javascript
    const API_KEY="YOUR_GEMINI_API_KEY_HERE"; // e.g., "AIzaSy..."
    ```

### 3. Run the Chatbot

Since this is a client-side application (HTML, CSS, JS), you can run it by simply opening the HTML file.

* **Easiest Method:** Double-click the **`index.html`** file. It will open in your default web browser and is ready to use.
* **Recommended Method (Using a Local Server):** For some browser features (especially with file handling), it's best to run from a local server. If you use VS Code, the **Live Server** extension is perfect. Otherwise, you can use `http-server`:

    ```bash
    # Install http-server globally
    npm install -g http-server

    # Navigate to your project directory and run the server
    http-server .
    ```
    Open the local address displayed in your terminal (e.g., `http://127.0.0.1:8080`).

---

## 📂 Project Structure

| File | Role | Description |
| :--- | :--- | :--- |
| `index.html` | **HTML** | The core structure, including the chat interface, prompt input, theme/delete buttons, and suggestions. |
| `style.css` | **CSS** | Handles all visual styling, theming, media queries for responsiveness, and the keyframe animations. |
| `script.js` | **JavaScript** | The application logic: API connection, handling form submissions, file reading, managing `chatHistory`, and controlling the UI (scrolling, typing effect). |
| `gemini-chatbot-logo.svg` | **Asset** | The avatar icon used for the chatbot's responses. |

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1.  Fork the Project.
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the Branch (`git push origin feature/AmazingFeature`).
5.  Open a Pull Request.

---

## 📜 License

Distributed under the **MIT License**. See `LICENSE` for more information (you may need to create this file, but including the section is standard).

---

## 🙏 Acknowledgements

* **Google Gemini API** for the generative AI backbone.
* **Material Symbols** for the clean and functional icons.

---