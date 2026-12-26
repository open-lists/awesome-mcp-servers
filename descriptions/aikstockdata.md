aikstockdata is a hosted, read-only Model Context Protocol server for Korean stock market data. It is run by SB Co., Ltd. at https://aikstockdata.com, and it gives an AI assistant settled closing prices, DART regulatory filings and earnings for companies listed on KOSPI, KOSDAQ and KONEX. A user adds one URL as a remote MCP server in a client such as Claude or ChatGPT; there is no sign-up, no API key and no request quota.

## What the tools cover

- Daily settled closing prices with market capitalisation, PER and PBR for listed companies, published the next business day from Financial Services Commission open data.
- DART filings with the receipt time (HH:MM) and the session (pre-open, intraday or after close), filterable by date, company, filing type and importance.
- Earnings from periodic reports and preliminary results filed before them, plus an earnings calendar that shows who has filed and who has not.
- Post-filing price paths: the median market-adjusted return at +1 and +5 trading days for each filing type, and at +20 where the type has enough samples, with 95 percent intervals.
- Per-stock daily price history from 2020, the 52-week high and low, the drawdown from the high and the volume against its 60-day average.
- A market digest for the latest trading day with index levels, advance and decline counts and rankings of growth and quiet performers.

## Connecting

The server address is https://mcp.aikstockdata.com/mcp. It uses Streamable HTTP and stateless JSON-RPC, and it is listed in the official MCP Registry as com.aikstockdata/mcp. The same figures are published as static JSON and CSV files listed at https://aikstockdata.com/data/public/index.json, with an OpenAPI 3.1 description at https://aikstockdata.com/openapi.json, so an assistant without MCP support can read a data URL instead of calling a tool.

## Limits and licence

The data is closing prices only. It has no real-time or intraday quotes, no target prices or analyst ratings, no investor-type flows and no sector classification. Field names are in English, but filing summaries are written in Korean. All tools are read-only. The server source code is MIT licensed at https://github.com/na77tech-creator/aikstockdata. The published data is free to cite for non-commercial purposes with attribution under the aiksd-public-1.1 terms at https://aikstockdata.com/licenses/aiksd-public-1.1.txt, and commercial redistribution is not permitted.
