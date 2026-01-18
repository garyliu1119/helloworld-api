# Helloworld API

A minimal FastAPI project that returns a simple greeting message.

## Features
- FastAPI web server
- Single endpoint: `/` returns a JSON hello message

## Requirements
- Python 3.7+
- FastAPI
- Uvicorn (for running the server)

## Setup
1. (Optional) Create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Running the API
Start the server with Uvicorn:
```bash
uvicorn main:app --reload
```

Visit [http://localhost:8000](http://localhost:8000) in your browser.

## Project Structure
- main.py: FastAPI application entry point
- requirements.txt: Python dependencies
- README.md: Project documentation
