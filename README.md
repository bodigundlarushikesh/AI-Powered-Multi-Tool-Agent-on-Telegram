# AI-Powered Multi-Tool Agent on Telegram

An n8n workflow that receives Telegram messages, uses Google Gemini to understand the request, selects an appropriate tool, and sends the final answer back to Telegram.

## Features

- Telegram Trigger: Starts the workflow on a new message.
- AI Agent + Google Gemini Chat Model: Interprets the request and selects tools.
- SerpAPI: Searches the live web for current information and general web queries.
- Calculator: Evaluates mathematical expressions and supported numerical conversions.
- Wikipedia: Retrieves encyclopedic information about people, organizations, and topics.
- Google Calendar: Creates, retrieves, or updates events using authorized operations.
- Telegram Send Message: Returns the agent's final response to the originating chat.

## Workflow Structure

```text
Telegram Trigger
       |
       v
    AI Agent --------------------> Telegram: Send Message
       |
       +-- Google Gemini Chat Model
       +-- SerpAPI / HTTP Request tool
       +-- Calculator
       +-- Wikipedia
       +-- Google Calendar
```

The model and tools attach to the AI Agent's model/tool connectors. They are not separate sequential steps after the agent.

## Prerequisites

- An n8n instance with access to the required nodes.
- A Telegram bot token from BotFather.
- A Google Gemini API key.
- A SerpAPI API key and available search quota.
- Google Calendar OAuth2 credentials and calendar permissions.

## Setup

1. Create a Telegram bot and configure the Telegram Trigger credential. Select message updates.
2. Connect the Telegram Trigger to an AI Agent.
3. Attach a Google Gemini Chat Model and configure its credentials.
4. Set the AI Agent prompt source to Define below. Set Prompt (User Message) to Expression:

   ```javascript
   {{ $('Telegram Trigger').first().json.message.text }}
   ```

5. Attach Calculator, Wikipedia, and Google Calendar tools to the AI Agent. Configure Google Calendar OAuth2 and the required calendar operations.
6. Attach SerpAPI. If the official community node cannot be installed on your n8n instance, use an HTTP Request Tool instead:
   - Method: GET
   - URL: `https://serpapi.com/search.json`
   - Query parameters: `api_key` (secure credential), `q` (search query), and `engine` (`google`).
   - Make `q` an AI-defined parameter or map it to a valid search string. A blank `q` will fail.
   - Store API keys in n8n credentials, not in prompts or exported JSON.
7. Add a Telegram Send Message node after the AI Agent. Configure:

   Chat ID (Expression):

   ```javascript
   {{ $('Telegram Trigger').first().json.message.chat.id }}
   ```

   Text (Expression):

   ```javascript
   {{ $json.output }}
   ```

8. Execute the full workflow, send a fresh Telegram message, and inspect the execution logs to confirm which tool was called.
9. Publish or activate the workflow after successful testing. Ensure the Telegram bot is not simultaneously used by another conflicting webhook workflow.

## AI Agent System Message

```text
You are a Telegram multi-tool assistant. Understand the user's intent and
choose the appropriate tool before answering.

- Use Calculator for arithmetic, percentages, and numerical conversions.
- Use Wikipedia for encyclopedic background about people, organizations,
  companies, and general topics.
- Use SerpAPI for current information, live web research, and queries that
  need web search results.
- Use Google Calendar for event creation, retrieval, and updates. Ask for
  missing dates, times, time zones, or event identifiers. Confirm ambiguous
  or consequential changes before executing them.
- Answer simple conversational questions directly.
- Use actual tool results in your answer. Never invent search results,
  calculations, or calendar actions.
- If a tool fails, explain the failure clearly instead of claiming success.
- Return a concise, helpful final answer suitable for Telegram.
```

## Test Cases

| Telegram message | Expected behavior |
| --- | --- |
| `Calculate 25 + 25` | Calculator returns 50; Telegram receives the result |
| `Who was Albert Einstein?` | Wikipedia retrieves background information |
| `Find current news about AI` | SerpAPI performs a web search |
| `Create a meeting tomorrow at 3 PM` | Agent obtains missing details and uses Calendar |
| `Hello` | Agent responds directly |

## Troubleshooting

- No prompt specified / undefined: Run the full workflow with a fresh Telegram message. Verify `message.text` in the trigger output.
- Tool not called: Verify the tool is connected to the Agent's Tool port and the system message describes when to use it.
- Missing query `q`: Supply a nonempty search query to SerpAPI. Verify the endpoint and credentials.
- Telegram repeats the user's message: Map the outgoing Text field to the AI Agent's `output`, not the trigger's `message.text`.
- Calendar errors: Check OAuth2 permissions, calendar selection, event dates, and time zones.
- Community node unavailable: Ask the n8n administrator to install it or use an HTTP Request Tool.

## Export and Submission

In the n8n workflow editor, open the workflow menu and choose Download/Export workflow. Save the resulting `.json` file alongside this README.

Verify that the exported workflow imports successfully and that credentials are configured separately. Never publish API keys or tokens.

## Documentation

- [n8n AI Agent](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/)
- [n8n Telegram](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.telegram/)
- [n8n SerpAPI](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolserpapi/)
- [n8n Wikipedia](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolwikipedia/)
- [n8n Google Calendar](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlecalendar/)
- [n8n Calculator](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolcalculator/)
