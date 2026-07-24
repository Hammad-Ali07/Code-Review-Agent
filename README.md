# Code Review Agent

> AI-powered code analysis for identifying bugs, security vulnerabilities, performance issues, and code quality improvements.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-Framework-green.svg)](https://www.langchain.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-black.svg)](https://openai.com/)
[![Code Review](https://img.shields.io/badge/AI-Code%20Review-purple.svg)]()

Code Review Agent is an AI-powered developer tool that analyzes source code and provides structured feedback on bugs, security risks, performance issues, and code quality.

Built with **LangChain** and **OpenAI GPT-4o**, the agent transforms source code into actionable technical feedback, helping developers identify potential issues and improve their code.

It supports code files, inline code snippets, and multiple programming languages.

---

## ✨ Key Features

* 🐛 Identify bugs and correctness issues
* 🔐 Detect potential security vulnerabilities
* ⚡ Identify performance bottlenecks
* 🧹 Detect code quality and style issues
* 💡 Suggest practical improvements
* 📝 Support file-based code review
* 💬 Support inline code snippets
* 🌐 Support multiple programming languages
* 📋 Generate structured review reports
* 🎯 Provide actionable developer recommendations

---

## 🚀 Quick Start

### Requirements

Before getting started, make sure you have:

* Python 3.10 or later
* An OpenAI API key

### Installation

Clone the repository:

```bash
git clone <repository-url>
cd code-review-agent
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Create your environment configuration:

```bash
cp .env.example .env
```

Add your OpenAI API key:

```env
OPENAI_API_KEY=your_api_key_here
```

---

## 💡 Usage

### Review a Source Code File

```bash
python agent.py --file path/to/your/code.py
```

### Review Inline Code

```bash
python agent.py \
  --code "def divide(a, b): return a / b"
```

### Review Code in a Specific Language

```bash
python agent.py \
  --file app.js \
  --language javascript
```

---

## 🧠 How It Works

```text
Source Code
    │
    ▼
┌──────────────────────────┐
│ File or Inline Input     │
└──────────────┬───────────┘
               │
               ▼
┌──────────────────────────┐
│ Code Analysis Agent      │
│ LangChain + GPT-4o       │
└──────────────┬───────────┘
               │
               ▼
┌──────────────────────────┐
│ Issue Detection          │
│ Bugs · Security · Perf.  │
│ Style · Maintainability  │
└──────────────┬───────────┘
               │
               ▼
       Structured Code Review
```

---

## 📊 Review Categories

The agent analyzes code across several categories:

### 🐛 Bugs & Correctness

Identifies:

* Logic errors
* Runtime errors
* Edge cases
* Incorrect assumptions
* Exception-handling issues

### 🔐 Security

Identifies potential issues such as:

* Missing input validation
* Unsafe data handling
* Authentication and authorization concerns
* Injection risks
* Sensitive data exposure

### ⚡ Performance

Analyzes:

* Inefficient algorithms
* Unnecessary computation
* Repeated operations
* Resource usage
* Scalability concerns

### 🧹 Code Quality

Reviews:

* Readability
* Maintainability
* Code organization
* Naming conventions
* Type safety
* Style violations

---

## 📋 Sample Output

```text
🔍 Reviewing: example.py

============================================================
📋 CODE REVIEW
============================================================

## Overall: 🟡 Needs Work

### 1. Bugs & Correctness

- `divide(a, b)` has no zero-division check
  → Can raise `ZeroDivisionError` when `b = 0`.

### 2. Security Issues

- External parameters are not validated.

### 3. Improvements

- Add type hints:

  def divide(a: float, b: float) -> float

- Raise a descriptive `ValueError` when `b == 0`.
```

---

## 🏗️ Tech Stack

| Component      | Technology                 |
| -------------- | -------------------------- |
| Language       | Python                     |
| LLM Framework  | LangChain                  |
| Language Model | OpenAI GPT-4o              |
| Input          | Source Files / Inline Code |
| Output         | Structured Text Review     |
| Interface      | Command Line               |

---

## 🎯 Use Cases

Code Review Agent can be used for:

* Automated code reviews
* Developer assistance
* Security analysis
* Learning and education
* Pull request review automation
* Legacy code analysis
* Code quality improvement
* Technical interview preparation
* AI-powered developer tools

---

## 🔮 Future Improvements

Planned improvements include:

* GitHub Pull Request integration
* GitLab and Bitbucket support
* Automated code patch generation
* Static analysis tool integration
* Support for repository-level analysis
* Dependency vulnerability scanning
* Multi-file project analysis
* CI/CD integration
* Web interface
* JSON and Markdown report exports
* Custom review rules and coding standards

---

## 🤝 Contributing

Contributions, ideas, and feedback are welcome.

To contribute:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test your implementation
5. Submit a pull request

---

## 🔐 Security and Privacy

Source code may contain sensitive or proprietary information.

Before submitting code to an external LLM provider:

* Avoid sharing confidential source code unless appropriate controls are in place.
* Never commit API keys or credentials.
* Store secrets in environment variables.
* Review your organization's code privacy requirements.
* Consider private or self-hosted models for sensitive codebases.

---

## 📄 License

This project is licensed under the MIT License.

See the `LICENSE` file for more information.
