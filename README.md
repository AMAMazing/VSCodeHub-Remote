# VS Code Hub Remote

A lightweight, Flask-based local dashboard for managing, launching, and switching between Visual Studio Code projects.

## Features

- **Project Discovery**: Automatically detects VS Code workspaces and projects from your local VS Code storage.
- **Dashboard Interface**: specific web interface to view all your projects.
- **Launch Projects**: Open projects in VS Code directly from the browser.
- **Window Management**:
    - Detects currently active VS Code windows.
    - **Force Focus**: Uses advanced Win32 API calls to bring specific VS Code windows to the foreground, bypassing standard Windows restrictions.
- **Ignore List**: Ability to hide specific folders/projects from the dashboard.
- **Secure Access**: Simple login system (configured via environment variables).

## Prerequisites

- Python 3.x
- Visual Studio Code

## Installation

1. Clone the repository.
2. Install the required Python packages:

```bash
pip install flask flask-wtf waitress python-dotenv pygetwindow
```

## Configuration

1. Create a `.env` file in the root directory (if not already present).
2. Set your desired username and password for the dashboard:

```ini
APP_USERNAME=admin
APP_PASSWORD=secret
```

## Usage

1. Run the application:

```bash
python app.py
```

2. Open your web browser and navigate to:
   `http://127.0.0.1:5000`

3. Log in with the credentials set in your `.env` file.

## Project Structure

- `app.py`: Main Flask application containing routes, logic for finding projects, and Win32 focus handling.
- `templates/`: HTML templates for the login and dashboard pages.
- `ignored_folders.json`: Stores the list of paths hidden from the dashboard (auto-generated).
- `launcher.log`: Application logs.

