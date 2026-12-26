# Roah

Roah is an agriculture chatbot. Ask it about crops, plant diseases, soil or the weather, or send photos of a plant. It answers in Arabic, Darija, French, English and more.

Live site: https://rokia.pythonanywhere.com

## What it does

- Answers farming questions, with up to 5 photos per message
- Gives live weather for your city
- Shows tables, code and math formulas
- Lets you speak your question and listen to the answer
- Warns you when advice is risky, such as pesticides
- Keeps your chats, and lets you pin or delete them

## Built with

Python, Flask, SQLite, HTML, CSS, vanilla JavaScript and Google Gemini.

## Run it

1. Install the packages: `pip install -r requirements.txt`
2. Copy `env.example`, name the copy `.env`, and add your Gemini key
3. Start it: `python app.py`
4. Open http://127.0.0.1:5000

## Please note

Roah can be wrong. For pesticides or serious diseases, ask an agronomist first.
