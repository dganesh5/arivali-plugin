# Arivali Books

Find, price and order Arivali's Tamil Nadu school guides, practice books, question banks and exam books (Tamil and English medium) from a conversation with Claude or ChatGPT.

## Use it

- Ask "Set up Arivali" for a short guided start: pick your language (English, தமிழ் or Tanglish), tell it your standard or exam and medium, and see matching books and free samples.
- Ask "Show me the Arivali store" to browse every book in a visual store: filter by standard and medium, add books to a cart, see the total with discount and postage, and place the order.
- Or just ask, e.g. "10th maths guide price?", "free sample for 9th science" or "how much is postage for 3 books?".

Orders are paid with a UPI payment link that is shown in the conversation and also sent to the customer's WhatsApp. Books ship within 1–2 days of payment.

## Data

The plugin connects to Arivali's MCP server at `https://www.arivali.in/mcp/public`, with no sign-in. Searches and book questions send only the search words. Placing an order sends the customer's name, WhatsApp number and delivery address, which Arivali uses to fulfil the order and send order updates on WhatsApp. Arivali's privacy policy is at https://www.arivali.in/store/privacy and its terms at https://www.arivali.in/store/terms.

## What's inside

- `skills/arivali-shop`: how to search, quote and order, in the customer's language.
- `skills/arivali-setup`: the first-time setup flow.
- `.claude-plugin/plugin.json` and `.mcp.json`: the Claude manifest and connector.
- `plugin.json` and `mcp.json`: the ChatGPT manifest and connector (portable Agent Plugins format).

## Support

Contact Arivali at https://www.arivali.in/store/contact.
