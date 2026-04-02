# Flask App

A simple Flask application starter template.

## Setup

1. Create a virtual environment:
   ```bash
   python -m venv venv
   ```

2. Activate the virtual environment:
   - On Windows: `venv\Scripts\activate`
   - On macOS/Linux: `source venv/bin/activate`

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the application:
   ```bash
   python app.py
   ```

5. Open your browser and navigate to `http://localhost:5000`

## Project Structure

```
flask-app/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── templates/          # HTML templates
│   ├── index.html
│   └── about.html
├── static/             # Static files (CSS, JS, images)
│   └── style.css
├── .gitignore         # Git ignore file
└── README.md          # This file
```

## Routes

- `/` - Home page
- `/about` - About page
