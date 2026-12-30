# Simple Calculator (Streamlit)

Repository: `Command-Line-Calculator`

A simple, interactive web-based calculator developed using **Python and Streamlit**. Despite the repository name, the current application is a browser-based Streamlit app, not a terminal-only command-line program. The application allows users to perform basic arithmetic operations through an easy-to-use interface.

## 🚀 Features

- **Addition:** Calculate the sum of two numbers.
- **Subtraction:** Subtract the second number from the first; negative results are preserved.
- **Multiplication:** Multiply two numbers.
- **Division:** Divide two numbers with zero-division error handling.
- **Interactive Interface:** Select operations and enter numbers using Streamlit widgets.
- **Input Handling:** Accepts integer and decimal values.
- **Error Handling:** Displays an error message when attempting to divide by zero.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | Interactive web application interface |

## 📂 Project Structure

```text
Command-Line-Calculator/
│
├── app.py              # Main calculator application
├── requirements.txt    # Project dependencies
└── README.md           # Project documentation
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/anikettiwari670-alt/Command-Line-Calculator.git
```

### 2. Navigate to the project directory

```bash
cd Command-Line-Calculator
```

### 3. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
streamlit run app.py
```

The calculator will open in your default web browser.

## 🧮 Supported Operations

| Operation | Description | Example |
|---|---|---|
| Addition | Adds two numbers | 10 + 5 = 15 |
| Subtraction | Calculates the positive difference | 10 - 5 = 5 |
| Multiplication | Multiplies two numbers | 10 × 5 = 50 |
| Division | Divides the first number by the second | 10 ÷ 5 = 2 |

## 👨‍💻 Author

**Aniket Tiwari**

GitHub: [@anikettiwari670-alt](https://github.com/anikettiwari670-alt)

---

*An interactive Python calculator demonstrating basic arithmetic operations and Streamlit application development.*
