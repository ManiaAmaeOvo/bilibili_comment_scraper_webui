Bilibili Comment Scraping Tool

This is a web-based visual Bilibili comment scraping application built on FastAPI and Playwright. Through simple web operations, users can automatically log in to obtain cookies, specify a video BV ID, view scraping logs in real time, and finally download a CSV file containing all comments (optionally including nested replies).
https://img.shields.io/badge/python-3.11-blue.svg
image.png

✨ Features

· Web Visual Interface: No code is required; all operations can be completed in the browser.
· One-Click Automatic Cookie Acquisition: Playwright automatically opens a browser. The user only needs to scan the QR code to log in to Bilibili, and the program automatically captures the required cookies, greatly lowering the barrier to use.
· Scraping by BV ID: Supports entering the BV ID of any Bilibili video as the scraping target.
· Support for Nested Replies: Users can freely choose whether to recursively scrape secondary comments under each main comment (nested replies).
· Real-Time Log Feedback: Uses Server-Sent Events (SSE) to display each status, progress, and possible error during scraping in real time on the web page.
· CSV File Export: After scraping is complete, automatically generates a CSV comment data file and provides a direct download link.
· Asynchronous and Non-Blocking: The backend uses FastAPI and asyncio, ensuring high concurrency and a smooth user experience.

---

⚙️ Intelligent Anti-Risk-Control and Cap-Bypass Strategy

To cope with Bilibili's strict request limits and obtain the most comprehensive data possible, this project includes a dual safeguard strategy:

· Bypassing the API Pagination Cap: We found that Bilibili's API has a pagination cap of approximately 5,000 comments for a single sorting method (it returns a max offset exceeded error). To bypass this limit, this tool automatically executes a dual-sorting scraping strategy:
  1. First, scrape sorted by Time until all comments are obtained or the 5,000-item cap is reached.
  2. Then, automatically switch to scraping sorted by Popularity again until all comments are obtained or the cap is reached.
  3. Finally, the program merges the two results locally and automatically deduplicates them.
     Through this method, for videos with a very large number of comments, a unique comment set far exceeding 5,000 and approaching the theoretical upper limit of 10,000 (or 10,000+ if nested replies are included) can ultimately be obtained. Example: scraped from BV1BK411L7DJ
· Human-Like Anti-Risk-Control Simulation: During the above scraping process, an anti-risk-control mechanism that simulates human behavior is integrated:
  · Chunked Requests and Long Pauses: The program automatically divides requests into randomly sized "chunks" (for example, 8–15 pages each). After each chunk, it performs a random pause of 15–30 seconds to simulate a user's pause while reading comments and break the bot-like pattern of continuous requests.
  · Randomized Delays: Whether for paginated requests within a chunk or concurrent requests for nested replies, all waiting delays are randomized to avoid fixed request intervals.
  · Concurrency Control: When scraping nested reply comments, the number of concurrent tasks is strictly limited via asyncio.Semaphore (default: 5) to prevent triggering server risk control due to a sudden traffic spike.

Strategy Effectiveness and Performance Notes

· Success Rate: After multiple tests, the current strategy can reliably complete tasks when scraping videos with a large number of comments (30k+), such as BV1BK411L7DJ, effectively avoiding risk control and API cap issues.
· Performance: Due to conservative delays and the dual-scraping mode, scraping time will be significantly longer (approximately 5,000 comments every 20 minutes). If your target video has fewer comments (e.g., fewer than 3,000) and you want to speed things up, you can appropriately shorten the asyncio.sleep delay or adjust the chunk size in the app/scraper.py file.

📁 Project Structure

```
.
├── app                  # Main application directory
│   ├── main.py          # FastAPI core logic: routing, WebSocket, SSE, etc.
│   ├── scraper.py       # Core scraper module; calls bilibili-api
│   ├── static           # Static files
│   │   ├── css/style.css
│   │   └── js/main.js
│   └── templates        # Jinja2 frontend templates
│       └── index.html
├── requirements.txt     # Python dependency list
└── run.py               # Project startup file
```

🚀 Quick Start

To ensure a clean environment compatible with the project, using Conda to manage the Python environment is strongly recommended.

Step 1: Environment Preparation

1. Clone the project
   ```bash
   git clone https://github.com/ManiaAmaeOvo/bilibili_comment_scraper_webui
   cd bilibili_comment_scraper_webui
   ```
2. Create and activate a Conda environment (Python 3.11 recommended)
   ```bash
   # Create a new environment named biliscraper and specify Python 3.11
   conda create -n biliscraper python=3.11 -y
   
   # Activate the environment
   conda activate biliscraper
   ```

Step 2: Install Dependencies

1. Install Python packages
   All Python dependencies are recorded in the requirements.txt file.
   ```bash
   pip install -r requirements.txt
   ```
2. Install Playwright browser drivers (very important!)
   Playwright requires a real browser engine to perform automated operations. pip only installs the Python library; we also need to download the browser drivers.
   ```bash
   # This command automatically downloads and installs driver files for Chromium, Firefox, WebKit, etc.
   playwright install
   ```
   If the network is poor or you only want to install the Chrome driver, you can use playwright install chrome.

Step 3: Start the Project

After all dependencies are installed, run run.py in the project root directory.

```bash
python run.py
```

After successful startup, you will see output similar to the following:

```
INFO:     Started server process [xxxxx]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on [http://127.0.0.1:8000](http://127.0.0.1:8000) (Press CTRL+C to quit)
```

📝 Usage Guide

1. Access the application: Open your browser (Chrome recommended) and visit http://127.0.0.1:8000.
2. Automatic Cookie Acquisition:
   · Click the "Get Cookie Automatically" button.
   · The program automatically opens a new browser window and navigates to the Bilibili login page.
   · In the real-time log area of the web page, you will see prompts. Follow the prompts and use the Bilibili mobile app to scan the QR code in the newly opened browser window to complete login.
   · After successful login, the program automatically redirects the page, captures the cookie, and fills it into the text box. After this process is complete, the browser window closes automatically.
3. Enter the video BV ID: In the input box under "Step 2", enter the BV ID of the video whose comments you want to scrape (e.g., BV1TAnozgEpe).
4. Choose whether to scrape nested replies: According to your needs, check or uncheck the "Scrape Nested Replies (Secondary Comments)" checkbox.
5. Start scraping: Click the "Start Scraping" button. The real-time log area below will begin scrolling to show scraping progress.
6. Download the file: When the log shows "File saved successfully!", a clickable download link will appear below. Click the link to download the .csv file containing all comment data.

🛠️ Tech Stack

· Backend:
  · Framework: FastAPI
  · Web Server: Uvicorn
  · Bilibili API Library: bilibili-api
  · Browser Automation: Playwright
· Frontend:
  · Templates: Jinja2
  · Styles and Scripts: Vanilla HTML, CSS, JavaScript
· Real-Time Communication:
  · Cookie Acquisition: WebSocket
  · Log Push: Server-Sent Events (SSE)

🙏 Acknowledgements

· The core scraping functionality of this project relies on the powerful bilibili-api library, which greatly simplifies interaction with the Bilibili API. Thanks to its author for their selfless contribution. Official documentation: https://nemo2011.github.io/bilibili-api/

📄 License

This project is licensed under the MIT License - see the LICENSE file for details.