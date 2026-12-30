# AI Sales Assistant and Lead Capture

An n8n workflow that answers Instagram messages with AI, saves each customer as a lead in Odoo, and assigns complete leads to a salesperson.

**Built by:** Diana Mariel Hernández Reyes

**Tools:** n8n, ManyChat, OpenAI (gpt-4o-mini), Odoo CRM, Google Sheets, JavaScript, REST and JSON-RPC APIs

> This is a portfolio version. The prompt, credentials, company data and staff names have been replaced with placeholders such as `[AI AGENT PROMPT]` and `[ODOO API KEY]`. It shows the logic but will not run without real values.

## What it does

- Replies to customers through ManyChat, remembering the last 10 exchanges
- Picks out the customer's name, phone number, product of interest and intent
- Finds the customer in Odoo, then updates the lead or creates a new one
- Turns a lead into a sales opportunity once the name, phone and product are known
- Assigns each opportunity to the salesperson who has the fewest
- Logs the contact in Google Sheets

## How it works

```mermaid
flowchart TD
    A["ManyChat message arrives by webhook"] --> B["AI agent writes a reply and tags the customer's details"]
    B --> C["JavaScript separates the reply from the details"]
    C --> D["Search for the customer in Odoo"]
    D --> E{"New lead?"}
    E -->|Yes| F["Create lead"]
    E -->|No| G["Update lead"]
    F --> H{"Details complete and not yet converted?"}
    G --> H
    H -->|Yes| I["Choose the salesperson with the fewest opportunities"]
    I --> J["Convert to opportunity in Odoo"]
    J --> K["Log in Google Sheets"]
    H -->|No| K
    K --> L["Send the reply back to ManyChat"]
```

## Design choices

- **Hidden details line:** the AI ends each reply with a structured line containing the intent, name, phone and product. JavaScript removes it before the customer sees the message.
- **Code decides what gets saved:** new details replace old ones only when they are not empty, so a later message cannot erase a saved phone number.
- **No duplicate conversions:** a flag in Odoo marks leads that have already become opportunities.
- **Balanced assignment:** the workflow counts existing opportunities, including archived ones, before choosing a salesperson.
- **Keeps going after most Odoo errors:** the login, search, create, update and convert steps are set to continue if a request fails.

## Set it up

1. Import `AI_Sales_Assistant_n8n_Portfolio.json` into n8n.
2. Connect your OpenAI and Google Sheets accounts.
3. Replace every placeholder in square brackets.
4. Add these custom fields to `crm.lead` in Odoo: `x_manychat_id`, `x_modelo_interes`, `x_converted` and `x_vendedor`.
5. Write a prompt that ends every reply with this line:

   ```text
   INTENT:[ventas|soporte|lead] | NAME:[name or N/A] | PHONE:[phone or N/A] | MODEL:[product or N/A]
   ```

6. In ManyChat, send a POST request to the webhook with `message`, `user_id`, `username`, `first_name` and `last_name`.
7. Test with sample messages before turning it on.

Some node names and fields are in Spanish because the workflow was built for a Spanish-speaking market.

## Possible improvements

- Move the Odoo key from the configuration node to n8n credentials
- Send support requests down their own path; all intents currently get their reply the same way
- Alert the team when an Odoo request fails
