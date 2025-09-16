<img width="1200" alt="Invoice" src="https://github.com/maaslalani/nap/assets/42545625/16dae9d9-390c-49b6-aedd-3f882b17f57b">

# Enhanced Invoice Generator

A professional invoice generator with fixed-fee pricing support, bullet-point formatting, and clean typography - perfect for freelancers and consultants.

**Enhanced from the original [maaslalani/invoice](https://github.com/maaslalani/invoice) with professional consulting features.**

## ✨ Key Enhancements

- 🎯 **Fixed-Fee Layout**: Clean two-column design (Description | Amount) without confusing quantity/rate columns
- 📝 **Smart Bullet Parsing**: Automatically converts comma-separated features into professional bullet points
- 💰 **Currency Formatting**: Proper comma formatting for large amounts ($20,000.00)
- 🎨 **Typography Hierarchy**: Bold headers, subtle descriptions, prominent amounts
- 📋 **Complete Business Info**: Full address and contact details for payment processing
- ⚡ **Simple Wrapper**: One command to generate professional invoices

## Quick Start

```bash
# Set up your company info
export INVOICE_COMPANY_NAME="Your Company"
export INVOICE_COMPANY_ADDRESS="123 Main St\\nCity, State ZIP"
export INVOICE_COMPANY_EMAIL="billing@yourcompany.com"
export INVOICE_TAX_RATE="0.08"

# Generate a professional invoice
./invoice-gen "Client Name" "Project Name - Feature one, feature two, feature three" 15000
```

This creates a clean invoice with:
- **Project Name** as a bold header
- **Features** as formatted bullet points
- **Professional layout** optimized for consulting work

Generate invoices from the command line.

## Command Line Interface

```bash
invoice generate --from "Dream, Inc." --to "Imagine, Inc." \
    --item "Rubber Duck" --quantity 2 --rate 25 \
    --tax 0.13 --discount 0.15 \
    --note "For debugging purposes."
```

<img src="https://vhs.charm.sh/vhs-66CMd4UQuXkuxX9djHUnGX.gif" width="600" />

View the generated PDF at `invoice.pdf`, you can customize the output location
with `--output`.

```bash
open invoice.pdf
```

<img width="574" alt="Example invoice" src="https://github.com/maaslalani/nap/assets/42545625/13153de2-dfa1-41e6-a18e-4d3a5cea5b74">

### Environment

Save repeated information with environment variables:

```bash
export INVOICE_LOGO=/path/to/image.png
export INVOICE_FROM="Dream, Inc."
export INVOICE_TO="Imagine, Inc."
export INVOICE_TAX=0.13
export INVOICE_RATE=25
```

Generate new invoice:

```bash
invoice generate \
    --item "Yellow Rubber Duck" --quantity 5 \
    --item "Special Edition Plaid Rubber Duck" --quantity 1 \
    --note "For debugging purposes." \
    --output duck-invoice.pdf
```

### Configuration File

Or, save repeated information with JSON / YAML:

```json
{
    "logo": "/path/to/image.png",
    "from": "Dream, Inc.",
    "to": "Imagine, Inc.",
    "tax": 0.13,
    "items": ["Yellow Rubber Duck", "Special Edition Plaid Rubber Duck"],
    "quantities": [5, 1],
    "rates": [25, 25],
}
```

Generate new invoice by importing the configuration file:

```bash
invoice generate --import path/to/data.json \
    --output duck-invoice.pdf
```

### Custom Templates

If you would like a custom invoice template for your business or company, please
reach out via:

* [Email](mailto:maas@lalani.dev)
* [Twitter](https://twitter.com/maaslalani)

## Installation

<!--

Use a package manager:

```bash
# macOS
brew install invoice

# Arch
yay -S invoice

# Nix
nix-env -iA nixpkgs.invoice
```

-->

Install with Go:

```sh
go install github.com/maaslalani/invoice@main
```

Or download a binary from the [releases](https://github.com/maaslalani/invoice/releases).

## License

[MIT](https://github.com/maaslalani/invoice/blob/master/LICENSE)

## Feedback

I'd love to hear your feedback on improving `invoice`.

Feel free to reach out via:
* [Email](mailto:maas@lalani.dev)
* [Twitter](https://twitter.com/maaslalani)
* [GitHub issues](https://github.com/maaslalani/invoice/issues/new)

---

<sub><sub>z</sub></sub><sub>z</sub>z
