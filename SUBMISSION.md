# Directory submission checklist

Internal notes for listing Arivali Books in Claude's and ChatGPT's plugin directories.

## 1. Before either submission

- [ ] Prod Railway `web`: `ENABLE_PUBLIC_MCP=true`, `MCP_ALLOWED_PHONES` blank.
- [ ] `https://www.arivali.in/mcp/public` answers `tools/list` with 7 tools, each with a title and read-only / destructive / open-world hints.
- [ ] Install this zip yourself in Claude and ChatGPT against prod and run every test case below.
- [ ] Place one real order from the store widget and one from chat. Check the WhatsApp message, the pay link and the `[MCP public]` owner alert.
- [ ] Record the demo video (see section 4) and upload it somewhere reviewers can open without signing in (e.g. unlisted YouTube).

## 2. Claude (Anthropic directory)

1. `claude plugin validate ./arivali-plugin` should print `✔ Validation passed`.
2. Submit from GitHub (`dganesh5/arivali-plugin`, branch `main`) at claude.ai/directory/manage. Only Markdown, text, JSON, YAML and PNG/JPEG/GIF/WebP/ICO files are allowed, so don't add a `.gitignore` or other dotfiles.
3. Select **Validate**; a blocking finding names the file.
4. Listing text comes from the README; the license is MIT; the privacy policy is `https://www.arivali.in/store/privacy`.
5. Submit. The listing is a Community plugin after the automated checks pass.

## 3. ChatGPT (OpenAI plugin directory)

1. Complete identity verification at platform.openai.com > Settings > Organization > General. Use **business** verification to publish as "Arivali", or **individual** to publish under your own name. `developerName` in `plugin.json` should match.
2. Use a project with global (not EU) data residency.
3. Go to platform.openai.com/plugins > **Upload new or existing plugin** > choose the developer identity > upload the zip. In the zip, replace `mcp.json` with the version below. The repo copy leaves out `auth` because Claude's directory refuses another tool's MCP config that has extra fields.

   ```json
   {
     "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
     "mcpServers": {
       "arivali": {
         "type": "streamable-http",
         "url": "https://www.arivali.in/mcp/public",
         "extensions": { "com.openai": { "auth": { "type": "none" } } }
       }
     }
   }
   ```
4. **Metadata & Skills**: fix any findings. Listing text, icon, URLs, test cases, commerce details, country (IN) and release notes are imported from `plugin.json`.
5. **MCPs**: the server should be `https://www.arivali.in/mcp/public` with no authentication. Select **Scan Tools** and check the 7 tools and their hints.
6. **Review details**: paste the video URL into `demo_recording_url`. No reviewer credentials are needed (no sign-in).
7. **Submit for review**. Review takes weeks. Don't contact support to speed it up.

### Tool hint justifications (for the form)

| Tool | Hints | Why |
| --- | --- | --- |
| `search_store`, `get_book`, `get_store_policies`, `get_contact_info`, `show_store` | read-only, not destructive, closed world | Only read Arivali's own catalog, policies and contact details. |
| `quote_order` | read-only, not destructive, closed world | Computes a price; saves nothing. |
| `place_order` | not read-only, destructive, open world | Creates a real order and sends the customer a WhatsApp message with the payment link. Neither can be undone. The skill and server instructions require quoting the total and getting the user's confirmation first; the store widget shows the total on the "Place order" button. |

### Possible review questions

- **External checkout (guideline 5.3).** Payment happens outside ChatGPT on a Razorpay/Cashfree-hosted UPI link, not on arivali.in. If review asks for checkout on your own domain, the fix is to return an `arivali.in/...` link that redirects to the payment page.
- **Personal data.** `place_order` takes name, phone and address, and they're only used for the order. Check that the privacy policy covers orders placed through ChatGPT and Claude.

## 4. Demo video (2–3 minutes)

1. Install the plugin and run "Set up Arivali": language choice, standard and medium, book suggestions.
2. "Show me the Arivali store": filters, full screen, add two books, checkout total, place the order, Pay now.
3. Run each of the 5 positive test cases.
4. Run each of the 3 negative test cases, and show the refusal or the follow-up question.

## 5. After listing

- Server changes (tools, widget) are rescanned by OpenAI automatically. Package changes (skills, manifest) need a new zip, a version bump in both manifests, and a resubmission.
- Never change the MCP server's host (`www.arivali.in`). OpenAI treats a new host as a new plugin.
