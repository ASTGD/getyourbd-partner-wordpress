# GetYourBD Domain Registration — WordPress Plugin

Sell and manage Bangladesh domain registrations (`.bd`, `.com.bd`, `.net.bd`, `.org.bd`, and more) directly on your WordPress website using the official **GetYourBD Partner API** (operated by ASTGD, an authorized BTCL partner).

## What's in This Repository

| File | Purpose |
|---|---|
| [`PlugIn.zip`](PlugIn.zip) | The plugin package — download it and install it in WordPress |
| [`INSTRUCTIONS.md`](INSTRUCTIONS.md) | Full customer guide: how it works, requirements, installation, and setup steps |

## Quick Install

1. Download **`PlugIn.zip`** from this repository.
2. In your WordPress admin, go to **Plugins → Add New Plugin → Upload Plugin**.
3. Upload the zip, click **Install Now**, then **Activate Plugin**.
4. Open **GetYourBD Domains → Setup Wizard** and follow the guided setup.

## Requirements

- WordPress 5.8+ and PHP 7.4+
- WooCommerce 5.0+ with store currency set to **BDT**
- HTTPS on your live site
- A GetYourBD Partner account (API key + registered email/password)

## How It Works

Your visitors search for a domain on your site, complete checkout with their NID/KYC details, and pay through your WooCommerce gateways. Orders are submitted to GetYourBD automatically, and your customers manage their domains (status, expiry, nameservers) from **My Account → My Domains**. You control pricing, TLDs, and order processing from the WordPress admin.

## Links

- GetYourBD: [getyour.com.bd](https://getyour.com.bd/) — request Partner API access at [getyour.com.bd/partner](https://getyour.com.bd/partner)
- Partner API documentation: [getyour.com.bd/partner_api](https://getyour.com.bd/partner_api)
- Public API repository: [github.com/ASTGD/getyourbdpartnerapi](https://github.com/ASTGD/getyourbdpartnerapi)

## License

The plugin is licensed under GPLv2 or later.