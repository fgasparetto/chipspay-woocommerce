=== Layer Crypto Checkout - Crypto Payments for WooCommerce ===
Contributors: l2crypto
Donate link: https://layercryptocheckout.com
Tags: woocommerce, cryptocurrency, ethereum, payments, web3
Requires at least: 5.8
Tested up to: 6.9
Requires PHP: 7.4
Stable tag: 1.5.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Accept ETH and USDC payments via MetaMask or WalletConnect on Layer 2 networks (Base, Optimism, Arbitrum) with low fees.

== Description ==

Layer Crypto Checkout enables WooCommerce stores to accept cryptocurrency payments through MetaMask or WalletConnect. Payments are processed on Layer 2 networks for minimal transaction fees.

= Key Features =

* **Multi-Network Support** - Accept payments on Ethereum, Base, Optimism, and Arbitrum
* **ETH & USDC Payments** - Customers can pay with native ETH or USDC stablecoin
* **Non-Custodial** - Payments go directly to your wallet. We never hold your funds
* **Low Fees** - Layer 2 networks offer transaction fees under $0.01
* **On-Chain Verification** - Every payment is verified on blockchain before order completion
* **Real-Time Conversion** - Automatic fiat to crypto conversion at checkout
* **Test Mode** - Test on testnets before going live with real payments

= How It Works =

1. Customer selects "Pay with Crypto" at checkout
2. Customer connects their MetaMask or WalletConnect wallet
3. Customer chooses network (Base, Optimism, Arbitrum, or Ethereum)
4. Customer chooses payment method (ETH or USDC)
5. Payment is sent directly to your wallet via smart contract
6. Order is completed after on-chain verification

= Supported Networks =

**Mainnets (Live Payments):**
* Ethereum Mainnet
* Base
* Optimism
* Arbitrum One

**Testnets (Testing):**
* Ethereum Sepolia
* Base Sepolia
* Optimism Sepolia
* Arbitrum Sepolia

= Security =

* **Immutable Smart Contract** - Contract code cannot be changed after deployment
* **Reentrancy Protection** - Built-in guard against reentrancy attacks (OpenZeppelin standard)
* **Replay Attack Protection** - Each payment is unique and cannot be reused
* **Open Source & Verified** - Contract source code is publicly verified on all block explorers

= Platform Fee =

A 1% platform fee is applied to each transaction to support ongoing development and maintenance.

== On-chain Data ==

Every payment is a public blockchain transaction. Since version 1.5.1 the order reference sent to the payment contract contains your store domain (for example "mystore.com") together with the order number, so payments can be matched to the store that generated them. No personal data of your customers is included. Like your merchant wallet address, this information is publicly visible on the blockchain.

== External Services ==

This plugin connects to the following external services:

= Coinbase API =
Primary source of ETH prices and fiat exchange rates (public endpoints, no account).
- Data sent: Currency code (EUR, USD, GBP, etc.)
- When: During checkout to calculate the crypto amount, and when the payment is verified
- Service: https://www.coinbase.com
- Terms: https://www.coinbase.com/legal/user_agreement
- Privacy: https://www.coinbase.com/legal/privacy

= Kraken API =
Fallback source of ETH prices for EUR, USD, GBP, CAD, JPY, CHF and AUD.
- Data sent: Currency pair (e.g. ETH/EUR)
- When: Only if Coinbase is unavailable
- Service: https://www.kraken.com
- Terms: https://www.kraken.com/legal
- Privacy: https://www.kraken.com/legal/privacy

= CoinGecko API =
Last fallback source of ETH prices.
- Data sent: Currency code
- When: Only if Coinbase and Kraken are unavailable
- Service: https://www.coingecko.com
- Terms: https://www.coingecko.com/en/terms
- Privacy: https://www.coingecko.com/en/privacy

= ExchangeRate-API and Open Exchange Rates (open.er-api.com) =
Fallback sources of fiat exchange rates for USDC payments.
- Data sent: Base currency code
- When: Only if Coinbase is unavailable, for non-USD currencies
- Service: https://www.exchangerate-api.com
- Terms: https://www.exchangerate-api.com/terms
- Privacy: https://www.exchangerate-api.com/terms

= Blockchain RPC Endpoints =
Used to verify on-chain transactions and read smart contract data.
- Data sent: Transaction hashes, smart contract read calls (no personal data)
- When: After payment submission to verify transaction on blockchain

