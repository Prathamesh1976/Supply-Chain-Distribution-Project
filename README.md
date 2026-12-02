Supply Chain AI

Upload your supply chain data and just talk to it. A lightweight, single-file web app that lets you chat with Power BI, CSV, and Excel data using the Gemini 2.5 Flash API.

Live demo: <your-netlify-url>

Overview

Supply chain and distribution data usually lives in spreadsheets and dashboards that need analyst time to dig into. Supply Chain AI removes that barrier: drop in a file, ask questions in plain English, and get answers grounded in your own data, whether it's about inventory levels, distribution performance, delays, or demand trends.

The entire app is a single HTML file with no backend and no build step, deployed on Netlify.

Features
Multi-format upload: Power BI-exported data, CSV, and Excel (.xlsx) files
Chat with your data: ask natural-language questions and get answers from the uploaded dataset
Powered by Gemini 2.5 Flash: fast responses at low cost
Responsive design: works on desktop, tablet, and mobile
Zero setup: one HTML file, open it in a browser and go
Tech Stack
Layer	Tool
Frontend	HTML, CSS, vanilla JavaScript (single file)
AI model	Google Gemini 2.5 Flash API
Hosting	Netlify
Getting Started
Prerequisites
A modern web browser
A Gemini API key from Google AI Studio
Run locally
bash
git clone <your-repo-url>
cd supply-chain-ai

Open index.html in your browser, or serve it locally:

bash
python -m http.server 8000

Then visit http://localhost:8000.

Configure your API key

Add your Gemini API key where the app expects it (see the API_KEY setting in index.html).

Security note: Since this is a client-side app, any key embedded in the HTML is visible to users. Don't commit real keys to a public repo. For production, proxy requests through a serverless function (e.g. a Netlify Function) and keep the key in an environment variable.

Usage
Open the app.
Upload a .csv, .xlsx, or Power BI-exported data file.
Ask questions such as:
"Which distribution centers had the most delayed shipments?"
"Summarize inventory levels by region."
"What are the top 5 products by order volume?"
Follow up conversationally to dig deeper.
Working with Power BI files

.pbix files can't be read directly in the browser. Export your tables to CSV/Excel first, or extract them with DAX Studio and upload the result.

Project Structure
supply-chain-ai/
├── index.html    # the entire app (UI, logic, styling)
└── README.md
Deployment

Deployed on Netlify. To deploy your own copy, drag the project folder into Netlify Drop, or connect the repo for continuous deploys.

Limitations & Future Work
Large files may exceed the model's context window; smart chunking or sampling would help
Add charts and visual summaries alongside chat answers
Move API calls to a serverless backend for key security
Support multiple files and cross-dataset queries
License

<choose a license, e.g. MIT>

Author

<your name>: PGCP in AI
