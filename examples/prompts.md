# Example prompts for the HubSpot MCP server

These work as written in Claude, ChatGPT, Cursor, Codex, Gemini CLI and the other clients listed in the README. Anything that changes the account comes back as an approval first.

## Read and report

- With Sprites, which Google and LinkedIn campaigns produced qualified leads in HubSpot last month?
- Ask Sprites for open HubSpot deals by stage and owner, with the amount in each.
- Use Sprites to compare HubSpot lead-to-customer rate by lead source next to our ad spend.

## Change, create and launch

- Have Sprites build a LinkedIn audience from HubSpot contacts at the opportunity stage.

## Recurring

- Every Monday, have Sprites summarize new HubSpot leads by source and campaign.

## Tips

- Name the campaign, ad set or page in full. Sprites receives only the request, not the earlier chat.
- Say the period ("last 30 days", "this quarter"); your client passes today's date so it resolves correctly.
- Working on several businesses? Say "switch to <business name>" first (`choose_business`).
- To compare channels, ask about them in one request, for example "compare Google and Meta CPA last month".
