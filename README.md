![Modifold Banner](https://modifold.com/images/banner.png?v=3)

# Modifold Discord Bot

Simple Node.js bot that polls the Modifold API and posts new project releases to a Discord channel via webhook.

## What it does

- requests recent projects from Modifold
- tracks already posted project IDs in `sent_projects.json`
- sends a Discord embed for each new project

## Setup

1. Install dependencies:

```bash
npm install
```

2. Configure environment variables:

```bash
cp .env.example .env
```

Fill `WEBHOOK_URL` in `.env`.

3. Run the bot:

```bash
node index.js
```