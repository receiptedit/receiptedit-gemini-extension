# ReceiptEdit

This extension connects the free ReceiptEdit MCP server (https://receiptedit.com/api/mcp). Use its tools when the user wants an invoice, quote, receipt or other business document as a PDF or PNG, wants to look up US sales tax, or wants to check an EU e-invoice.

## Tools

- `get_state_sales_tax`: 2026 sales tax data for one US state.
- `get_zip_sales_tax`: combined sales tax rate for a US ZIP code from official state files.
- `calculate_sales_tax`: tax and total for an amount, by ZIP code, state or a known rate.
- `list_document_layouts`: the layouts, document types and label languages that can be used.
- `calculate_document_totals`: subtotal, discounts, tax lines and total without making a file. It does not use the daily allowance.
- `create_invoice`: invoice, quote, estimate, proforma invoice, credit note, purchase order or packing slip as PDF or PNG. Also makes EU e-invoices (Factur-X, ZUGFeRD, XRechnung, Peppol BIS).
- `create_receipt`: payment, donation or rent receipt as PDF or PNG, as an 80 mm till roll or a full page.
- `validate_einvoice`: checks e-invoice XML against the official EN 16931 rules.

## How to use them well

- Documents are for the user's own business. Business names that match a brand from the ReceiptEdit template catalog are refused, so do not fill in a well known brand name for the seller.
- When totals matter, run `calculate_document_totals` first and show the numbers before making the file.
- For US sales tax, prefer a ZIP code over a state, since state base rates leave out city and county tax.
- Download links last 24 hours. Give the user the link from the tool result.
- Without a key the server allows 5 documents a day. A free key from https://receiptedit.com/account/developer raises that to 300 a month. The user can add it with `gemini extensions config receiptedit`.

Docs: https://receiptedit.com/developers/mcp
