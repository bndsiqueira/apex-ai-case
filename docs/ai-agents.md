# AI agents

Apex AI has three agents, each with a different audience.

| Agent | Talks to | Job |
| --- | --- | --- |
| Pre-sales agent | The dealership's customers, on WhatsApp | Greets, finds the right department, qualifies, books visits, collects financing forms and hands off |
| Support agent | People who use Apex AI | Answers product questions and helps them get unstuck |
| Sales manager agent | Store managers, through reports | Reads real conversations between salespeople and leads, and reports on response time and dropped leads |

A store can run several pre-sales agents, each with its own persona and number. There are types for dealerships, used-vehicle stores and general businesses, and the type decides what the agent is allowed to do.

## Handing off to a person

The hardest part of a sales agent is knowing when to stop. When the agent hands off, it picks the owner, writes a summary, moves the lead to the right stage and applies a tag. The salesperson starts with context.

Showing interest isn't enough to hand off. By default, a customer who writes "I want to buy" still goes through the qualifying questions, so the salesperson gets a lead they can work with. Someone who wants to close the deal, complains or asks for a person goes to a person right away.

We also delay lead ownership on numbers with an AI. A lead has no owner while the agent is working, and the agent assigns one at handoff. A safety net assigns an owner if the conversation goes quiet, so nobody falls through.

## Reading what already happened

A customer often talks to a salesperson before the agent steps in again. So the agent reads the last messages between the customer and the store, including replies a salesperson typed by hand and what an automation or broadcast sent. It doesn't restart the greeting or contradict a person. It also knows which ad the customer clicked to start the chat, and uses it in the conversation and in the handoff summary.

When someone from the store's team writes to the agent, their number is tagged as internal. The agent doesn't treat them as a customer, and they stay out of pipelines, automations and reports.

## Voice notes and photos

Customers send voice notes and photos on WhatsApp and on Instagram Direct. The agent turns both into text before it answers.

Vehicle names are easy to mishear, so the transcription gets a list of names to expect. The list follows the type of store. With a list of motorcycles only, recordings about cars came back with motorcycle names. When the agent can't understand a voice note, it says so and asks the customer to type or send it again.

## Keeping behavior reliable

**Fix the engine, not the store's prompt.** Stores customize their prompts. When an audit of more than 1,200 conversations found the same mistakes across stores, we stopped patching prompts one by one. Behavior rules that apply everywhere live in the engine, and a store's prompt can't turn them off.

**Keep the simulator honest.** Stores test their agent in a simulator. Tests check that the simulator and the production engine apply the same rules. Otherwise the simulator approves what production gets wrong.

**Retry before going silent.** If the model provider fails in the middle of a reply, the engine checks the conversation again and retries up to four times. If every attempt fails, an alarm goes off.

**Follow up with rules.** If a customer goes quiet, the agent follows a schedule the store configures. It stops when a person joins the conversation, and it only writes during service hours.

## Operating the product through MCP

Apex AI has an MCP server, so an AI assistant can operate the admin panel in plain language: read a conversation, test an agent, change a catalog item.

Each connector has an expiry date, a scope and a way to revoke it. Reads and routine changes go straight through. Creating or deleting an agent becomes a request that a person approves inside the product.

We added expiry and scopes after a connector ran a test tool in a loop and spent real API money. An AI client doesn't get tired, so limits have to live on the server.

## Why the sales manager agent runs outside the product

Reading long conversations every day is expensive with per-token billing. So that agent runs outside Apex AI and works through MCP. Inside the product, plain SQL calculates the numbers, and the product stores the finished reports.
