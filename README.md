# Simple Chatbot 💬

A simple and interactive chatbot web application built using **HTML, CSS, and JavaScript**. The chatbot provides predefined responses based on the user's input and demonstrates basic web development concepts such as DOM manipulation, event handling, and conditional logic.

## 📌 Project Overview

This project is a lightweight chatbot that allows users to type messages and receive automated responses.

The chatbot interface contains:

* A chat display area
* A text input field
* A **Send** button
* User and bot message bubbles
* Automatic scrolling to the latest message

The initial chatbot message is:

> Hello! I'm your chatbot. Ask me anything 😊

The project is implemented entirely on the client side without a backend or external API.

## 🛠️ Technologies Used

* **HTML5** – Creates the structure of the chatbot.
* **CSS3** – Provides styling and layout for the chatbot interface.
* **JavaScript** – Handles user input, message display, and chatbot responses.

## ✨ Features

* Simple and clean chatbot interface
* User-friendly chat bubbles
* User messages appear on the right side
* Bot messages appear on the left side
* Empty messages are ignored
* Automatic chatbot response after a short delay
* Chat automatically scrolls to the latest message
* Responsive viewport configuration

## 🤖 Chatbot Responses

The chatbot currently recognizes some basic inputs:

| User Input     | Chatbot Response                                             |
| -------------- | ------------------------------------------------------------ |
| `hello` / `hi` | Hi there! How can I help you?                                |
| `your name`    | I'm a simple chatbot created with HTML, CSS, and JavaScript! |
| `how are you`  | I'm doing great! Thanks for asking.                          |
| `bye`          | Goodbye! Have a nice day! 👋                                 |
| Other messages | I'm not sure how to respond to that.                         |

These responses are implemented using JavaScript conditional statements and string matching.

## 📂 Project Structure

```text
Simple-Chatbot/
│
├── chatbot project.html
└── README.md
```

The current project is contained in a single HTML file, including the HTML structure, CSS styling, and JavaScript functionality.

## 🚀 How to Run

### Step 1: Download or clone the project

Place the HTML file in a folder on your computer.

### Step 2: Open the HTML file

Double-click:

```text
chatbot project.html
```

Alternatively, right-click the file and open it using a web browser such as Chrome, Edge, or Firefox.

### Step 3: Start chatting

Type a message into the input box and click **Send**.

The JavaScript `sendMessage()` function processes the input and generates the appropriate chatbot response.

## ⚙️ How It Works

The chatbot works through three main JavaScript functions.

### 1. `sendMessage()`

This function:

1. Gets the user's input.
2. Removes unnecessary spaces.
3. Checks whether the message is empty.
4. Displays the user's message.
5. Clears the input field.
6. Generates a chatbot response after a short delay.

### 2. `addMessage()`

This function creates a new message element and adds it to the chat box. It also automatically scrolls the chat area to the newest message.

### 3. `getBotResponse()`

This function converts the user's input to lowercase and checks for specific keywords such as `hello`, `hi`, `your name`, `how are you`, and `bye`. It then returns the corresponding predefined response.

## 🎨 User Interface

The chatbot uses:

* A centered chat container
* White background
* Rounded corners
* Shadow effect
* Separate styling for user and bot messages
* Blue Send button
* Scrollable chat area

The chat container is approximately **350px wide**, while the chat box has a height of **400px**.

## 🔮 Future Improvements

The chatbot can be enhanced by adding:

* 🤖 AI-powered responses
* 🧠 Natural Language Processing (NLP)
* 🔌 Backend integration
* 🌐 API integration
* 💾 Chat history storage
* 🎤 Voice input
* 🔊 Text-to-speech responses
* 🌙 Dark mode
* 📱 Improved mobile responsiveness
* 👤 User authentication
* ☁️ Database integration

## 🎯 Learning Outcomes

This project helps demonstrate:

* HTML page structure
* CSS styling
* JavaScript functions
* DOM manipulation
* Event handling
* Conditional statements
* String processing
* Dynamic element creation
* Basic chatbot logic

## 📄 License

This project is created for **educational and learning purposes**. You are free to modify and extend the project for your own learning and development.

