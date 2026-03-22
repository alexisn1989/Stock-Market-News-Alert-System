📈 Stock Market News Alert System
A Python automation project that monitors stock price changes
and sends news alerts when significant price movements are detected.
📋 About
This project monitors a stock's daily price change using the
Alpha Vantage API. When the price moves more than 3% between
yesterday and the day before, it automatically fetches the top
3 related news articles from NewsAPI and sends them via email
so you're always informed about what's moving the market!
✨ Features

📊 Monitors daily stock price changes
📉 Calculates percentage difference automatically
🔺🔻 Shows up or down direction
📰 Fetches top 3 related news articles
📧 Sends formatted email alert
🔒 Secure API key handling

🖥️ Example Output
TSLA: 🔺 4.5%

Email alert sent with top 3 news articles!

Headline: Tesla Reports Record Deliveries
Brief: Tesla has reported record quarterly deliveries...

Headline: Elon Musk Announces New Model
Brief: Tesla CEO announced a new affordable model...

Headline: Tesla Stock Surges After Earnings
Brief: Shares jumped following better than expected...
🛠️ Built With

Python 3
Requests library
Alpha Vantage API — stock price data
NewsAPI — financial news articles
smtplib — email notifications
python-dotenv — secure credentials

🚀 How to Run

Make sure Python is installed
Install required libraries:

pip install requests python-dotenv

Clone this repository:

git clone https://github.com/alexisn1989/stock-news-alert

Create .env file with your credentials:

ALPHA_API_KEY=your_alphavantage_key
NEWS_API_KEY=your_newsapi_key
MY_EMAIL=your_gmail
MY_PASSWORD=your_gmail_app_password

Run the program:

python main.py
📁 Project Structure
stock-news-alert/
├── main.py    ← main program
└── .env       ← credentials (never push to GitHub!)
🔑 API Setup
Alpha Vantage:

Sign up free at alphavantage.co
Copy your API key
Add to .env as ALPHA_API_KEY

NewsAPI:

Sign up free at newsapi.org
Copy your API key
Add to .env as NEWS_API_KEY

Gmail:

Go to myaccount.google.com
Security → App Passwords
Generate password for Python
Add to .env as MY_PASSWORD

📦 Requirements
requests
python-dotenv
smtplib (built into Python)
💡 What I Learned

Working with multiple APIs simultaneously
Calculating percentage changes
Parsing complex nested JSON
List comprehensions for formatting data
Sending formatted emails with smtplib
Environment variables for security
Combining financial and news data
Conditional logic for alerts

👨‍💻 Author
Alexi — Aspiring Python Developer
Currently completing Angela Yu's 100 Days of Code bootcamp
📍 Virginia Beach, VA | Open to remote opportunities
🔗 LinkedIn: your-linkedin-url
🐙 GitHub: github.com/alexisn1989
