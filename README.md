# 💻 Prompt-Based Coding Assistant

An AI-powered coding assistant built using **Google Gemini** that helps developers generate Python code, debug errors, optimize existing programs, and understand code logic through step-by-step explanations.

---

## 📖 Project Overview

Writing code is only one part of software development. Developers also spend a significant amount of time debugging, optimizing, and understanding existing code.

This project combines these common developer tasks into a single AI-powered application using Google's Gemini model.

Whether you're a beginner learning Python or an experienced developer looking for quick assistance, this tool provides an interactive coding companion through a simple Gradio interface.

---

## 🚀 Features

- 🚀 Generate Python code from natural language prompts
- 🐞 Detect and fix errors in existing code
- ⚡ Optimize code for readability and efficiency
- 📖 Explain Python code step-by-step
- 🖥 Interactive Gradio interface
- 🤖 Powered by Google Gemini

---

## 🛠 Tech Stack

- Python
- Google Gemini API (Gemini 2.5 Flash)
- Google Gen AI SDK
- Gradio
- Google Colab
- Prompt Engineering

---

## 📂 Workflow

```text
User Input
     │
     ▼
Google Gemini
     │
     ▼
───────────────────────────────
Generate Code
Debug Code
Optimize Code
Explain Code
───────────────────────────────
```

---

## 📊 Example Use Cases

### Generate Code

Input

```
Create a Python program to check whether a number is prime.
```

Output

- Clean Python code
- Comments
- Best practices

---

### Debug Code

Input

```python
for i in range(5)
    print(i)
```

Output

- Detect missing colon
- Corrected code
- Explanation of the error

---

### Optimize Code

Input

```python
numbers=[]

for i in range(100):
    if i%2==0:
        numbers.append(i)
```

Output

```python
numbers = [i for i in range(100) if i % 2 == 0]
```

with an explanation of why the optimized version is cleaner.

---

### Explain Code

Paste any Python program to receive a beginner-friendly explanation, including code logic and important concepts.

---

## 📁 Project Structure

```
Prompt-Based-Coding-Assistant/
│
├── Prompt_Based_Coding_Assistant.ipynb
├── README.md
├── requirements.txt
│
└── screenshots/
      interface.png
      generate_code.png
      debug_code.png
      optimize_code.png
      explain_code.png
```

---

## ⚙ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/prompt-based-coding-assistant.git
```

Move into the project folder

```bash
cd prompt-based-coding-assistant
```

Install the required packages

```bash
pip install -r requirements.txt
```

Create a Google Colab Secret

```
GEMINI_API_KEY
```

Run all notebook cells.

---

## 💡 How to Use

1. Describe the coding task to generate Python code.
2. Paste existing code for debugging, optimization, or explanation.
3. Click the corresponding action button.
4. Review the AI-generated output.

---

## 📚 Key Learnings

Building this project helped me learn:

- Integrating Google's Gemini API into developer tools.
- Designing prompts for different software engineering tasks.
- Using prompt engineering for code generation, debugging, and explanation.
- Building interactive AI applications using Gradio.
- Structuring AI workflows for practical coding assistance.

---

## 🔮 Future Improvements

- Support multiple programming languages
- Upload source code files
- Code complexity analysis
- Automatic unit test generation
- Export optimized code
- GitHub integration
- Streamlit deployment

---

## 🤝 Contributing

Contributions and suggestions are welcome.

Feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is licensed under the MIT License.

---

## ⭐ If you found this project useful, consider giving it a star!
