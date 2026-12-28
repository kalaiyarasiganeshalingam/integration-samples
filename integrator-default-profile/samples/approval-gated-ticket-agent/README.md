# Approval-Gated Ticket Agent

## Description

A human-in-the-loop support ticket assistant on Telegram, powered by a Ballerina AI agent. Employees ask about their own tickets in plain language, and the **Ticket Agent** looks them up in PostgreSQL. When an employee asks for a status change, the agent pauses and sends the proposed change to a manager with signed **Approve** and **Reject** buttons. The change is applied only if the manager approves it, and the employee is told the outcome either way. Conversation history and paused runs are stored in PostgreSQL, so a pending approval survives a restart.

## How It Works

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    User(["👤 Employee"])
    Manager(["👔 Manager"])

    subgraph Chat["Telegram"]
        Bot["💬 Telegram Bot"]
        Ngrok["🌐 ngrok tunnel"]
    end

    subgraph Ballerina["Agent Builder"]
        Trigger["⚡ Telegram Trigger\nonMessage / onCallbackQuery :8090"]
        Agent["🤖 Ticket Agent"]
        Gate["🔒 Approval gate\nsigned buttons, expiry"]
    end

    subgraph Database["PostgreSQL"]
        Tickets["🎫 tickets"]
        Approvals["📋 approval_requests\nticket_audit"]
        Memory["🧠 chat_messages\ncheckpoints"]
    end

    %% Trigger flow
    User -- "question / change request" --> Bot
    Bot -- "webhook" --> Ngrok
    Ngrok -- "forward" --> Trigger
    Trigger -- "message" --> Agent

    %% Read-only tools
    Agent -- "listMyTickets / getTicket" --> Tickets
    Tickets -. "ticket details" .-> Agent
    Agent <-- "history, paused runs" --> Memory

    %% Approval flow
    Agent -- "updateTicketStatus (paused)" --> Gate
    Gate -- "record request / decision" --> Approvals
    Gate -- "sendApprovalMessage" --> Bot
    Bot -- "Approve / Reject buttons" --> Manager
    Manager -- "button press" --> Bot
    Trigger -- "verify decision" --> Gate
    Gate -. "resume run" .-> Agent
    Agent -- "updateTicketStatus (approved)" --> Tickets
    Agent -- "reply" --> Bot

    %% Node styling
    classDef userNode fill:#D6EAF8,stroke:#2AABEE,stroke-width:3px,color:#1A5276
    classDef chatNode fill:#D6EAF8,stroke:#2AABEE,stroke-width:2px,color:#1A5276
    classDef agentNode fill:#EDE7F6,stroke:#7E57C2,stroke-width:2px,color:#4A235A
    classDef dbNode fill:#FFF8E1,stroke:#FFB300,stroke-width:2px,color:#7D5A00

    class User,Manager userNode
    class Bot,Ngrok chatNode
    class Trigger,Agent,Gate agentNode
    class Tickets,Approvals,Memory dbNode

    %% Subgraph styling
    style Chat fill:#EBF5FB,stroke:#2AABEE,stroke-width:2px,color:#1A5276
    style Ballerina fill:#F4ECF7,stroke:#7E57C2,stroke-width:2px,color:#4A235A
    style Database fill:#FFFDE7,stroke:#FFB300,stroke-width:2px,color:#7D5A00
