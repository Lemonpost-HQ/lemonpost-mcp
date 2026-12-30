# Lemonpost MCP server

<img src="assets/logo.svg" alt="Lemonpost" width="96" />

Draft, schedule and publish social media posts from your AI assistant. Lemonpost posts to Instagram, TikTok, Facebook, LinkedIn, X, YouTube, Pinterest, Threads and Bluesky.

Server URL: `https://app.lemonpost.co/api/mcp`

This repository holds the server's listing files. The server itself runs at that URL, so there is nothing to install.

## Connect

You need a [Lemonpost](https://lemonpost.co) account with at least one connected social account. Add the server to your client's MCP config:

```json
{
  "mcpServers": {
    "lemonpost": {
      "url": "https://app.lemonpost.co/api/mcp"
    }
  }
}
```

Your client opens Lemonpost in your browser, where you sign in and approve the connection.

## Tools

| Tool | What it does |
|---|---|
| `whoami` | Shows your organization, plan, account quota and brands |
| `list_brands` | Lists the brands you can post to |
| `list_accounts` | Lists a brand's connected social accounts |
| `get_account` | Shows one connected account |
| `get_account_health` | Checks whether an account can post right now |
| `validate_post` | Checks a post against each platform's rules without saving it |
| `create_post` | Saves a draft, schedules a post, adds it to the queue or publishes it |
| `list_posts` | Lists drafts, scheduled, failed and sent posts, and posts in approval |
| `get_post` | Shows a post's content, status, media and targets |
| `get_post_results` | Shows what happened on each platform after publishing |
| `update_post` | Edits or reschedules a draft or scheduled post |
| `delete_post` | Deletes a draft or scheduled post |
| `retry_post` | Runs a post's failed targets again |
| `list_media` | Lists the images and videos in a brand's library |
| `get_media` | Shows one media item |
| `upload_media_from_url` | Imports an image or video from a public URL |
| `delete_media` | Deletes a media item from the library |
| `get_analytics_summary` | Sums up a brand's analytics for a date range |

`create_post` with `publishNow` posts to your real accounts straight away. If your brand requires approval, the post waits for a teammate's review first.

## Links

- Website: [lemonpost.co](https://lemonpost.co)
- AI posting: [lemonpost.co/features/ai](https://lemonpost.co/features/ai)
- Pricing: [lemonpost.co/pricing](https://lemonpost.co/pricing)
- Support: hi@lemonpost.co
