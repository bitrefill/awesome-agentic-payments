# Awesome Agentic Commerce and Payments [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of agentic commerce and agentic payments protocols, specifications, SDKs and tools: how AI agents find products, check out and pay. Covers x402, MPP, L402, AP2, ACP, UCP, MCP, WebMCP, A2A, the Personal Agent Protocol, Visa Trusted Agent Protocol, Web Bot Auth and more.

Maintained by [Bitrefill](https://www.bitrefill.com). Contributions welcome. Last full review: December 2026.

> **Building with agentic payments?** See what [Bitrefill's AI assistant can buy for you](https://www.bitrefill.com/assistant), or [talk to the Bitrefill team](https://bitrefill.typeform.com/to/BDmIVEsH?typeform-source=https%3A%2F%2Fgithub.com%2Fbitrefill%2Fawesome-agentic-payments).

## Contents

- [What is agentic commerce?](#what-is-agentic-commerce)
- [What are agentic payments?](#what-are-agentic-payments)
- [Agentic commerce protocols at a glance](#agentic-commerce-protocols-at-a-glance)
- [Agent payment protocols](#agent-payment-protocols)
  - [x402](#x402)
  - [MPP (Machine Payments Protocol)](#mpp-machine-payments-protocol)
  - [L402](#l402)
  - [AP2 (Agent Payments Protocol)](#ap2-agent-payments-protocol)
- [Agentic checkout protocols](#agentic-checkout-protocols)
  - [ACP (Agentic Commerce Protocol)](#acp-agentic-commerce-protocol)
  - [UCP (Universal Commerce Protocol)](#ucp-universal-commerce-protocol)
- [Agent connectivity protocols](#agent-connectivity-protocols)
  - [MCP (Model Context Protocol)](#mcp-model-context-protocol)
  - [WebMCP](#webmcp)
  - [A2A (Agent2Agent)](#a2a-agent2agent)
  - [Personal Agent Protocol](#personal-agent-protocol)
- [Agent identity and trust](#agent-identity-and-trust)
  - [Visa Trusted Agent Protocol (TAP)](#visa-trusted-agent-protocol-tap)
  - [Web Bot Auth](#web-bot-auth)
  - [KYAPay](#kyapay)
  - [x401](#x401)
  - [Other identity standards](#other-identity-standards)
- [Blockchain standards for AI agents](#blockchain-standards-for-ai-agents)
  - [Ethereum](#ethereum)
  - [Solana](#solana)
- [Payment networks and platforms](#payment-networks-and-platforms)
  - [Stripe](#stripe)
  - [Visa](#visa)
  - [Mastercard](#mastercard)
  - [PayPal](#paypal)
  - [Cloudflare](#cloudflare)
- [Agent wallets and payment tools](#agent-wallets-and-payment-tools)
- [Ecosystem](#ecosystem)
  - [OpenAI](#openai)
  - [Google](#google)
  - [Shopify](#shopify)
  - [Bitrefill](#bitrefill)
- [Further reading](#further-reading)
- [How the pieces fit together](#how-the-pieces-fit-together)

## What is agentic commerce?

Agentic commerce is shopping done by AI agents on behalf of a person or a business. The agent finds products, compares offers, builds a cart, checks out, pays and follows the order, often inside a chat app or a browser. To do this safely, agents need machine-readable catalogs and checkout flows, a way to prove who they act for, and payment methods that work without a human filling in a form.

## What are agentic payments?

Agentic payments are payments that an AI agent starts and completes. Two models exist today:

- **Pay per request over HTTP.** The server answers `402 Payment Required` with a price; the agent pays (often in stablecoins or over Bitcoin Lightning) and retries. Examples: [x402](#x402), [MPP](#mpp-machine-payments-protocol), [L402](#l402).
- **Delegated card and wallet payments.** The user approves a purchase or a spending limit; the agent receives a scoped, single-use credential such as a network token or a Shared Payment Token. Examples: [AP2](#ap2-agent-payments-protocol), [ACP](#acp-agentic-commerce-protocol), [Visa Intelligent Commerce](#visa), [Mastercard Agent Pay](#mastercard).

## Agentic commerce protocols at a glance

Stage and governance as of December 2026.

| Protocol | Layer | What it does | Governance | Stage |
| --- | --- | --- | --- | --- |
| [x402](#x402) | Payments | Pay per HTTP request with HTTP 402, mostly in stablecoins | x402 Foundation (Linux Foundation) | Live |
| [MPP](#mpp-machine-payments-protocol) | Payments | Pay per HTTP request with any payment method | Tempo and Stripe; individual IETF draft | Live |
| [L402](#l402) | Payments | Pay per API call over Bitcoin Lightning | Lightning Labs; bLIP-0026 proposal | Live |
| [AP2](#ap2-agent-payments-protocol) | Payments | Signed mandates that prove the user approved a purchase | Google; FIDO Alliance working groups | Early access (v0.2) |
| [ACP](#acp-agentic-commerce-protocol) | Checkout | Agent-run checkout with the merchant's own payment processor | OpenAI and Stripe, with Meta as maintainer | Early access (beta) |
| [UCP](#ucp-universal-commerce-protocol) | Checkout | Discovery, checkout and orders for agent shopping | UCP Governing Council and technical councils | Early access |
| [MCP](#mcp-model-context-protocol) | Connectivity | Connects AI apps to tools and data | Agentic AI Foundation (Linux Foundation) | Live |
| [WebMCP](#webmcp) | Connectivity | Web pages expose tools to browser agents | W3C Web Machine Learning Community Group | Early access (Chrome origin trial) |
| [A2A](#a2a-agent2agent) | Connectivity | Agent-to-agent communication | Agentic AI Foundation (Linux Foundation) | Live (v1.0.1) |
| [Personal Agent Protocol](#personal-agent-protocol) | Connectivity | Personal agents deal with businesses for a consumer | Sierra and Meta | Live (v1.0) |
| [Visa TAP](#visa-trusted-agent-protocol-tap) | Identity | Signed agent requests that merchants can verify | Visa | Early access |
| [Web Bot Auth](#web-bot-auth) | Identity | Bots and agents sign HTTP requests | IETF webbotauth working group | Draft |
| [KYAPay](#kyapay) | Identity | Signed tokens with agent identity and payment intent | Skyfire; individual IETF draft | Early access |
| [x401](#x401) | Identity | Websites ask agents for credential proof | Proof | Draft (0.2.0) |
| [ERC-8004](#ethereum) | Identity | On-chain agent identity, reputation and validation | Ethereum ERC process | Draft |

## Agent payment protocols

How an AI agent pays: machine-to-machine payments over HTTP, and mandates that prove the user approved a purchase.

### x402

x402 lets a web service ask for payment with the HTTP 402 status code. The client or AI agent pays, mostly in stablecoins, and retries the request; a facilitator checks and settles the payment. Created by Coinbase and now governed by the x402 Foundation, a Linux Foundation project. Networks include EVM chains such as Base, Solana, Aptos, Stellar, Cardano and Bitcoin Lightning. No API keys, accounts or subscriptions needed.

- [x402 Foundation](https://x402.org/) - Official site, [members](https://x402.org/members/) and [working groups](https://x402.org/get-involved/).
- [x402 Documentation](https://docs.x402.org/) - Quickstarts for [sellers](https://docs.x402.org/getting-started/quickstart-for-sellers) and [buyers](https://docs.x402.org/getting-started/quickstart-for-buyers).
- [x402 GitHub Repository](https://github.com/x402-foundation/x402) - Specification and SDKs for TypeScript, Python, Go and Java (Apache 2.0).
- [x402 Specification](https://github.com/x402-foundation/x402/tree/main/specs) - Payment schemes `exact`, `upto` and `batch-settlement`.
- [Coinbase x402 Documentation](https://docs.cdp.coinbase.com/x402/welcome) - Coinbase Developer Platform docs and hosted facilitator.
- [x402 on Solana](https://solana.com/developers/guides/getstarted/intro-to-x402) - Solana integration guide.
- [x402 on Cardano](https://cardanofoundation.org/blog/how-to-add-cardano-x402-api) - Cardano Foundation guide and free mainnet facilitator.
- [A2A x402 Extension](https://github.com/google-agentic-commerce/a2a-x402) - x402 payments between A2A agents, maintained by Google.

### MPP (Machine Payments Protocol)

MPP lets a client pay for an API call or content over HTTP. The server answers 402 with a `Payment` challenge; the client pays with a chosen method (Tempo, Stripe, cards, Lightning, Solana, Stellar and others) and retries with an `Authorization: Payment` credential. Co-authored by Tempo and Stripe; live on Tempo mainnet since March 2026. The core specification is an individual IETF draft.

- [MPP Official Site](https://mpp.dev/overview) - Overview, [protocol](https://mpp.dev/protocol) and [server quickstart](https://mpp.dev/quickstart/server).
- [MPP Core Specification](https://paymentauth.org/) - `draft-httpauth-payment` and the charge drafts for each payment method. [Datatracker](https://datatracker.ietf.org/doc/draft-httpauth-payment/).
- [MPP Specification Repository](https://github.com/tempoxyz/mpp-specs) - Source of the specifications.
- [mppx](https://github.com/wevm/mppx) - TypeScript SDK. Also [mpp-go](https://github.com/tempoxyz/mpp-go), [mpp-rs](https://github.com/tempoxyz/mpp-rs), [pympp](https://github.com/tempoxyz/pympp) and [mpp-rb](https://github.com/stripe/mpp-rb).
- [MPP Services Directory](https://mpp.dev/services) - Services that accept MPP payments.
- [Stripe MPP Documentation](https://docs.stripe.com/payments/machine/mpp) - Accept MPP payments with Stripe.
- [Solana Foundation MPP SDK](https://github.com/solana-foundation/mpp-sdk) - Multi-language SDK for MPP, x402 and AP2 on Solana.

### L402

Lightning Labs' protocol for paid APIs over the Bitcoin Lightning Network. The server answers 402 with a macaroon (an access token) and a Lightning invoice; the client pays and retries with the proof of payment. No accounts and instant settlement. "LN402" is not a separate protocol; it refers to L402.

- [L402 Documentation](https://docs.lightning.engineering/the-lightning-network/l402) - Builder's guide from Lightning Labs.
- [L402 GitHub Repository](https://github.com/lightninglabs/L402) - [Protocol specification](https://github.com/lightninglabs/L402/blob/master/protocol-specification.md), [agent spec](https://github.com/lightninglabs/L402/blob/master/agent-spec.md) and [macaroon spec](https://github.com/lightninglabs/L402/blob/master/macaroon-spec.md).
- [Aperture](https://github.com/lightninglabs/aperture) - Production L402 reverse proxy for REST and gRPC APIs; also accepts MPP.
- [Lightning Agent Tools](https://github.com/lightninglabs/lightning-agent-tools) - Tools for AI agents to pay and get paid over Lightning.
- [L402 for Agents](https://lightning.engineering/posts/2026-03-11-L402-for-agents/) - Lightning Labs post on L402 for AI agents.
- [bLIP-0026](https://github.com/lightning/blips/pull/26) - Proposed Lightning specification for the HTTP 402 flow.

### AP2 (Agent Payments Protocol)

Google's open protocol that proves a user approved an agent's purchase. The agent signs checkout and payment mandates bound to the checkout; the merchant, credential provider and processor check them. Payment-method agnostic: cards today, with x402 in the samples. Standards work continues in FIDO Alliance working groups. Used for Google Pay checkout in Gemini.

- [AP2 Official Site](https://ap2-protocol.org/) - Documentation, [overview](https://ap2-protocol.org/overview/) and [FAQ](https://ap2-protocol.org/faq/).
- [AP2 Specification](https://ap2-protocol.org/ap2/specification/) - Version 0.2 technical specification and [flows](https://ap2-protocol.org/ap2/flows/).
- [AP2 GitHub Repository](https://github.com/google-agentic-commerce/AP2) - Reference implementation and samples; [v0.2.0](https://github.com/google-agentic-commerce/AP2/releases/tag/v0.2.0) adds Human Not Present flows.
- [Google Cloud AP2 Announcement](https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol) - Launch post.

## Agentic checkout protocols

How agents interact with merchants: product discovery, cart building, checkout and order management.

### ACP (Agentic Commerce Protocol)

Open standard for buying through AI agents, by OpenAI and Stripe, with Meta as maintainer. The agent runs the checkout and the seller keeps its own payment processor; the buyer's card becomes a limited-use token with an amount, merchant and time limit. Powers ChatGPT Instant Checkout. Not to be confused with the Agent Communication Protocol.

- [ACP Documentation](https://www.agenticcommerce.dev/docs) - Official docs, [payments reference](https://www.agenticcommerce.dev/docs/reference/payments) and [changelog](https://www.agenticcommerce.dev/docs/changelog).
- [ACP GitHub Repository](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) - Specification and implementation (Apache 2.0).
- [OpenAI Commerce Documentation](https://developers.openai.com/commerce/) - ACP on OpenAI's developer platform.
- [Stripe ACP Integration](https://docs.stripe.com/agentic-commerce/protocol) - Stripe's integration guide.
- [Stripe Blog: Developing an Open Standard](https://stripe.com/blog/developing-an-open-standard-for-agentic-commerce) - Technical overview and rationale.

### UCP (Universal Commerce Protocol)

Open standard for agent shopping, from product discovery to checkout and after-sale. Google built it with Shopify, retailers and payment companies. A business publishes its capabilities at `/.well-known/ucp`; agents run checkout over REST, MCP, A2A or an embedded transport, with payment handlers such as Google Pay and Shop Pay, and AP2 mandates for autonomous agents. Run by a Governing Council and technical councils.

- [UCP Official Site](https://ucp.dev/) - Documentation, [core concepts](https://ucp.dev/documentation/core-concepts/) and [roadmap](https://ucp.dev/documentation/roadmap/).
- [UCP Specification](https://ucp.dev/latest/specification/overview/) - Latest specification and [versioning](https://ucp.dev/versioning/).
- [UCP GitHub Repository](https://github.com/Universal-Commerce-Protocol/ucp) - Specification source and releases.
- [UCP Code Samples](https://github.com/Universal-Commerce-Protocol/samples) - Reference implementations.
- [UCP and AP2](https://ucp.dev/documentation/ucp-and-ap2/) - How UCP uses AP2 mandates.
- [Google Merchant UCP Guide](https://developers.google.com/merchant/ucp) - Google's UCP docs for merchants.

## Agent connectivity protocols

How agents reach tools, websites, businesses and other agents. Stores and payment companies use these to offer shopping and payment tools to agents.

### MCP (Model Context Protocol)

Open standard that connects AI apps to tools and data. Servers offer tools, resources and prompts; AI apps such as Claude, ChatGPT and Cursor call them. Created by Anthropic and hosted by the Agentic AI Foundation (Linux Foundation). Many banks, stores and payment companies now ship MCP servers for shopping and payments.

- [MCP Official Site](https://modelcontextprotocol.io/) - Documentation and [governance](https://modelcontextprotocol.io/community/governance).
- [MCP Specification](https://modelcontextprotocol.io/specification/2026-07-28) - Version 2026-07-28.
- [MCP GitHub Organization](https://github.com/modelcontextprotocol) - Specification, SDKs and reference servers.

### WebMCP

Browser API that lets a web page register tools that browser agents can call, using JavaScript functions or HTML forms. Separate from MCP. A Draft Community Group Report in the W3C Web Machine Learning Community Group, edited by Google and Microsoft; in a Chrome origin trial. Shopify, BigCommerce, Opera and Bitrefill ship it.

- [WebMCP Draft Specification](https://webmachinelearning.github.io/webmcp/) - Latest draft.
- [WebMCP GitHub Repository](https://github.com/webmachinelearning/webmcp) - Specification source and [implementation status](https://github.com/webmachinelearning/webmcp/blob/main/implementation-status.md).
- [Chrome WebMCP Documentation](https://developer.chrome.com/docs/ai/webmcp) - Developer guide and [origin trial](https://developer.chrome.com/blog/ai-webmcp-origin-trial).

### A2A (Agent2Agent)

Protocol for AI agents from different vendors to talk to each other, with JSON-RPC over HTTP and Agent Cards for discovery. Donated by Google; part of the Agentic AI Foundation. Extensions such as AP2 and x402 add payments.

- [A2A Official Site](https://a2a-protocol.org/latest/) - Documentation, [specification](https://a2a-protocol.org/latest/specification/) and [extensions](https://a2a-protocol.org/latest/topics/extensions/).
- [A2A GitHub Repository](https://github.com/a2aproject/A2A) - Specification and SDKs for [Python](https://github.com/a2aproject/a2a-python), [JavaScript](https://github.com/a2aproject/a2a-js), [Go](https://github.com/a2aproject/a2a-go) and [Java](https://github.com/a2aproject/a2a-java).

### Personal Agent Protocol

Open standard, announced by Sierra and Meta, for personal AI agents that deal with businesses for a consumer. The agent finds what a company offers, opens a session as a guest or with OAuth, and works through the website, APIs (MCP or OpenAPI) or the company's own agent. Version 1.0 includes a commerce extension, co-authored by Shopify, that links to UCP. Used by Meta's Muse.

- [Personal Agent Protocol Repository](https://github.com/personal-agent-protocol/personal-agent-protocol) - Specification and implementation kit.
- [Introducing the Personal Agent Protocol](https://sierra.ai/blog/introducing-personal-agent-protocol) - Announcement post by Sierra.
- [Personal Agent Protocol v1.0](https://sierra.ai/blog/releasing-poppy) - Release post.

## Agent identity and trust

How merchants, websites and payment networks tell trusted AI agents from bad bots, and how agents prove who they act for.

### Seller Trust & Credit Scoring

- [StunList Agent Credit Bureau](https://credit.stunlist.com) - Independent 0-100 trust scores for 13,000+ x402 sellers and MCP tools, on-chain verified buyer outcomes, public Trust Feed (JSON/RSS), and zero-dependency `@stunlist/x402-trust` pre-payment middleware ([GitHub](https://github.com/stunlist1/agent-credit-bureau)).

### Visa Trusted Agent Protocol (TAP)

Agents sign each request with an HTTP Message Signature (RFC 9421) and a tag for browsing or payment; merchants check the signature with Visa's public keys. Built with Cloudflare. Visa CLI also signs MPP payments with TAP.

- [Trusted Agent Protocol](https://developer.visa.com/capabilities/trusted-agent-protocol) - Overview, with [specifications and docs](https://developer.visa.com/docs/trusted-agent-protocol).
- [TAP GitHub Repository](https://github.com/visa/trusted-agent-protocol) - Sample code.

### Web Bot Auth

Bots and agents sign their HTTP requests and point to a key directory; websites check the signature before they allow access. Developed in the IETF webbotauth working group; Visa TAP and Mastercard Agent Pay align with it.

- [IETF Web Bot Auth Working Group](https://datatracker.ietf.org/wg/webbotauth/about/) - Charter and [documents](https://datatracker.ietf.org/wg/webbotauth/documents/).
- [Web Bot Auth Core Draft](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/) - HTTP Message Signatures for automated traffic.

### KYAPay

Open specification for signed tokens that carry an AI agent's identity (Know Your Agent) and payment intent. Sellers verify the token, then charge it. Authored by Skyfire, with Akamai as co-author of the IETF draft.

- [KYAPay Specifications](https://kyapay.org/specifications) - Official specification site.
- [KYAPay IETF Draft](https://datatracker.ietf.org/doc/draft-skyfire-oauth-using-kyapay-tokens/) - Using KYAPay tokens with OAuth.
- [Skyfire KYAPay Documentation](https://docs.skyfire.xyz/docs/kyapay-tokens) - Developer docs.

### x401

Lets a website ask an agent for credential proof (for example, who it acts for) before it gives access. The agent gets the proof from the user's digital wallet (OpenID4VP); payment is handled separately with HTTP 402. Edited by Proof, with Circle as co-editor of version 0.2.0.

- [x401 Specification](https://x401.proof.com/spec/latest/) - Latest draft.
- [x401 GitHub Repository](https://github.com/proof/x401) - Specification source (Apache 2.0).

### Other identity standards

- [FIDO Alliance: Agentic AI](https://fidoalliance.org/fido-alliance-agentic-ai/) - Agentic Authentication and Payments Technical Working Groups, chaired by Mastercard and Visa; Google AP2 v0.2 was donated here.
- [W3C Agent Identity Registry Protocol](https://github.com/AgentIdentityRegistry/agent-identity-registry) - Community group specs for verifiable agent identity: a DID method, Verifiable Credentials and trust negotiation.
- [OpenID Agent Identity Claims](https://datatracker.ietf.org/doc/draft-sharif-openid-agent-identity/) - IETF draft of OpenID Connect claims for autonomous agents (agent id, owner, capabilities, spend limit).

## Blockchain standards for AI agents

On-chain proposals that explicitly target AI agents: spending permissions, agent identity and reputation, and agent SDKs.

### Ethereum

- [ERC-8004: Trustless Agents](https://eips.ethereum.org/EIPS/eip-8004) - Draft. On-chain identity, reputation and validation registries for AI agents; deployed on Ethereum, Base and other chains ([contracts](https://github.com/erc-8004/erc-8004-contracts)). Hub: [8004.org](https://8004.org).
- [ERC-7710 and ERC-7715: Permissions and Session Keys](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-7710.md) - Draft. Spending policies and session keys that bound what an agent may spend. See also [ERC-7715](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-7715.md).
- [ERC-8126: AI Agent Verification](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-8126.md) - Draft. Risk scoring and verification for registered agents.
- [ERC-8196: AI Agent Authenticated Wallet](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-8196.md) - Draft. Policy-bound transactions and verifiable credential delegation for agents; builds on ERC-8004 and ERC-8126.
- [ERC-8183: Agentic Commerce](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-8183.md) - Draft. Job escrow for agent-to-agent commerce: a client funds a job, a provider submits the work, and an evaluator releases the funds or refunds the client. Discussion: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8183-agentic-commerce/27902).

### Solana

- [Solana `pay` CLI](https://github.com/solana-foundation/pay) - Live. Agent CLI that resolves x402 and MPP payment challenges, with a [paid-API skills catalog](https://github.com/solana-foundation/pay-skills).
- [Solana Agent Registry](https://solana.com/agent-registry) - Live. On-chain agent identity, reputation and validation; interoperable with ERC-8004.
- [Solana Agent Skills](https://solana.com/SKILL.md) - Live. Foundation-maintained skills for agents, including payments and commerce.

## Payment networks and platforms

Card networks, processors and infrastructure providers building agent-specific primitives: tokenized credentials, agent wallets and scoped payment tokens.

### Stripe

Payment infrastructure behind ACP, MPP and UCP checkout. **Shared Payment Tokens (SPTs)** are single-use, scoped credentials for agents. The **Link agent wallet** lets agents pay from a Link balance within approval limits that the customer sets.

- [Stripe Agentic Commerce Documentation](https://docs.stripe.com/agentic-commerce) - Main documentation hub.
- [Shared Payment Tokens](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens) - Scoped, single-use payment credentials for agents.
- [Link Agent Wallet Balance and Approvals](https://docs.stripe.com/agentic-commerce/agents/link-agent-wallet/balance-and-approval-policies) - Agent payments from a Link balance with per-agent approval thresholds.

### Visa

**Visa Intelligent Commerce** opens Visa rails to AI agents with agent tokens and the [Trusted Agent Protocol](#visa-trusted-agent-protocol-tap).

- [Visa Intelligent Commerce](https://developer.visa.com/capabilities/visa-intelligent-commerce) - Developer program for agent payments on Visa.

### Mastercard

**Agent Pay** introduces **Agentic Tokens**: scoped, time-limited credentials for AI agent transactions.

- [Mastercard Agent Pay](https://developer.mastercard.com/mastercard-checkout-solutions/documentation/use-cases/agent-pay/) - Developer documentation.

### PayPal

**Agent Ready** uses ACP so existing PayPal and Braintree merchants can accept payments through AI assistants such as ChatGPT.

- [PayPal Agentic Commerce Overview](https://docs.paypal.ai/growth/agentic-commerce/overview) - Official documentation.
- [Agent Ready](https://docs.paypal.ai/growth/agentic-commerce/agent-ready) - ACP-based agent payments for existing merchants.
- [Store Sync](https://docs.paypal.ai/growth/agentic-commerce/store-sync/create-a-product-catalog) - Product catalog and cart integration for AI discovery and checkout.
- [PayPal Agent Toolkit](https://github.com/paypal/agent-toolkit) - PayPal APIs for agents through function calling and MCP.

### Cloudflare

The **Agents SDK** supports x402 for stablecoin payments. Cloudflare co-developed Visa TAP and authors the Web Bot Auth drafts.

- [Cloudflare Agents SDK](https://developers.cloudflare.com/agents/) - SDK documentation.
- [Cloudflare x402 Integration](https://developers.cloudflare.com/agents/x402/) - x402 in the Agents SDK.
- [Cloudflare Secure Agentic Commerce](https://blog.cloudflare.com/secure-agentic-commerce/) - Visa and Mastercard agent protocol support.

## Agent wallets and payment tools

Tools that let an AI agent hold funds and pay over the protocols above.

- [Fewsats MCP Server](https://github.com/fewsats/fewsats-mcp) - MCP server for agent payments over L402.
- [Fewsats Python SDK](https://github.com/Fewsats/L402-python) - L402 payments for AI agents.
- [Lightning Agent Tools](https://github.com/lightninglabs/lightning-agent-tools) - Lightning Labs tools for agents to pay and get paid over Lightning.

## Ecosystem

Commerce platforms, merchant programs and tooling that connect agents to real-world buying. These sit above the payment rails: they decide *what* gets bought and *where*, while rails handle *how*.

### OpenAI

**ChatGPT Instant Checkout** (built on ACP) enables in-chat purchases. Merchant apps give retailers control over catalog, inventory and fulfillment while they stay discoverable inside ChatGPT.

- [ChatGPT Merchant Program](https://chatgpt.com/merchants/) - Apply for Instant Checkout and build a ChatGPT merchant app.
- [ACP Get Started](https://developers.openai.com/commerce/guides/get-started/) - Integration guide for merchants.

### Google

Google authors AP2 and co-develops UCP with Shopify. Gemini checks out with Google Pay over AP2, and UCP checkout runs in Search, the Gemini app and YouTube Ads in the US.

- [UCP Checkout Expansion](https://blog.google/products-and-platforms/products/shopping/ucp-checkout-expansion/) - UCP checkout across Google surfaces and commerce platforms.
- [Under the Hood: Universal Commerce Protocol](https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/) - Technical overview on the Google Developers Blog.

### Shopify

**Storefront MCP** exposes catalogs, inventory and checkout to AI agents. Shopify co-developed UCP, ships WebMCP tools on its storefronts and co-authored the commerce extension of the Personal Agent Protocol.

- [Shopify Agentic Commerce](https://shopify.dev/docs/agents) - Developer documentation hub.
- [Shopify Storefront MCP Server](https://shopify.dev/docs/agents/catalog/storefront-mcp) - MCP server for product discovery and checkout.
- [Shop Chat Agent](https://github.com/Shopify/shop-chat-agent) - Reference app for conversational commerce.

### Bitrefill

Bitrefill maintains this list and sells gift cards, mobile top-ups and eSIMs to AI agents: an eCommerce MCP server, agent skills, a CLI, and WebMCP tools on its website. Agents can pay with crypto (including x402) or an account balance.

- [eCommerce MCP Server](https://docs.bitrefill.com/docs/ecommerce-mcp) - MCP server documentation.
- [Bitrefill Agents](https://github.com/bitrefill/agents) - Agent skills for shopping on Bitrefill.
- [Bitrefill CLI](https://github.com/bitrefill/cli) - Browse, buy and manage gift cards, top-ups and eSIMs from the command line.

## Further reading

- [A Survey of Agent Interoperability Protocols](https://arxiv.org/html/2505.02279v1) - Academic comparison of MCP, ACP, A2A and ANP.

## How the pieces fit together

```text
┌─────────────────────────────────────────────────────────────────┐
│                     USER / AI AGENT                             │
│   ChatGPT · Claude · Gemini · Muse · browser agents             │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                   AGENT CONNECTIVITY                            │
│  MCP · WebMCP · A2A · Personal Agent Protocol                   │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                  IDENTITY AND TRUST                             │
│  Visa TAP · Web Bot Auth · KYAPay · x401 · ERC-8004             │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                  CHECKOUT PROTOCOLS                             │
│   ACP (OpenAI + Stripe) · UCP (Google + Shopify)                │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                  PAYMENT PROTOCOLS                              │
│  HTTP 402: x402 · MPP · L402     Mandates: AP2                  │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│               PAYMENT NETWORKS AND RAILS                        │
│  Stablecoins (Base, Solana, Tempo, ...) · Bitcoin Lightning     │
│  Stripe (SPTs, Link) · Visa · Mastercard · PayPal               │
└─────────────────────────────────────────────────────────────────┘
```

## Contributing

Contributions welcome. Please read the [contributing guidelines](CONTRIBUTING.md) first. Only official sources (specifications, documentation, SDKs and official posts from the maintaining organizations) are accepted.
