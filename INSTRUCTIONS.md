# GetYourBD Domain Registration — Customer Instructions

This folder contains everything a customer needs to sell and manage Bangladesh domain registrations on their own WordPress website.

## What Is This?

**GetYourBD Domain Registration** is a WordPress + WooCommerce plugin that connects your website to the official **GetYourBD Partner API** (operated by ASTGD, an authorized BTCL partner). Your visitors can search and register `.bd` domain names (`.com.bd`, `.bd`, `.net.bd`, `.org.bd`, and more) directly on your site, and you manage all orders, pricing, and domains from your WordPress admin.

## How It Works

1. **Your customer searches a domain** on the search page you publish (shortcode or Gutenberg block).
2. **They pick an available extension** (`.com.bd`, `.bd`, etc.) and a registration term of 1–10 years, then add it to the cart.
3. **At checkout** they provide their NID full name, National ID number (10/13/17 digits), Bangladesh phone number (`+880XXXXXXXXXX`), and upload their NID/registration documents (JPG, PNG, or PDF).
4. **They pay** through your WooCommerce payment gateways (Cash on Delivery is not available for domain orders).
5. **The order is submitted** automatically (or manually by you) to GetYourBD, which creates the domain order and an unpaid invoice.
6. **You settle the invoice** in your GetYourBD Partner Portal, then click **Confirm Settle** in WordPress.
7. **Your customer manages the domain** from *My Account → My Domains* — status, expiry dates, and nameserver (NS1/NS2/NS3) updates once the domain is active.

## What You Need Before Installing

- WordPress 5.8 or higher
- PHP 7.4 or higher (with `openssl`, `curl`, and `fileinfo` extensions)
- WooCommerce 5.0 or higher, with store currency set to **BDT**
- HTTPS enabled on your live site
- A GetYourBD Partner account with API access:
  - **Partner API Key** (for domain availability checks)
  - **Registered Partner Email** and **Partner Password** (for orders and nameserver updates)

You can request Partner API access at [getyour.com.bd](https://getyour.com.bd/) or [getyour.com.bd/partner](https://getyour.com.bd/partner).

## Installation Steps

1. Download the plugin package **`PlugIn.zip`** from this folder.
2. In your WordPress admin, go to **Plugins → Add New Plugin → Upload Plugin**.
3. Choose `PlugIn.zip`, click **Install Now**, then **Activate Plugin**.
4. Open **GetYourBD Domains → Setup Wizard** and complete the guided setup (10 steps).

## Setup After Activation

1. **API Connection:** Enter your **Partner API Key**, **Registered Email**, and **Partner Password**, then click **Test Connection** to verify.
2. **Domain Pricing:** Review the official first-year and renewal prices and set your custom selling prices (15% VAT is fixed and added automatically).
3. **Extensions:** Enable the Bangladesh TLDs you want to sell.
4. **Registration Defaults:** Set your default nameservers (NS1, NS2, optional NS3) and KYC upload rules.
5. **Publish the search page:** Create a page and add the shortcode `[getyourbd_domain_search]`, or use the **GetYourBD Domain Search** Gutenberg block.

## Updating the Plugin

Upload a newer `PlugIn.zip` via **Plugins → Add New Plugin → Upload Plugin → Replace current with uploaded**. Your saved API credentials, custom prices, and historical orders are preserved automatically.

## Where to Get Help

- In-admin guide: **GetYourBD Domains → Documentation** (searchable Partner User Guide)
- Partner API documentation: [getyour.com.bd/partner_api](https://getyour.com.bd/partner_api)
- Public API repository: [github.com/ASTGD/getyourbdpartnerapi](https://github.com/ASTGD/getyourbdpartnerapi)
- Partner support: [getyour.com.bd](https://getyour.com.bd/)