# Autonomous AI-Driven Lead Acquisition & Optimization Pipeline

An enterprise-grade, full-stack data intelligence system designed to automatically discover, scrape, analyze, and generate hyper-personalized B2B cold outreach strategies for under-optimized online assets.

---

## 🎯 Project Purpose & Core Objective
This platform was engineered as a high-performance demonstration of data analytics engineering, systems automation, and real-world business utility. 

* **For Clients:** It serves as a proof-of-concept showing how automated workflows can eliminate hundreds of hours of manual lead sourcing, instantly flagging high-value business prospects and drafting high-converting outreach messages backed by real cold performance metrics.
* **For Interviewers & Engineering Teams:** It showcases robust full-stack design patterns, including asynchronous processing engines, resilient headless browser automation, relational database schemas, and modern component-driven micro-frontend design.

---

## 🛠️ The High-Level Architecture
The system operates as a unified three-tier infrastructure:

```text
[ Data Engine (Playwright) ] ──> [ FastAPI Backend Server ] ──> [ PostgreSQL Database Server ]
                                             │
                                             └───> [ Next.js 16 Dark-Mode Dashboard UI ]

########################################################################################################################################

## ⚙️ Step-by-Step Installation & Local Deployment Guide

Follow these steps to clone, configure, and boot the entire pipeline fresh on your local environment.

### 🌐 Prerequisites
Ensure you have the following core system tools installed:
* **Python 3.11+**
* **Node.js (v18 or higher)**
* **PostgreSQL Engine**

---

### 📥 Step 1: Clone the Core Codebase
Open your terminal window and fetch the repository using Git:
```bash
git clone [https://github.com/pruthvi252525-sudo/ai-lead-pipeline.git](https://github.com/pruthvi252525-sudo/ai-lead-pipeline.git)
cd ai-lead-pipeline

```

---

### 🗄️ Step 2: Provision the Database Engine

The pipeline relies on a dedicated PostgreSQL storage node to persist acquired business profiles.

1. Open **pgAdmin 4** (or your preferred database client).
2. Right-click the server instance and create a new database named exactly: **`lead_db`**
3. Navigate into the backend directory and run the standalone initialization script to build out your schema tables automatically:
```bash
cd backend
python init_db.py

```


*(You should see a verification message: `✅ Tables successfully created within lead_db context!`)*

---

### 🔌 Step 3: Configure and Launch the FastAPI Backend Server

1. Inside the root of the `/backend` folder, create a new configuration environment file named exactly:
📄 **`.env`**
2. Open the file and add your secure Gemini API token credentials:
```env
GEMINI_API_KEY="your_actual_google_gemini_api_key_here"

```


3. Initialize an isolated virtual environment shell and pull down the application dependencies:
```bash
# Create environment wrapper
python -m venv venv

# Activate environment (Windows)
call venv\Scripts\activate

# Pull down framework packages
pip install fastapi uvicorn sqlalchemy asyncpg httpx pydantic

```


4. Fire up the backend application microservice:
```bash
uvicorn main:app --reload

```


The backend service is now listening for requests at `http://localhost:8000`.

---

### 🖥️ Step 4: Launch the Next.js Dashboard Control Desk UI

Open a **second, completely independent terminal window**, navigate down into the user interface directory, and initialize the frontend environment:

```bash
cd ai-lead-pipeline/frontend
npm install
npm run dev

```

Once the compilation engine boots up, open your web browser and navigate directly to:
👉 **`http://localhost:3000/dashboard`**

You should see the clean, dark-mode data workspace showing a connected, empty queue profile array.

---

### 🚀 Step 5: Execute the Automated Web Scraper Crawl

To simulate a live lead ingestion run, open a **third terminal window**, step into the scraper folder directory, and run the automated execution script:

```bash
cd ai-lead-pipeline/scraper
pip install playwright
playwright install
python run_audit.py

```

Once the script completes, it will automatically parse the target domain metrics, fetch a personalized B2B cold email strategy from the AI layer, and inject the records directly into your database.

**Flip back over to your dashboard at `http://localhost:3000/dashboard` and hit refresh to see the data load live into the interface grid grid system!**

```

```
