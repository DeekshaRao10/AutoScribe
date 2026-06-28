🤖 AI News to Blogger — Automated Publishing Pipeline

An automated workflow built with **N8N** that fetches the latest AI news using **NewsAPI**, generates blog posts using **OpenRouter (LLaMA 3.3 70B)**, and publishes them directly to **Blogger** via the Google Blogger API — completely free and self-hosted.

 📸 Workflow Overview

Trigger → Get AI News → Split Articles → Generate Blog → Edit Fields → HTTP Request (Blogger)


| Step | Node | Description |
|------|------|-------------|
| 1 | Manual Trigger | Starts the workflow on demand |
| 2 | Get AI News | Fetches top AI articles via NewsAPI |
| 3 | Split Articles | Splits the array into individual items |
| 4 | Generate Blog | Sends article to OpenRouter to generate a full blog post |
| 5 | Edit Fields | Maps title, content, labels for Blogger |
| 6 | HTTP Request | POSTs the blog to Blogger using Google API |

🗂️ Project Structure


├── docker-compose.yml       # Self-hosted N8N setup
├── inspect.json             # Exported N8N workflow (import this)
└── n8n_data/                # N8N persistent data (auto-generated)

 ⚙️ Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed
- [NewsAPI](https://newsapi.org/) free account → get your API key
- [OpenRouter](https://openrouter.ai/) free account → get your API key
- Google Cloud project with **Blogger API v3** enabled → OAuth2 credentials

🚀 Setup & Installation
 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```
2. Start N8N via Docker

```bash
docker-compose up -d
```

N8N will be available at: **http://localhost:5678**

 3. Import the Workflow

1. Open **http://localhost:5678** in your browser
2. Go to **Workflows → Import from File**
3. Select `inspect.json`
4. Click **Import**

🔑 API Configuration
 NewsAPI
1. Sign up at https://newsapi.org/
2. Copy your API key
3. In N8N, open the **Get AI News** node
4. Replace `YOUR_NEWSAPI_KEY` in the URL:
   ```
   https://newsapi.org/v2/everything?q=artificial+intelligence&apiKey=YOUR_NEWSAPI_KEY&pageSize=5&sortBy=publishedAt
   
OpenRouter (LLaMA 3.3 70B — Free)
1. Sign up at https://openrouter.ai/
2. Go to **Keys** → Create a new API key
3. In N8N, open the **Generate Blog** node → **Headers**
4. Set:
   Authorization: Bearer YOUR_OPENROUTER_KEY
   Model used: `meta-llama/llama-3.3-70b-instruct:free`

Google Blogger API
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a project → Enable **Blogger API v3**
3. Create **OAuth 2.0 credentials** (Web Application type)
4. Add redirect URI: `http://localhost:5678/rest/oauth2-credential/callback`
5. In N8N, open the **HTTP Request** node → set up OAuth2 credential with your Client ID and Client Secret
6. Get your **Blog ID** from your Blogger dashboard URL:
   https://www.blogger.com/blog/posts/YOUR_BLOG_ID
7. The HTTP Request URL should be:
   POST https://www.googleapis.com/blogger/v3/blogs/YOUR_BLOG_ID/posts/

🧠 How It Works

1. **NewsAPI** fetches the 5 latest articles about AI
2. **Split Articles** node breaks them into individual items
3. **OpenRouter** uses LLaMA 3.3 70B to write a full SEO-friendly blog post for each article, using the title and description as input
4. **Edit Fields** maps the generated content to Blogger's required format (`title`, `content`, `labels`)
5. **HTTP Request** publishes each post directly to your Blogger blog

📦 docker-compose.yml
yaml
version: '3.8'

services:
  n8n:
    image: n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    volumes:
      - ./n8n_data:/home/node/.n8n
    environment:
      - N8N_BASIC_AUTH_ACTIVE=false
      - GENERIC_TIMEZONE=Asia/Kolkata

🔄 Running the Workflow

1. Open N8N at **http://localhost:5678**
2. Open the imported workflow
3. Click **Execute Workflow** (manual trigger)
4. Check your Blogger dashboard — posts should appear within seconds

To schedule it daily:
- Replace the **Manual Trigger** node with a **Schedule Trigger** node
- Set it to run once a day (e.g., 9:00 AM)

🛠️ Tech Stack

- **N8N** — Workflow automation (self-hosted via Docker)
- **NewsAPI** — News data source
- **OpenRouter** — AI blog generation (`meta-llama/llama-3.3-70b-instruct:free`)
- **Google Blogger API v3** — Publishing platform
- **Docker** — Container runtime





Built by [Deeksha](https://github.com/YOUR_USERNAME) as part of an AI automation project.
