# n8n workflows

My n8n practice workflows from learning n8n with Shweta. Each file is an n8n workflow export (JSON). To try one, open n8n, choose **Import from File**, pick the JSON, then connect your own credentials (OpenRouter, Gmail, LinkedIn, Google Sheets, Supabase and so on). No credential values are stored in these files, only references to credential names.

Words in the file names:

- **(Success)**: the workflow ran correctly.
- **(Testing)** or **(In Process)**: still being built or tested.
- **(Error)**: saved while it still had an error.
- **v2**: a newer copy of a workflow that also has an older copy with the same name in the same folder.

## Folders

| Folder | What is in it |
|---|---|
| `agent-templates/` | Starter AI agent templates (chat trigger, memory, one or two LLMs) |
| `email-agent/` | Chat agents that write and send emails through Gmail |
| `linkedin-agent/` | Agents that write LinkedIn posts and publish them, with or without an image |
| `multi-agent/` | A business idea evaluator: one orchestrator agent calling specialist agents |
| `sheets-chatbot/` | FAQ chatbots that answer from Google Sheets, some connected to a Lovable website |
| `Supabase/` | Agents that use Supabase or Postgres: a RAG vector store and SQL data analyst agents |
| `voice-calling/` | Automated AI voice calls to leads from a Google Sheet |

## Workflows

