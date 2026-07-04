# 📚 Prerequisites

Before running this project, you should have a basic understanding of the following technologies:

- **Flask Framework**
  - Build Python web applications.
  - Documentation: https://flask.palletsprojects.com/

- **Groq API**
  - Integrate AI models into your application.
  - Documentation: https://console.groq.com/docs

- **HTML, CSS, and JavaScript**
  - Frontend development for creating user interfaces.
  - Tutorials: https://www.w3schools.com/

- **Python Programming**
  - Core programming language used in this project.
  - Documentation: https://docs.python.org/3/

- **Git & GitHub**
  - Version control and project management.
  - Documentation: https://git-scm.com/doc

- **Flask Installation**
  - Setup the Flask development environment.
  - Guide: https://flask.palletsprojects.com/en/latest/installation/

- **Ngrok**
  - Expose your local Flask application to the internet for testing.
  - Documentation: https://ngrok.com/docs

---

# 🛠 Technologies Used

- Python
- Flask
- HTML
- CSS
- JavaScript
- Groq API
- Git
- Ngrok

---

# 📦 Project Requirements

Install the required Python packages:

```bash
pip install flask
pip install groq
```

Or install everything using:

```bash
pip install -r requirements.txt
```

---

# 📁 Project Structure

```
project/
│
├── app.py
├── requirements.txt
├── README.md
├── static/
│   ├── css/
│   ├── js/
│   └── images/
├── templates/
│   └── index.html
└── .gitignore
```

---

# 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/project-name.git
```

2. Move into the project folder

```bash
cd project-name
```

3. Create a virtual environment

```bash
python -m venv venv
```

4. Activate the virtual environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

5. Install dependencies

```bash
pip install -r requirements.txt
```

6. Run the Flask application

```bash
python app.py
```

7. Open your browser and visit

```
http://127.0.0.1:5000
```

---

# 🌐 Public Deployment with Ngrok

Start your Flask application, then run:

```bash
ngrok http 5000
```

Copy the generated public URL and share it with others.

---

# 📖 References

- Flask: https://flask.palletsprojects.com/
- Groq API: https://console.groq.com/docs
- Python: https://docs.python.org/3/
- Git: https://git-scm.com/doc
- W3Schools: https://www.w3schools.com/
- Ngrok: https://ngrok.com/docs
