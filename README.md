# n8n SharkTank Final Project Automation

## What this workflow does
1. Receives a project submission through an n8n Webhook.
2. Sends the project to three AI reviewers in parallel:
   - Funding Agent: business viability and funding readiness.
   - Senior Engineer Agent: technical feasibility and engineering risks.
   - Marketing Agent: audience, competition and go-to-market plan.
3. Combines the three scores and votes.
4. Recommends `FUND` only if at least 2 of 3 agents vote FUND **and** the average score is at least 65/100.
5. Sends the report to Telegram and Discord.
6. Returns a JSON result to the submitting client. The response acts as the current review/leaderboard entry.

## Import
1. Open n8n.
2. Select **Workflows → Import from File**.
3. Choose `SharkTank_n8n_workflow.json`.
4. Open each node and replace the placeholders below.

## Required setup
### OpenAI
In each of the three AI HTTP Request nodes, replace:
`REPLACE_WITH_OPENAI_API_KEY`
with your OpenAI API key. The workflow uses the `gpt-4o-mini` chat completions endpoint. API usage may incur charges.

### Telegram
1. Create a bot with Telegram's BotFather.
2. Obtain the bot token and the destination chat ID.
3. In **Send Result to Telegram**, replace `REPLACE_WITH_TELEGRAM_BOT_TOKEN` in the URL and `REPLACE_WITH_TELEGRAM_CHAT_ID` in the JSON body.
4. Start a chat with the bot (or add it to the destination group) before sending.

### Discord
1. In your Discord server, create a channel webhook in channel settings → Integrations → Webhooks.
2. In **Send Result to Discord**, replace `REPLACE_WITH_DISCORD_WEBHOOK_URL` with that webhook URL.

Keep API keys and webhook URLs private. For a production deployment, use n8n credentials or environment variables rather than leaving secrets in workflow node fields.

## Test the workflow
1. Save the workflow.
2. Click **Listen for Test Event** on the Webhook node.
3. Send a POST request to the displayed Test URL with JSON like:

```json
{
  "projectName": "Campus Meal Planner",
  "description": "A platform that helps students plan affordable meals and reduce food waste.",
  "problem": "Students struggle to plan low-cost meals and use groceries before they expire.",
  "targetMarket": "University students",
  "businessModel": "Freemium subscription with campus partnerships",
  "technology": "Web application with recommendation engine",
  "budget": "Initial student project budget: 500 USD",
  "team": "Three student developers",
  "submittedBy": "Student Name"
}
```

Example using curl:

```bash
curl -X POST "YOUR_N8N_WEBHOOK_TEST_URL" \
  -H "Content-Type: application/json" \
  -d '{"projectName":"Campus Meal Planner","description":"Affordable meal planning for students","problem":"Food waste and meal costs","targetMarket":"University students","businessModel":"Freemium","technology":"Web app","submittedBy":"Student"}'
```

The final JSON response includes each agent's score, average score, funding votes, final decision, and report text.

## Leaderboard note
This starter workflow returns a structured result for every submission and broadcasts it to Telegram and Discord. It does **not** create permanent ranked storage by itself. For a persistent leaderboard across runs, connect the final decision node to Google Sheets, Airtable, or an n8n Data Table and store project name, timestamp, agent scores, average score, and final decision.

## Submission checklist
- [ ] Import workflow JSON into n8n.
- [ ] Add OpenAI API key to all three AI reviewer nodes.
- [ ] Configure Telegram bot token and chat ID.
- [ ] Configure Discord webhook URL.
- [ ] Test with a sample project.
- [ ] Activate the workflow and use the Production Webhook URL.
- [ ] Capture screenshots of successful executions and both notifications for the LMS submission.

## Important
This is an importable workflow template. It requires your own n8n instance, API keys, Telegram bot and Discord webhook. These external services are not connected or activated by this ZIP. The AI agents provide decision support; their funding recommendation is not a real investment decision.