The plugin uses the following public RPC providers:

**PublicNode** (Ethereum Sepolia Testnet)
- URL: ethereum-sepolia-rpc.publicnode.com
- Service: https://www.publicnode.com
- Terms: https://www.publicnode.com/terms
- Privacy: https://www.publicnode.com/privacy

**PublicNode** (Ethereum, Base and testnets, payment verification)
- URLs: ethereum-rpc.publicnode.com, base-rpc.publicnode.com, base-sepolia-rpc.publicnode.com, optimism-sepolia-rpc.publicnode.com, arbitrum-sepolia-rpc.publicnode.com
- Service: https://www.publicnode.com
- Terms: https://www.publicnode.com/terms
- Privacy: https://www.publicnode.com/privacy

**dRPC** (Ethereum Mainnet, fallback for payment verification)
- URL: eth.drpc.org
- Service: https://drpc.org
- Terms: https://drpc.org/terms-of-service
- Privacy: https://drpc.org/privacy-policy

**1RPC by Automata** (fallback for payment verification on all networks)
- URLs: 1rpc.io/eth, 1rpc.io/base, 1rpc.io/op, 1rpc.io/arb, 1rpc.io/sepolia
- Service: https://www.1rpc.io
- Terms: https://www.1rpc.io/terms-of-service
- Privacy: https://www.1rpc.io/privacy-policy

**Base Network** (Coinbase L2)
- URLs: mainnet.base.org, sepolia.base.org
- Service: https://base.org
- Terms: https://base.org/terms-of-service
- Privacy: https://base.org/privacy-policy

**Optimism Network**
- URLs: mainnet.optimism.io, sepolia.optimism.io
- Service: https://optimism.io
- Terms: https://optimism.io/terms
- Privacy: https://optimism.io/privacy

**Arbitrum Network**
- URLs: arb1.arbitrum.io, sepolia-rollup.arbitrum.io
- Service: https://arbitrum.io
- Terms: https://arbitrum.io/tos
- Privacy: https://arbitrum.io/privacy

= WalletConnect =
Optional wallet connection service for connecting crypto wallets.
- Data sent: Connection requests, transaction signing requests
- When: When customer chooses WalletConnect option
- Service: https://walletconnect.com
- Terms: https://walletconnect.com/terms
- Privacy: https://walletconnect.com/privacy

== Installation ==

1. Upload the plugin files to `/wp-content/plugins/layer-crypto-checkout/` or install through the WordPress plugins screen
2. Activate the plugin through the 'Plugins' screen in WordPress
3. Go to WooCommerce > Settings > Payments > Layer Crypto Checkout
4. Enter your Ethereum wallet address
5. Choose between Test Mode (testnets) or Live Mode (mainnets)
6. Enable the payment gateway

== Frequently Asked Questions ==

= What wallets are supported? =

MetaMask (browser extension) and any WalletConnect-compatible wallet including Trust Wallet, Rainbow, Coinbase Wallet, and 300+ other wallets.

= What currencies can I accept? =

You can accept ETH (native Ethereum) and USDC (stablecoin pegged to USD) on all supported networks.

= How do refunds work? =

Crypto refunds must be processed manually by sending funds back to the customer's wallet address, which is recorded in the order details.

= Is there a minimum order amount? =

There's no minimum from the plugin side, but very small orders may not be practical due to gas fees on mainnet. Layer 2 networks have very low fees.

= How is the exchange rate determined? =

Exchange rates are fetched from Coinbase (with Kraken and CoinGecko as fallbacks) with a configurable price margin (default 2%) to account for volatility during transaction confirmation.

= What happens if the transaction fails? =

If a blockchain transaction fails, the customer will see an error message and can retry the payment. No order is created until payment is verified on-chain.

= How can I get support? =

For technical support, feature requests, or bug reports, please email us at support@layercryptocheckout.com or visit https://layercryptocheckout.com

== Screenshots ==

1. Payment method selection at checkout
2. MetaMask connection and network selection
3. Admin settings page
4. Order details with transaction hash

== Changelog ==

