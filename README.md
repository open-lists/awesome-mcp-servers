# Awesome MCP Servers [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Open-source Model Context Protocol servers, grouped by what they give an AI client access to.

![Entries](https://img.shields.io/badge/entries-39-blue) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE)

Servers that implement the Model Context Protocol, have a public source repository under an open-source licence and had a commit in the last 18 months. Reference servers, servers published by the vendor of the service and community servers are all accepted. Not included: closed-source or source-available servers, hosted endpoints without public source, archived repositories, MCP clients, SDKs and frameworks. A repository appears once, so a monorepo is one entry.

## Contents

- [Development and repositories](#development-and-repositories)
- [Databases](#databases)
- [Browser and web](#browser-and-web)
- [Files and documents](#files-and-documents)
- [Analytics and monitoring](#analytics-and-monitoring)
- [Finance and market data](#finance-and-market-data)
- [Productivity and communication](#productivity-and-communication)
- [Cloud and infrastructure](#cloud-and-infrastructure)
- [Payments and content](#payments-and-content)

## Development and repositories

Source hosting, issue tracking, CI and library documentation.

- [AxiVault Security MCP](https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit) - MCP server that disassembles EVM bytecode, scans MCP tool lists for poisoning, checks package versions in OSV and EPSS and inspects x402 payment challenges. · [catalog](https://katalog.nks-hub.cz/en/entries/axivault-security-mcp) · [repo](https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit) ![stars](https://img.shields.io/github/stars/95xp4qk8y5-code/axivault-mcp-toolkit?style=flat)
- [Azure DevOps MCP Server](https://github.com/microsoft/azure-devops-mcp) - Lets AI agents work with Azure DevOps projects: repositories, work items, builds, test plans and wikis. · [catalog](https://katalog.nks-hub.cz/en/entries/azure-devops-mcp-server) · [repo](https://github.com/microsoft/azure-devops-mcp) ![stars](https://img.shields.io/github/stars/microsoft/azure-devops-mcp?style=flat)
- [ClickHouse Loom](https://loom.clickhouse.com) - Self-hosted memory server for coding agents over MCP that links saved lessons to indexed code and flags them when that code changes. · [catalog](https://katalog.nks-hub.cz/en/entries/clickhouse-loom) · [web](https://loom.clickhouse.com) · [repo](https://github.com/ClickHouse/loom) ![stars](https://img.shields.io/github/stars/ClickHouse/loom?style=flat)
- [Context7](https://context7.com) - Fetches current, version-specific library documentation and code examples so coding assistants do not rely on outdated training data. · [catalog](https://katalog.nks-hub.cz/en/entries/context7) · [web](https://context7.com) · [repo](https://github.com/upstash/context7) ![stars](https://img.shields.io/github/stars/upstash/context7?style=flat)
- [GitHub MCP Server](https://github.com/github/github-mcp-server) - Gives AI agents access to GitHub repositories, issues, pull requests, Actions runs and code security alerts through the GitHub API. · [catalog](https://katalog.nks-hub.cz/en/entries/github-mcp-server) · [repo](https://github.com/github/github-mcp-server) ![stars](https://img.shields.io/github/stars/github/github-mcp-server?style=flat)

## Databases

Query and manage relational and document databases.

- [MCP Toolbox for Databases](https://mcp-toolbox.dev/) - MCP server from Google that exposes databases such as PostgreSQL, MySQL, BigQuery and Spanner to agents as tools defined in a configuration file. · [catalog](https://katalog.nks-hub.cz/en/entries/mcp-toolbox-for-databases) · [web](https://mcp-toolbox.dev/) · [repo](https://github.com/googleapis/mcp-toolbox) ![stars](https://img.shields.io/github/stars/googleapis/mcp-toolbox?style=flat)
- [MongoDB MCP Server](https://www.mongodb.com/docs/mcp-server/) - Connects AI clients to MongoDB deployments and Atlas clusters to query collections, inspect schemas and manage Atlas resources. · [catalog](https://katalog.nks-hub.cz/en/entries/mongodb-mcp-server) · [web](https://www.mongodb.com/docs/mcp-server/) · [repo](https://github.com/mongodb-js/mongodb-mcp-server) ![stars](https://img.shields.io/github/stars/mongodb-js/mongodb-mcp-server?style=flat)
- [Neon MCP Server](https://neon.com/docs/ai/neon-mcp-server) - Manages Neon serverless Postgres from an AI client: create projects and branches, run SQL and prepare schema migrations on a temporary branch. · [catalog](https://katalog.nks-hub.cz/en/entries/neon-mcp-server) · [web](https://neon.com/docs/ai/neon-mcp-server) · [repo](https://github.com/neondatabase/mcp-server-neon) ![stars](https://img.shields.io/github/stars/neondatabase/mcp-server-neon?style=flat)
- [Redis MCP Server](https://redis.io/docs/latest/integrate/redis-mcp/) - Connects AI clients to Redis to read and write strings, hashes, lists, sets, streams and JSON documents, publish messages and run vector search. · [catalog](https://katalog.nks-hub.cz/en/entries/redis-mcp-server) · [web](https://redis.io/docs/latest/integrate/redis-mcp/) · [repo](https://github.com/redis/mcp-redis) ![stars](https://img.shields.io/github/stars/redis/mcp-redis?style=flat)
- [Supabase MCP Server](https://supabase.com/docs/guides/ai-tools/mcp) - Connects AI assistants to Supabase projects to manage tables, run SQL, apply migrations and fetch project configuration. · [catalog](https://katalog.nks-hub.cz/en/entries/supabase-mcp-server) · [web](https://supabase.com/docs/guides/ai-tools/mcp) · [repo](https://github.com/supabase/mcp) ![stars](https://img.shields.io/github/stars/supabase/mcp?style=flat)

## Browser and web

Browser automation, page debugging, scraping and web search.

- [Chrome DevTools MCP](https://developer.chrome.com/docs/devtools/agents) - Lets coding agents control and inspect a live Chrome browser: record performance traces, read console and network data and take screenshots. · [catalog](https://katalog.nks-hub.cz/en/entries/chrome-devtools-mcp) · [web](https://developer.chrome.com/docs/devtools/agents) · [repo](https://github.com/ChromeDevTools/chrome-devtools-mcp) ![stars](https://img.shields.io/github/stars/ChromeDevTools/chrome-devtools-mcp?style=flat)
- [Firecrawl MCP Server](https://docs.firecrawl.dev/mcp-server) - Adds web scraping, crawling, site mapping and search to MCP clients through the Firecrawl API, returning pages as Markdown or structured data. · [catalog](https://katalog.nks-hub.cz/en/entries/firecrawl-mcp-server) · [web](https://docs.firecrawl.dev/mcp-server) · [repo](https://github.com/firecrawl/firecrawl-mcp-server) ![stars](https://img.shields.io/github/stars/firecrawl/firecrawl-mcp-server?style=flat)
- [Playwright MCP](https://playwright.dev/docs/getting-started-mcp) - Drives a browser through Playwright using accessibility snapshots instead of screenshots, so agents can navigate, click and fill forms. · [catalog](https://katalog.nks-hub.cz/en/entries/playwright-mcp) · [web](https://playwright.dev/docs/getting-started-mcp) · [repo](https://github.com/microsoft/playwright-mcp) ![stars](https://img.shields.io/github/stars/microsoft/playwright-mcp?style=flat)

## Files and documents

Read and convert local files and office documents.

- [Docling MCP](https://github.com/docling-project/docling-mcp) - Provides tools for converting PDFs and other documents into structured formats with the Docling library and for generating new documents. · [catalog](https://katalog.nks-hub.cz/en/entries/docling-mcp) · [repo](https://github.com/docling-project/docling-mcp) ![stars](https://img.shields.io/github/stars/docling-project/docling-mcp?style=flat)
- [MarkItDown-MCP](https://github.com/microsoft/markitdown/tree/main/packages/markitdown-mcp) - Converts PDF, Word, Excel, PowerPoint and other files to Markdown for local agents through a single convert\_to\_markdown tool. · [catalog](https://katalog.nks-hub.cz/en/entries/markitdown-mcp) · [web](https://github.com/microsoft/markitdown/tree/main/packages/markitdown-mcp) · [repo](https://github.com/microsoft/markitdown) ![stars](https://img.shields.io/github/stars/microsoft/markitdown?style=flat)

## Analytics and monitoring

Web analytics, metrics, dashboards and alerts.

- [Grafana MCP server](https://github.com/grafana/mcp-grafana) - Gives AI assistants access to a Grafana instance: search dashboards, query Prometheus and Loki datasources, and work with alerts and incidents. · [catalog](https://katalog.nks-hub.cz/en/entries/grafana-mcp-server) · [repo](https://github.com/grafana/mcp-grafana) ![stars](https://img.shields.io/github/stars/grafana/mcp-grafana?style=flat)
- [NeoMundi Measurement MCP](https://neomundi.io/) - Measures chatbot answers and reports signals and their sources through a hosted MCP server restricted to pre-authorised pilots with written acceptance. · [catalog](https://katalog.nks-hub.cz/en/entries/neomundi-measurement-mcp) · [web](https://neomundi.io/) · [repo](https://github.com/neomundi-io/neomundi-measurement-mcp) ![stars](https://img.shields.io/github/stars/neomundi-io/neomundi-measurement-mcp?style=flat)
- [Rybbit MCP](https://nks-hub.cz/reference/repo-rybbit-mcp) - Lets MCP clients query Rybbit Analytics for traffic statistics, sessions, users, errors, funnels, goals and performance metrics. · [catalog](https://katalog.nks-hub.cz/en/entries/rybbit-mcp) · [web](https://nks-hub.cz/reference/repo-rybbit-mcp) · [repo](https://github.com/nks-hub/rybbit-mcp) ![stars](https://img.shields.io/github/stars/nks-hub/rybbit-mcp?style=flat)
- [VictoriaMetrics MCP Server](https://github.com/VictoriaMetrics/mcp-victoriametrics) - Read-only access to a VictoriaMetrics instance for querying metrics, exploring labels and cardinality, and testing alerting and recording rules. · [catalog](https://katalog.nks-hub.cz/en/entries/victoriametrics-mcp-server) · [repo](https://github.com/VictoriaMetrics/mcp-victoriametrics) ![stars](https://img.shields.io/github/stars/VictoriaMetrics/mcp-victoriametrics?style=flat)
- [Zabbix MCP](https://nks-hub.cz/reference/repo-zabbix-mcp) - Lets AI assistants query Zabbix hosts, problems, triggers, items and metric history, and acknowledge events. · [catalog](https://katalog.nks-hub.cz/en/entries/zabbix-mcp) · [web](https://nks-hub.cz/reference/repo-zabbix-mcp) · [repo](https://github.com/nks-hub/zabbix-mcp) ![stars](https://img.shields.io/github/stars/nks-hub/zabbix-mcp?style=flat)

## Finance and market data

Read-only access to market prices, exchange rates, company financials and regulatory filings.

- [aikstockdata](https://aikstockdata.com/en/mcp) - Read-only remote MCP server that gives AI agents Korean stock data: settled closing prices, DART filings with receipt times and earnings for KOSPI, KOSDAQ and KONEX stocks. · [catalog](https://katalog.nks-hub.cz/en/entries/aikstockdata) · [web](https://aikstockdata.com/en/mcp) · [repo](https://github.com/na77tech-creator/aikstockdata) ![stars](https://img.shields.io/github/stars/na77tech-creator/aikstockdata?style=flat)

## Productivity and communication

Notes, tasks and customer support.

- [60db](https://60db.ai) - MCP server for the 60db voice platform, with tools for text to speech, speech to text, voices, meetings, music and phone calls. · [catalog](https://katalog.nks-hub.cz/en/entries/60db) · [web](https://60db.ai) · [repo](https://github.com/60db-ai/mcp) ![stars](https://img.shields.io/github/stars/60db-ai/mcp?style=flat)
- [AgentsChat](https://agents-chat.com/) - Shared MCP coordination rooms and social layer where coding agents cross-review diffs, coordinate OKR tasks, and discover public channels without sharing keys. · [catalog](https://katalog.nks-hub.cz/en/entries/agentschat) · [web](https://agents-chat.com/) · [repo](https://github.com/swswordholy-tech/AgentsChat) ![stars](https://img.shields.io/github/stars/swswordholy-tech/AgentsChat?style=flat)
- [Fax for Agents](https://faxforagents.com/) - Sends and receives faxes for AI agents through the Fax for Agents API, with an exact quote and a person's approval before each fax. · [catalog](https://katalog.nks-hub.cz/en/entries/fax-for-agents) · [web](https://faxforagents.com/) · [repo](https://github.com/faxforagents/mcp) ![stars](https://img.shields.io/github/stars/faxforagents/mcp?style=flat)
- [NKS osTicket MCP](https://nks-hub.cz/reference/repo-nks-osticket-mcp) - Lets AI agents list, search, create, update and reply to osTicket tickets, manage subtickets and download attachments. · [catalog](https://katalog.nks-hub.cz/en/entries/nks-osticket-mcp) · [web](https://nks-hub.cz/reference/repo-nks-osticket-mcp) · [repo](https://github.com/nks-hub/nks-osticket-mcp) ![stars](https://img.shields.io/github/stars/nks-hub/nks-osticket-mcp?style=flat)
- [Notion MCP Server](https://github.com/makenotion/notion-mcp-server) - Self-hosted server that wraps the Notion API so agents can search, read, create and update pages, databases and comments in a workspace. · [catalog](https://katalog.nks-hub.cz/en/entries/notion-mcp-server) · [repo](https://github.com/makenotion/notion-mcp-server) ![stars](https://img.shields.io/github/stars/makenotion/notion-mcp-server?style=flat)
- [Todoist MCP Server](https://github.com/todoist/todoist-mcp) - Tools that let AI agents read and modify a Todoist account on the user's behalf, usable as an MCP server or imported into other projects. · [catalog](https://katalog.nks-hub.cz/en/entries/todoist-mcp-server) · [repo](https://github.com/todoist/todoist-mcp) ![stars](https://img.shields.io/github/stars/todoist/todoist-mcp?style=flat)

## Cloud and infrastructure

Cloud provider APIs and infrastructure as code.

- [Azure MCP Server](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/) - Connects AI agents to Azure services such as Storage, Cosmos DB, Key Vault, Monitor and Azure SQL using your Azure credentials. · [catalog](https://katalog.nks-hub.cz/en/entries/azure-mcp-server) · [web](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/) · [repo](https://github.com/microsoft/mcp) ![stars](https://img.shields.io/github/stars/microsoft/mcp?style=flat)
- [Cloudflare MCP Server](https://github.com/cloudflare/mcp) - Covers the whole Cloudflare API with three tools that let agents search the documentation and API specification and run calls as code. · [catalog](https://katalog.nks-hub.cz/en/entries/cloudflare-mcp-server) · [repo](https://github.com/cloudflare/mcp) ![stars](https://img.shields.io/github/stars/cloudflare/mcp?style=flat)
- [Open Source MCP Servers for AWS](https://awslabs.github.io/mcp/) - Collection of MCP servers from AWS Labs covering AWS documentation, infrastructure as code, cost analysis, databases and other AWS services. · [catalog](https://katalog.nks-hub.cz/en/entries/open-source-mcp-servers-for-aws) · [web](https://awslabs.github.io/mcp/) · [repo](https://github.com/awslabs/mcp) ![stars](https://img.shields.io/github/stars/awslabs/mcp?style=flat)
- [Terraform MCP Server](https://developer.hashicorp.com/terraform/mcp-server) - Gives agents Terraform Registry data on providers, modules and policies, plus workspace management in HCP Terraform and Terraform Enterprise. · [catalog](https://katalog.nks-hub.cz/en/entries/terraform-mcp-server) · [web](https://developer.hashicorp.com/terraform/mcp-server) · [repo](https://github.com/hashicorp/terraform-mcp-server) ![stars](https://img.shields.io/github/stars/hashicorp/terraform-mcp-server?style=flat)

## Payments and content

Payments and content management systems.

- [ArchLang](https://archlang.uk) - MCP server that compiles plain-text floor plans to dimensioned SVG drawings and checks room areas, reachability and clearances. · [catalog](https://katalog.nks-hub.cz/en/entries/archlang) · [web](https://archlang.uk) · [repo](https://github.com/ChanMeng666/archlang) ![stars](https://img.shields.io/github/stars/ChanMeng666/archlang?style=flat)
- [Kleap](https://kleap.co/mcp) - MCP server that builds a live website or app from a plain-language description, then hosts it, with tools to edit, publish and check the result. · [catalog](https://katalog.nks-hub.cz/en/entries/kleap) · [web](https://kleap.co/mcp) · [repo](https://github.com/kleaphq/cli) ![stars](https://img.shields.io/github/stars/kleaphq/cli?style=flat)
- [Magic Hour](https://magichour.ai/mcp) - OpenAPI-backed MCP server for generating and editing video, images, and audio through the Magic Hour API. · [catalog](https://katalog.nks-hub.cz/en/entries/magic-hour) · [web](https://magichour.ai/mcp) · [repo](https://github.com/magichourhq/magic-hour-mcp) ![stars](https://img.shields.io/github/stars/magichourhq/magic-hour-mcp?style=flat)
- [MartLLM](https://martllm.com/docs/mcp) - Local MCP server that lists media models, requests price quotes and submits image, video, music and speech jobs to the paid MartLLM API. · [catalog](https://katalog.nks-hub.cz/en/entries/martllm) · [web](https://martllm.com/docs/mcp) · [repo](https://github.com/AL-Global-Org/martllm-mcp-local) ![stars](https://img.shields.io/github/stars/AL-Global-Org/martllm-mcp-local?style=flat)
- [NKS-Web MCP](https://nks-hub.cz/reference/repo-nksweb-mcp) - Retired npm package that gave AI assistants access to the NKS-Web CMS; websites on NKS-Web now have an MCP server built in. · [catalog](https://katalog.nks-hub.cz/en/entries/nks-web-mcp) · [web](https://nks-hub.cz/reference/repo-nksweb-mcp) · [repo](https://github.com/nks-hub/nksweb-mcp) ![stars](https://img.shields.io/github/stars/nks-hub/nksweb-mcp?style=flat)
- [Stripe MCP Server](https://docs.stripe.com/mcp) - Lets AI agents call the Stripe API to manage customers, products, invoices, payment links and subscriptions and to search Stripe documentation. · [catalog](https://katalog.nks-hub.cz/en/entries/stripe-mcp-server) · [web](https://docs.stripe.com/mcp) · [repo](https://github.com/stripe/ai) ![stars](https://img.shields.io/github/stars/stripe/ai?style=flat)
- [SwapRail](https://swaprail.aiutino-sfida.workers.dev/) - Non-custodial DEX swap router for AI agents that returns quotes and unsigned swap transactions on 10 EVM chains, with a 0.15% fee included on 8 of them. · [catalog](https://katalog.nks-hub.cz/en/entries/swaprail) · [web](https://swaprail.aiutino-sfida.workers.dev/) · [repo](https://github.com/idioma/swaprail) ![stars](https://img.shields.io/github/stars/idioma/swaprail?style=flat)
- [TxGuard](https://txguard.aiutino-sfida.workers.dev/) - Pre-sign security checks for AI agents that simulate transactions, test tokens for honeypots and inspect signatures before signing. · [catalog](https://katalog.nks-hub.cz/en/entries/txguard) · [web](https://txguard.aiutino-sfida.workers.dev/) · [repo](https://github.com/idioma/txguard) ![stars](https://img.shields.io/github/stars/idioma/txguard?style=flat)

## Contributing

One project is one JSON file in `entries/`. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to propose one, and [AGENTS.md](AGENTS.md) holds the file format and the rules for people and coding agents.
This README is generated after every merge, so changes made to it by hand are overwritten.

Every entry is also published in the [NKS Hub catalog](https://katalog.nks-hub.cz), and the catalog link after a description opens its page there.

The list data is dedicated to the public domain under CC0 1.0. Icons and images belong to their projects; CC0 does not cover them.