```

## Prerequisites

- ngrok ([download for your OS](https://ngrok.com/download) or `brew install ngrok` on Mac) to expose the local webhook to Telegram over HTTPS
- A **Telegram bot** and its token
- A **PostgreSQL** database (version 13 or later) and the `psql` client
- WSO2 Integrator, with the default WSO2 model provider configured. In WSO2 Integrator, run the **Configure default WSO2 model provider** command. It adds the provider's settings to `Config.toml`.

### Creating the Telegram bot

1. In Telegram, open a chat with [@BotFather](https://t.me/BotFather) and send `/newbot`
2. Follow the prompts and copy the token; this is `telegramBotToken`
3. Have both the employee and the manager open the bot and press **Start**. A bot cannot message someone who has not started a chat with it.

You can use one Telegram account as both the employee and the manager to try the sample.

### Setting up the database

From the sample root, create the database and load the schema:

```bash
createdb -h localhost -U postgres approvals
psql -h localhost -U postgres -d approvals -f resources/schema.sql
```

The script creates these tables and inserts one sample ticket. You assign that ticket to an employee in [Usage Instructions](#usage-instructions).

| Table | Purpose |
|-------|---------|
| `tickets` | Support tickets, each owned by a Telegram chat ID |
| `approval_requests` | Status changes sent for approval, and the decision on each |
| `ticket_audit` | Requests, decisions, expiries, refused button presses, and applied updates |
| `workflow_errors` | Agent, approval, and Telegram delivery failures |
| `chat_messages`, `checkpoints` | Agent conversation history and paused runs |

## Configuration

Copy `Config.toml.example` to `Config.toml` in the sample root and fill in the values:

```toml
# Signs the Approve/Reject buttons; at least 32 characters. Generate with: openssl rand -hex 32
secretKey          = "<random secret>"
approvalTtlSeconds = 86400   # how long the manager has to decide

# Telegram trigger
telegramBotToken = "<bot token from BotFather>"
port             = 8090
webhookUrl       = "https://<your-ngrok-subdomain>.ngrok-free.app/"
managerChatId    = 0         # the manager's Telegram user ID; see Usage Instructions

# PostgreSQL
dbHost     = "localhost"
dbPort     = 5432
dbUser     = "postgres"
dbPassword = "<database password>"
dbName     = "approvals"

# Added by the "Configure default WSO2 model provider" command.
[ballerina.ai.wso2ProviderConfig]
serviceUrl  = "<SERVICE_URL>"
accessToken = "<ACCESS_TOKEN>"
```

## Usage Instructions

1. Start ngrok in a separate terminal:

   ```bash
   ngrok http 8090
   ```

2. Copy the `https://xxxx.ngrok-free.app` URL shown by ngrok. Open `Config.toml` in the sample root and update:

   ```toml
   webhookUrl = "https://xxxx.ngrok-free.app/"
   ```

3. Start the agent in a second terminal:

   ```bash
   cd <sample-root>
   bal run
   ```

   The listener starts on `port` (default `8090`) and registers `webhookUrl` as the bot's webhook. In VS Code you can also press **F5** to launch with the debugger.

4. Send `/help` to the bot from the manager's account and from the employee's account. Each reply includes that account's chat ID.

5. Set `managerChatId` in `Config.toml` to the manager's ID, then stop the agent and run `bal run` again.

6. Assign the sample ticket to the employee:

   ```bash
   psql -h localhost -U postgres -d approvals \
     -c "UPDATE tickets SET chat_id = '<employee-chat-id>' WHERE correlation_id = '6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d'"
   ```

---

### Trying it out

Once the agent is running, send these messages to the bot from the employee's account:

1. **Look up tickets.**

   ```
   What tickets do I have?
   ```

   The agent lists the employee's own tickets. Lookups don't need approval.

2. **Request a status change.**

   ```
   My VPN works now, please mark ticket 1 as resolved.
   ```

   The agent pauses, and the employee is told that the manager has been asked. The manager receives a message like this, with **Approve** and **Reject** buttons:

   ```
   🔔 Approval needed
   Requester: 123456789
   Ticket #1 6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d
   Subject: VPN access for new laptop
   Change status: open → resolved
   Reason (from the agent): VPN is working now
   Expires in 24 h.
   ```

   The agent can set a ticket to `resolved` or `in_progress`.

3. **Decide as the manager.**

   | Decision | Result |
   |----------|--------|
   | **Approve** | The agent updates the ticket, and the employee is told the new status |
   | **Reject** | The ticket is unchanged, and the employee is told the change was rejected |
   | No decision within `approvalTtlSeconds` | The ticket is unchanged. The request is closed as expired when the employee next sends a message or the manager presses a button. |

   Each request can be decided only once. Button presses with an invalid signature, or from anyone other than the manager, are refused and recorded.

4. **Check the audit trail.**

   ```bash
   psql -h localhost -U postgres -d approvals \
     -c "SELECT action, ticket_id, request_id, new_status, actor_chat_id, created_at FROM ticket_audit ORDER BY id"
   ```

   An approved change shows three rows: `requested`, `approve`, and `update`.
