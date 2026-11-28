# University Grade Entry System

A full-stack application for managing university students, courses, enrollments, and grades. The application uses Python, FastAPI, SQLAlchemy, MySQL, HTML, CSS, and JavaScript.

## Requirements

- Python 3.10 or newer
- MySQL Server
- pip

## Project Setup

1. Clone the repository:

```powershell
git clone https://github.com/GraysonDomoleczny/university-grade-system
```

2. Navigate to the project directory:

```powershell
cd university-grade-system
```

3. Create a Python virtual environment:

```powershell
python -m venv .venv
```

4. Activate the virtual environment:

```powershell
.venv\Scripts\Activate.ps1
```

5. Install the required dependencies:

```powershell
python -m pip install -r requirements.txt
```

## Database Setup

1. Open the `.env.example` file located in the project root directory:

```powershell
notepad .env.example
```

2. Update the two environment variables with your MySQL username and password. Save the file.

3. Copy the contents of `.env.example` into a new `.env` file:

```powershell
Copy-Item .env.example .env
```

4. Connect to your MySQL server from the project root directory:

```powershell
mysql -u YOUR_MYSQL_USERNAME -p
```

Enter your MySQL password when prompted.

5. At the MySQL prompt, execute the database script:

```sql
source app\database.sql
```

6. Exit the MySQL prompt:

```sql
exit
```

7. Return to PowerShell and populate the database with the initial data:

```powershell
python app/seed.py
```

## Running the Application

From the project root directory, with the virtual environment activated, start the FastAPI server:

```powershell
python -m uvicorn --app-dir app main:app --reload
```

The server will be available at:

```text
http://127.0.0.1:8000
```

## Running the Client

The HTML, CSS, and JavaScript frontend is served directly by FastAPI. No separate frontend server is required.

Open the following address in your browser:

```text
http://127.0.0.1:8000
```

The frontend communicates with the backend through HTTP requests.

## Stopping the Application

To stop the server, press `CTRL + C` in the terminal.
