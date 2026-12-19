# ReceiptEdit extension for Gemini CLI

Make invoices, quotes, receipts and EU e-invoices as PDF or PNG, and look up US sales tax, from [Gemini CLI](https://github.com/google-gemini/gemini-cli). The extension connects the free [ReceiptEdit MCP server](https://receiptedit.com/developers/mcp) at `https://receiptedit.com/api/mcp`.

It is free. No sign-in is needed.

## Install

```bash
gemini extensions install https://github.com/receiptedit/receiptedit-gemini-extension
```

During install you are asked for an API key. It is optional: press Enter to skip. Gemini CLI may then note that the setting is missing; the extension still works without it.

## What you can do

Ask Gemini in plain words, for example:

- "Make an invoice from Northwind Studio to Contoso for 3 hours of design at $85 with 8.25% tax."
- "What is the sales tax for ZIP code 98101?"
- "Make a thermal receipt for Elm Street Bakehouse: 2 sourdough loaves at $6.50 and a latte at $4.75, tax 8.25%."
- "Check this XRechnung file against the EN 16931 rules."

Tools from the server:

| Tool | What it does |
| --- | --- |
| `get_state_sales_tax` | 2026 sales tax data for one US state |
| `get_zip_sales_tax` | Combined sales tax rate for a US ZIP code from official state files |
| `calculate_sales_tax` | Tax and total for an amount by ZIP code, state or rate |
| `list_document_layouts` | Layouts, document types and label languages |
| `calculate_document_totals` | Subtotal, discounts, tax lines and total without making a file |
| `create_invoice` | Invoice, quote, estimate, proforma, credit note, purchase order or packing slip as PDF or PNG, plus Factur-X, ZUGFeRD, XRechnung and Peppol BIS e-invoices |
| `create_receipt` | Payment, donation or rent receipt as PDF or PNG |
| `validate_einvoice` | Checks e-invoice XML against the official EN 16931 rules |

Documents come in 11 label languages. Download links last 24 hours. Documents are for your own business: business names that match a brand from the ReceiptEdit template catalog are refused.

## Limits and the free key

| | Documents |
| --- | --- |
| No key | 5 a day |
| Free key | 300 a month |

Sales tax lookups and totals do not count toward these limits.

To use a key, create one for free at [receiptedit.com/account/developer](https://receiptedit.com/account/developer), then run:

```bash
gemini extensions config receiptedit
```

The key is stored in your system keychain and sent to the server as `Authorization: Bearer re_live_...`.

## Update or remove

```bash
gemini extensions update receiptedit
gemini extensions uninstall receiptedit
```

## Links

- MCP server docs: https://receiptedit.com/developers/mcp
- Developer docs: https://receiptedit.com/developers
- REST API (OpenAPI): https://receiptedit.com/api/v1/openapi.json
- Privacy policy: https://receiptedit.com/privacy-policy
- Terms: https://receiptedit.com/terms-and-conditions#api
- Contact: hello@receiptedit.com

## License

MIT
