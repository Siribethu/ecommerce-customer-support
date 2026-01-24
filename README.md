# Data Directory

This directory contains all data used by the e-commerce support assistant.

## Structure
- raw/: Knowledge base documents used for RAG
- vector_store/: Auto-generated vector index and metadata
- sample_orders.json: Mock order database
- synthetic_queries.csv: Queries used for evaluation and testing

process
🔹 Step 1: Project Setup (Local)

Developed the project using Python

Created a virtual environment (venv) to manage dependencies

Installed required libraries inside the virtual environment

Stored dependencies in requirements.txt

🔹 Step 2: Understanding File Size Limitation

GitHub allows maximum 25 MB per file

The venv/ folder contains:

Python binaries

Installed libraries

This folder is very large (100MB+) and should never be uploaded

🔹 Step 3: Ignoring Unnecessary Files

A .gitignore file was created to prevent large and sensitive files from being uploaded.

.gitignore contents:
# Virtual environment
venv/

# Environment variables
.env

# Python cache
__pycache__/
*.pyc

# Large data files
data/


This ensures:

Smaller repository size

Better security

Industry-standard project structure

🔹 Step 4: Removing Already Tracked Files

If large files were already added accidentally, they were removed using:

git rm -r --cached venv
git rm --cached .env


Then committed:

git commit -m "Removed virtual environment and env files"

🔹 Step 5: Pushing the Project to GitHub

After cleanup, the project was pushed successfully:

git push

🔹 Step 6: Final Uploaded Structure

Only essential project files were uploaded:

Ecommerce-support-assistant/
├── app/
├── ui/
├── evaluation/
├── requirements.txt
├── README.md
├── .gitignore

🔹 Step 7: Running the Project (For Reviewer / User)

Anyone cloning the repository can run the project using:

python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app/main.py
