Instructions to run the backend
-------------------------------

1. Extract the ZIP into a folder, for example:
   C:\Users\you\Desktop\backend

2. Open a terminal in that folder.

3. (Recommended) Create and activate a virtual environment:

   python -m venv venv

   # Windows PowerShell:
   venv\Scripts\Activate.ps1

   # Windows cmd:
   venv\Scripts\activate.bat

4. Install dependencies:

   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt

5. Run the app:

   python backend.py

6. Test endpoints:
   GET  http://127.0.0.1:5000/
   GET  http://127.0.0.1:5000/api/tasks
   POST http://127.0.0.1:5000/api/tasks   (JSON body: { "title": "Buy milk" })
   DELETE http://127.0.0.1:5000/api/tasks/1

Notes:
- This project uses SQLite. A file named local.db will be created automatically on first run.
- If you run into 'module not found' errors, ensure you're using the correct Python interpreter and that dependencies are installed in that environment.