= 1.5.4 =
* Block checkout: the payment can no longer start while a required checkout field is missing (e.g. the province): before, the customer could pay and then be stopped with no order
* Block checkout: the order is submitted automatically after the payment, with retries; if it cannot be submitted the customer is told to click "Place order"
* Block checkout: a payment already sent survives a page reload, so the order can still be placed without paying again; the browser warns before leaving the page in that state
* Block checkout: the browser wallet stays connected after a page reload
* Block checkout: switching quickly between ETH and USDC always shows (and charges) the amount of the selected token
* Settings: the merchant wallet address is also validated on the server

= 1.5.3 =
* Fixed: prices could not be shown when CoinGecko rate limited the store (HTTP 429) because the CryptoCompare fallback now requires an API key. New price sources: Coinbase, then Kraken, then CoinGecko; the last good price stays usable for 15 minutes
* Fixed: stores in currencies other than EUR, USD, GBP, CHF, CAD, AUD and JPY were quoted with the EUR price (wrong amount)
* Fixed: no more fixed 1.08 EUR/USD rate when exchange rate services are unavailable

= 1.5.2 =
* Security: the expected payment amount is now computed on the server from the order total (it was taken from the browser, and the check was skipped when missing)
* Security: only the networks of the store's mode are accepted (a live store accepted testnet payments)
* Security: USDC payments must use the official USDC contract of the network
* Security: only payment events emitted by the payment contract are accepted
* Security: disabled the unused legacy /lccp/v1/verify REST endpoint
* Fixed: Ethereum Mainnet payments could not be verified (eth.llamarpc.com and BlockPI public endpoints are down); new RPC endpoints with fallbacks on every network

= 1.5.1 =
* On-chain order reference now includes the store domain, so each payment on the public blockchain can be matched to the store that generated it (the payment contract is unchanged)
* Fixed "Multiple primary key defined" database error on every request
* Fixed fatal error when WooCommerce is not loaded

= 1.5.0 =
* Fixed network mismatch during checkout - wallet chain is now verified before and after transaction
* Improved checkout form validation - hidden shipping fields no longer block payment
* Improved form validation error messages - now shows which specific fields are missing
* Increased on-chain verification retry from 6s to 30s for better testnet and L2 compatibility

= 1.4.0 =
* Updated all code prefixes from 'lcc' (3 chars) to 'lccp' (4 chars) for WordPress plugin directory compliance
* Fixed REST API permission callbacks - endpoints now use __return_true for public checkout endpoints
* Documented all external RPC service providers in readme (PublicNode, LlamaNodes, Base, Optimism, Arbitrum)
* Removed unused nonce verification method from API class
* Renamed all class files, JavaScript, and CSS files to use new prefix

= 1.3.0 =
* Renamed plugin from LayerPay to Layer Crypto Checkout
* Updated all code prefixes and identifiers
* Improved WordPress plugin directory compliance
* Updated plugin slug to layer-crypto-checkout

= 1.2.0 =
* Fixed all output escaping for WordPress security standards
* Included WalletConnect library locally instead of CDN
* Documented all external services in readme

= 1.1.0 =
* Added WalletConnect support - customers can now connect with 300+ mobile wallets
* Improved wallet connection flow with AppKit modal
* Updated translations for all supported languages
* Better error handling for wallet connection issues

= 1.0.0 =
* Initial release
* Support for ETH and USDC payments
* Multi-network support (Ethereum, Base, Optimism, Arbitrum)
* On-chain payment verification
* Test mode with testnet support

== Upgrade Notice ==

= 1.5.4 =
More reliable block checkout: no payment without a complete order, payment kept across reloads, wallet stays connected.

= 1.5.3 =
Fixes missing or wrong crypto prices at checkout. Update recommended.

= 1.5.2 =
Important security update for payment verification, and fix for Ethereum Mainnet payments. Update as soon as possible.

= 1.5.1 =
Adds the store domain to the on-chain order reference and fixes two database and loading errors.

= 1.5.0 =
Fixes network mismatch issue during checkout and improves payment verification reliability.

= 1.4.0 =
Code prefix update for WordPress compliance. All functionality remains the same.

= 1.3.0 =
Plugin renamed from LayerPay to Layer Crypto Checkout. All functionality remains the same.

= 1.2.0 =
Security improvements and WalletConnect library bundled locally.

= 1.1.0 =
Added WalletConnect support for mobile wallet users. No configuration changes needed.

= 1.0.0 =
Initial release of Layer Crypto Checkout for WooCommerce.
