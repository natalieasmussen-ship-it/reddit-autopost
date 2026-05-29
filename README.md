# Reddit Auto-Post Bot

An n8n workflow that automatically generates and publishes Reddit posts using Claude AI, with Slack notifications.

## What it does

1. **Triggers** on a weekly schedule (every Monday at 9am)
2. **Claude AI** generates a relevant, engaging Reddit post (title + body)
3. **Slack** receives a notification with the post content
4. **Reddit** automatically publishes the post
5. **Slack** receives a confirmation with the live Reddit link

## Tech Stack

- [n8n](https://n8n.io) — workflow automation
- [Anthropic Claude](https://anthropic.com) — AI content generation
- [Reddit API](https://www.reddit.com/dev/api/) — post submission via OAuth2
- [Slack API](https://api.slack.com) — notifications

## How to use

1. Import `reddit_autopost_workflow.json` into yo
