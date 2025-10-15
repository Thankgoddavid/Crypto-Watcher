■ Crypto Watcher — Automated Crypto Monitoring System
Built with Make.com | Week 3 Assessment – Loubby AI x DivVerse Labs Automation Bootcamp

OVERVIEW
Crypto Watcher is a fully automated crypto monitoring system built on Make.com.
It connects to the CoinGecko API to track live cryptocurrency prices, detect major market changes, and deliver real-time alerts to Telegram while logging activity in Google Sheets.
This project was developed as part of the Loubby AI x DivVerse Labs Automation Bootcamp (Week 3 Assessment), focusing on real-world automation design, API integration, and multi-channel notification systems.
Crypto Watcher demonstrates how no-code tools can simplify complex workflows — from data collection and filtering to instant messaging and data persistence — without writing a single line of traditional code.

⚙️ CORE FEATURES
1. Webhook Trigger
Initiates the scenario whenever a POST request is received. This allows external tools, schedulers, or automations to kick off the crypto data fetch.
2. HTTP Module (CoinGecko API)
Retrieves live cryptocurrency data such as current price, 24-hour change, market cap, trading volume, and timestamp.
3. JSON Parser
Converts the raw API response into structured, readable data fields that can be filtered, analyzed, or logged.
4. Filter + Router Logic
Applies conditional rules to identify significant price changes (for example, ±5%) and routes the filtered results to multiple destinations simultaneously.
5. Telegram Notification System
Sends professional, formatted alerts to Telegram — notifying users of sudden crypto market shifts in real time.
6. Google Sheets Data Logging
Automatically records each alert with all relevant metrics and a timestamp for future review and trend analysis.

🧩 SCENARIO WORKFLOW
Below is the step-by-step structure of the Crypto Watcher automation inside Make.com:
Webhook (Trigger)
   ↓
HTTP (Get Coin Data from CoinGecko)
   ↓
Parse JSON (Extract Fields)
   ↓
Filter (Check for Price Change Threshold)
   ↓
Router
   ├── Route 1 → Telegram Notification  
   └── Route 2 → Google Sheets Logging
Each path in the router performs a distinct action — one for real-time alerts, the other for record-keeping — ensuring the automation runs efficiently without duplicating work.

📡 API REFERENCE
The automation retrieves live cryptocurrency market data using the CoinGecko Public API. It does not require authentication and provides real-time metrics for the most traded coins.
Endpoint Used: https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc&per_page=5&page=1&sparkline=false

Primary Data Fields Retrieved:
1. id – Coin identifier
2. symbol – Coin ticker symbol (e.g., BTC, ETH)
3. name – Full coin name
4. current_price – Current trading price in USD
5. price_change_percentage_24h – Price movement over the last 24 hours
6. market_cap – Total market capitalization
7. total_volume – 24-hour trading volume
8. last_updated – Timestamp of the most recent data update
This API acts as the backbone of the system, supplying the automation with fresh crypto data every time the webhook triggers a new run.

💬 TELEGRAM MESSAGE FORMAT
Each alert sent through Telegram is designed to be clear, concise, and visually formatted for readability. The message template dynamically inserts live crypto data from the CoinGecko API.
Example Message:
📢 Market Update

Hey there! {{Name}} ({{Symbol}}) has moved {{Price change percentage 24h}}% in the last 24 hours.

💰 Current Price: ${{Current price}}
📊 Market Cap: ${{Market cap}}
📈 24h Volume: ${{Total volume}}
🕒 Last Updated: {{Last updated}}

Stay informed and trade wisely.

Message Configuration in Make.com:
Parse Mode: Markdown
Notification Type: Instant
Disable Link Preview: Yes (optional, for cleaner output)
The goal of this message design is to balance professional clarity with quick readability, allowing users to act fast when the market shifts.


📊 GOOGLE SHEET STRUCTURE
Every time a crypto alert is triggered, the system automatically logs key market data into a Google Sheet. This provides a running historical record of all price alerts and makes it easy to analyze patterns over time.
Sheet Columns:
| Coin Name | Symbol | Current Price (USD) | 24h Change (%) |        Market Cap |          Volume |        Timestamp |
| --------- | ------ | ------------------: | -------------: | ----------------: | --------------: | ---------------: |
| Bitcoin   | BTC    |             110,995 |          -2.41 | 2,212,529,150,984 | 130,689,601,331 | 2025-10-11 23:08 |
| Ethereum  | ETH    |            3,738.67 |          -4.13 |   451,400,615,210 |  67,481,100,885 | 2025-10-11 23:08 |

Logging Logic:
A new row is created each time a qualifying alert passes the filter.
The timestamp reflects the exact moment the CoinGecko data was fetched.
This sheet can later be connected to visualization tools like Google Data Studio or Lovable UI dashboards for trend tracking.

🚀 HOW TO USE
To use Crypto Watcher, import the CRYPTO WATCHER.blueprint.json file into Make.com and open the scenario.
Next, set up your connections — a Webhook to trigger the scenario, a Telegram bot created through @BotFather
 for sending alerts, and Google Sheets for data logging. The CoinGecko API doesn’t require authentication, so the HTTP module works straight out of the box.
After connecting everything, run the scenario once to test the workflow. You should see formatted messages arrive on Telegram and new data rows appear in your Google Sheet. Once confirmed, activate the scenario so it runs automatically based on your chosen schedule or webhook calls.
This setup gives you a fully automated crypto tracker that delivers real-time alerts and logs market data without writing a single line of code.

🏁 PROJECT CONTEST
Crypto Watcher was developed as part of Week 3 of the Loubby AI x DivVerse Labs Automation Bootcamp, a hands-on learning program focused on building real-world automation systems using Make.com and public APIs.
The objective of this assessment was to design a complete, event-driven system that could:
Fetch live cryptocurrency data through an open API
Process and filter the data automatically
Deliver alerts and updates through communication channels like Telegram
Log results for continuous tracking and future analysis
The project showcases practical no-code automation design, emphasizing data handling, logic control, and multi-platform integration. It demonstrates how anyone — even without traditional programming — can create production-grade automation workflows using modular tools.

📸 RECOMMENDED ASSETS
Scenario Screenshot
<img width="1372" height="597" alt="image" src="https://github.com/user-attachments/assets/89c74aef-0f04-4753-9745-7f231dd60309" />
Google Sheets Screenshot
<img width="1372" height="597" alt="image" src="https://github.com/user-attachments/assets/d6fac642-8da8-40bf-b181-711f15326de3" />

🧾 LICENSE
This project is provided for educational and demonstration purposes under the MIT License.
You are free to reuse, modify, or extend it in any way, provided that you include proper attribution to the original author.

Author: Thankgod David
Project: Crypto Watcher Automation
Bootcamp: Loubby AI x DivVerse Labs (Week 3 Assessment)
Platform: Make.com
By sharing this project publicly, the goal is to promote hands-on learning, creative automation design, and practical no-code development skills.
