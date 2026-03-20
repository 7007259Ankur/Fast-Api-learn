🚀 Learn FastAPI

A beginner-friendly project to learn and practice building APIs using FastAPI, one of the fastest Python web frameworks.

📌 Features

⚡ Fast and high-performance APIs

📦 RESTful endpoints

🔁 Auto-reload during development

📄 Interactive API docs (Swagger UI)

🧪 Easy testing and debugging

🛠️ Tech Stack

Python 3.8+

FastAPI

Uvicorn (ASGI server)

📂 Project Structure
learn-fastAPI/
│── main.py          # Entry point of the application
│── requirements.txt # Dependencies (optional)
│── README.md        # Project documentation
⚙️ Installation & Setup
1. Clone the repository
git clone <your-repo-url>
cd learn-fastAPI
2. Create virtual environment (recommended)
python -m venv venv

Activate it:

Windows

venv\Scripts\activate

Mac/Linux

source venv/bin/activate
3. Install dependencies
pip install fastapi uvicorn
▶️ Running the Application

Start the development server:

uvicorn main:app --reload
🌐 API Endpoints
Method	Endpoint	Description
GET	/	Root endpoint
GET	/docs	Swagger UI (API docs)
GET	/redoc	Alternative API docs
📄 Example Code
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello FastAPI 🚀"}
📚 API Documentation

Once the server is running, open:

Swagger UI 👉 http://127.0.0.1:8000/docs

ReDoc 👉 http://127.0.0.1:8000/redoc
