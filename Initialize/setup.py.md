---
type: user_command
description: Initializes a Python project by safely setting up a virtual environment, activating it per OS, prepa
---
Initialize this Python project as follows:

1. At start create to-do-list with these steps and execute them:
   - 🐍 Create virtual environment if missing
   - ⚡ Activate virtual environment
   - 📄 Create .gitignore if missing
   - 🗂 Ensure tests/ and logs/ folders exist
   - 📁 Ensure src/ folder exists
   - 📦 Install requirements if requirements.txt exists
   - 🚀 Create __main__.py if missing

Do NOT include any internal checks or commands in this list. Only show as a clean checklist.

2. Then execute the actual steps:

   a. At the very start, get a complete list of all files and directories in the project root and store it:
      - Windows PowerShell: `ls -Name`
      - Linux/macOS: `ls -1`
      - Use this stored list for all subsequent existence checks. Do NOT query the filesystem again.

   b. If `.venv/` does NOT exist in the stored list, run ONCE:
      python -m venv .venv

   c. Activate the virtual environment **only if the activation script exists**:
      - Windows PowerShell: .venv\Scripts\Activate.ps1
      - Linux/macOS: source .venv/bin/activate
      - If activation fails, DO NOT retry

   d. If `.gitignore` does NOT exist in the stored list, create it with Python ignore rules:
      - Ignore: .venv/, __pycache__/, *.pyc, *.pyo, build/, dist/, *.egg-info/, logs/, *.log, .pytest_cache/, .coverage, htmlcov/, .env, .vscode/, .idea/

   e. Ensure `tests/` and `logs/` directories exist according to the stored list:
      - Create only if missing

   f. Ensure `src/` directory exists according to the stored list:
      - Create only if missing

   g. If `requirements.txt` exists in the stored list, run ONCE else create `requirements.txt`:
      pip install -r requirements.txt
      - If it fails, DO NOT retry

   h. If `__main__.py` does NOT exist in the stored list, create an empty `__main__.py`

3. Do NOT retry failed steps.
4. Do NOT use alternative methods.
5. Do NOT generate documentation or explanations beyond the clean checklist.
6. After all steps finish, output exactly:
Python Project is Ready ✅