| Folder | File | What it does | Main nodes |
|---|---|---|---|
| agent-templates | MC-1 (READ ONLY Success) - Template -2 LLM With Gmail.json | Email-writing agent template with two LLMs (main and fallback) and a Gmail send tool | Chat Trigger, AI Agent, OpenRouter, Simple Memory, Gmail Tool |
| agent-templates | MC -2 (READ ONLY Success) - Template - 1 LLM.json | Basic chat agent template with one LLM and memory | Chat Trigger, AI Agent, OpenRouter, Simple Memory |
| agent-templates | MC-3 (READ ONLY Success) - Template -2 LLM.json | Basic chat agent template with two LLMs (main and fallback) | Chat Trigger, AI Agent, OpenRouter, Simple Memory |
| email-agent | MC - Email Agent via Open Router (Success).json | First email agent: chat with it and it sends the email through Gmail | Chat Trigger, AI Agent, OpenRouter, Gmail Tool |
| email-agent | MC - Email Agent via Open Router (Success) - v2.json | Newer copy of the email agent above, with memory added | Chat Trigger, AI Agent, OpenRouter, Simple Memory, Gmail Tool |
| email-agent | MC - Email Agent (Published)-Sept-16.json | Email agent that picks out recipient and subject, writes the email and sends it (published version) | Chat Trigger, AI Agent, OpenRouter, Simple Memory, Gmail Tool |
| email-agent | MC - Email Agent (Success With 2 LLM)-Sept-16.json | Same email agent with a main and a fallback LLM | Chat Trigger, AI Agent, OpenRouter, Simple Memory, Gmail Tool |
| email-agent | MC - Email Agent Open Router (DEMO)-Success.json | Demo email agent that rewrites a rough draft into a polished email before sending | Chat Trigger, AI Agent, OpenRouter, Simple Memory, Gmail Tool |
| email-agent | MC - Google Gemini (Error).json | Email agent tried with Google Gemini as the model (saved with an error) | Chat Trigger, AI Agent, Google Gemini, Simple Memory, Gmail Tool |
| linkedin-agent | MC  LinkedIn Agent(Success).json | First LinkedIn agent: chat a topic and it posts to LinkedIn | Chat Trigger, AI Agent, OpenRouter, Simple Memory, LinkedIn |
| linkedin-agent | MC  LinkedIn Agent(Success) - 15- Sept.json | LinkedIn content-writer agent that writes one post on a topic and publishes it | Chat Trigger, AI Agent, OpenRouter, Simple Memory, LinkedIn |
| linkedin-agent | MC  LinkedIn Agent(Success) - 16- Sept.json | Same LinkedIn agent with a Code step to clean the post before publishing | Chat Trigger, AI Agent, OpenRouter, Code, LinkedIn |
| linkedin-agent | MC  LinkedIn Agent(Success) - 16- Sept - Deep Seek.json | Same LinkedIn agent using a DeepSeek model, tested on a dummy LinkedIn account | Chat Trigger, AI Agent, OpenRouter, Code, LinkedIn |
| linkedin-agent | MC Main Account LinkedIn Agent( Success) - 19- Sept - Deep.json | LinkedIn post writer with a detailed prompt, for the main LinkedIn account | Chat Trigger, AI Agent, OpenRouter, Simple Memory, LinkedIn |
| linkedin-agent | MC Main Account LinkedIn Agent( In Process ) - 19- Sept - Deep copy.json | Copy of the main-account LinkedIn agent (same content as the Success version) | Chat Trigger, AI Agent, OpenRouter, Simple Memory, LinkedIn |
| linkedin-agent | MC 470 LinkedIn Image Post Human ( Success).json | Form-driven LinkedIn post with an AI image (Hugging Face), emailed for human approval before posting | Form Trigger, AI Agent, OpenRouter, HTTP Request, Gmail, LinkedIn |
| linkedin-agent | MC 99LinkedIn Image Post Human ( Success).json | Same image-post workflow set up for the second LinkedIn account | Form Trigger, AI Agent, OpenRouter, HTTP Request, Gmail, LinkedIn |
| multi-agent | MC Business Idea Evaluator Multi Agent.json | Orchestrator agent sends a business idea to Market, Feasibility, Money and Skeptic agents, then a Verdict agent sums up | Chat Trigger, AI Agent, AI Agent Tool, OpenRouter |
| multi-agent | MC Business Idea Evaluator Multi Agent - v2.json | Newer copy of the evaluator above, with a different model | Chat Trigger, AI Agent, AI Agent Tool, OpenRouter |
| multi-agent | MC  Multi Agent  Success.json | Business idea evaluator with memory added | Chat Trigger, AI Agent, AI Agent Tool, OpenRouter, Simple Memory |
| multi-agent | MC  Multi Agent  Open Router (Success).json | Same evaluator with renamed agents (Scout, Challenger, Accountant, Realist, Judge) | Chat Trigger, AI Agent, AI Agent Tool, OpenRouter, Simple Memory |
| sheets-chatbot | MC Chatbot (Success).json | E-commerce FAQ chatbot that answers from a Google Sheet | Chat Trigger, AI Agent, OpenRouter, Simple Memory, Google Sheets Tool |
| sheets-chatbot | MC Chatbot-Integration with Lovable-Publish-1.json | FAQ chatbot published for use on a Lovable website (first version) | Chat Trigger, AI Agent, OpenRouter, Simple Memory, Google Sheets Tool |
| sheets-chatbot | MC Chatbot Published Integration with Lovable-2.json | FAQ chatbot for the Lovable website (second version) | Chat Trigger, AI Agent, OpenRouter, Simple Memory, Google Sheets Tool |
| sheets-chatbot | MC Multisheet Chat Bot(Success).json | FAQ chatbot that looks up three Google Sheets (policies, products, operations) | Chat Trigger, AI Agent, OpenRouter, Simple Memory, Google Sheets Tool |
| sheets-chatbot | MC Get Row from Excel Location Google Drive ( Success).json | Chat agent that reads rows from a spreadsheet in Google Drive | Chat Trigger, AI Agent, OpenRouter, Simple Memory, Google Sheets Tool |
| sheets-chatbot | MC(Testing) Get Row from  Local Excel.json | Test copy of the agent above, reading a different tab of the sheet | Chat Trigger, AI Agent, OpenRouter, Simple Memory, Google Sheets Tool |
| Supabase | MC-3 (Testing) Integration with Supabase.json | RAG chatbot that answers only from documents in a Supabase vector store | Chat Trigger, AI Agent, OpenRouter, Supabase Vector Store, Cohere Embeddings |
| Supabase | MC-3 (Testing) Integration with Supabase - v2.json | Newer copy of the Supabase RAG chatbot above; same workflow, linked to a different Supabase credential | Chat Trigger, AI Agent, OpenRouter, Supabase Vector Store, Cohere Embeddings |
| Supabase | MC (Testing) Super base.json | Test of a chat agent with a Postgres (PGVector) vector store | Chat Trigger, AI Agent, OpenRouter, Postgres PGVector Store |
| Supabase | MC Data Analysis Agent.json | Data analyst agent that reads the database schema and runs SQL to answer questions | Chat Trigger, AI Agent, OpenRouter, Postgres Tool |
| Supabase | SG Data Analyst with Supabase Latest-working.json | Course template of the Supabase data analyst agent (working version) | Chat Trigger, AI Agent, OpenRouter, Google Gemini, Postgres Tool |
| voice-calling | MC_Voice_Calling_GoogleSheet_24June2026.json | Calls leads from a Google Sheet with a Bolna AI voice agent, waits, gets the call transcript, pulls out structured fields with AI and writes them back to the sheet | Manual Trigger, Google Sheets, HTTP Request, Wait, AI Agent, Structured Output Parser |
