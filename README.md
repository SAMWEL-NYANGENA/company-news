# Latest Company News Before Meetings (n8n Automation)

This n8n workflow automatically sends you the latest news about companies you are scheduled to meet, so you walk into every call informed and prepared.

It scans your Google Calendar each morning, extracts company names from meeting titles, fetches recent news using NewsAPI, and delivers a clean, readable summary straight to your inbox.

---

## What Problem This Solves

Sales calls, partnerships, interviews, and client meetings often fail because:
- You forget to research the company
- You rely on outdated information
- You rush Google searches minutes before the call

This workflow removes that friction entirely.

Every morning, you get **fresh, relevant company news**, without lifting a finger.

---

## Workflow Overview

![n8n Workflow](n8n.png)

### How it works (plain English)

1. **Scheduled Trigger**
   - Runs automatically every morning at 7:00 AM

2. **Google Calendar Fetch**
   - Pulls all meetings scheduled for today (or the next few days)

3. **Meeting Filter**
   - Only keeps events that start with:
     - `Meeting with`
     - `Call with`

4. **Company Name Extraction**
   - Cleans the meeting title to extract the company name

5. **News Fetching (NewsAPI)**
   - Searches for recent articles related to the company
   - Configurable lookback period (default: last 10 days)
   - Limits the number of articles returned

6. **Email Formatting**
   - Converts the news results into a clean HTML email layout

7. **Email Delivery**
   - Sends the formatted news digest to your inbox via Gmail

If there are **no meetings**, the workflow exits gracefully without sending anything.

---

## Example Output

![Email Output](gmail.png)

Each email contains:
- Article title (clickable)
- Short description or summary
- News source
- Clean, readable formatting

Perfect for a quick scan before a call.

---

## Requirements

- n8n (Cloud or Self-hosted)
- Google Calendar account
- Gmail account
- NewsAPI account (free tier works)

---

## Setup Instructions

### 1. Clone or Import the Workflow

- Copy the workflow JSON
- In n8n:
  - Go to **Workflows**
  - Click **Import from clipboard**
  - Paste the JSON and save

---

### 2. Configure Credentials

You’ll need to set up:
- **Google Calendar OAuth**
- **Gmail OAuth**

n8n will guide you through the authentication steps.

---

### 3. Get a NewsAPI Key

1. Go to https://newsapi.org
2. Create a free account
3. Copy your API key

In the **Setup** node:
- Replace `YOUR API KEY` with your actual key

---

### 4. Customize the Setup Node

Inside the `Setup` node you can configure:

```json
apiKey       → Your NewsAPI key  
newsAge      → How many days back to search  
maxArticles  → Max articles per company  
emails       → Where the report is sent  
