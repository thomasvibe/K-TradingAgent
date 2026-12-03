# KR changes to upstream files

Base: upstream `be952b8` (2026-09-07). Every modified upstream file carries a
`# KR:` comment at the change site. New files under `tradingagents/dataflows/kr/`,
`kr/`, `tests/kr/`, `docs/` are not listed here unless they shadow upstream.

| Phase | File | Change | Reason |
|---|---|---|---|
| 0 | `.gitignore` | append `results/`, `*.db*`, `.env.kr` | keep run outputs and SQLite caches out of git |
| 0 | `.env.example` | append KR block (local LLM, `TRADINGAGENTS_MARKET`, KRX/DART/Naver/Obsidian/Telegram keys) | §10 of the build spec; upstream block kept intact so US paths stay documented |
| 0 | `NOTICE_KR.md` (new) | fork notice | Apache-2.0 attribution |
| 1 | `.env.example` | KR block default `TRADINGAGENTS_LLM_BACKEND_URL` → `http://localhost:8002/v1` | the running llama-server (Qwen3.8-Flash-Next, ctx 131072) listens on 8002, not 8080 |
| 1 | `scripts/llm_stats.py`, `scripts/smoke_local.py`, `scripts/profile_run.py` (new) | Phase 1 measurement scripts; `smoke_structured_output.py` left untouched | per-schema parse rate, per-node time/tokens |
| 2 | `tradingagents/default_config.py` | `"market": "US"` key + `TRADINGAGENTS_MARKET` env override | single KR switch (§4-2) |
| 2 | `tradingagents/dataflows/interface.py` | import `kr.{krx,dart,naver_news}`; `VENDOR_LIST` += krx/dart/naver; `VENDOR_METHODS` KR entries; new categories `kr_market_data`, `kr_disclosure` | vendor registration (§7-5) |
| 2 | `tradingagents/dataflows/stockstats_utils.py` | `load_ohlcv` branches to `kr.krx.load_ohlcv_kr` when `market == "KR"` | replaces `yf.download` for KR while keeping cutoff/stale guards; indicators + validator inherit it (§7-2) |
| 2 | `pyproject.toml` | `live` pytest marker, default `-m 'not live'`, optional extra `kr = ["pykrx>=1.2.8"]` | offline default test run (§13) |
| 2 | new: `tradingagents/dataflows/kr/{__init__,cache,symbols,krx,dart,naver_news}.py`, `tradingagents/agents/utils/kr_tools.py`, `kr/collect_news.py`, `scripts/kr_samples.py`, `tests/kr/*`, `docs/kr_data_matrix.md`, `docs/samples/*` | Korean data layer | Phase 2 |
| 2 | `.env.example` | Naver key comment: values come from NAVER API HUB (NCP console); legacy keys via `kr.naver_api="developers"` | Naver migrated the Search API to API HUB (new dev-center apps blocked since 2026-07-31) |
| 3 | `tradingagents/graph/setup.py` | KR mode swaps sentiment/news/fundamentals factories for `agents/kr_analysts.py` | US-only data sources removed from the prompts (§8-3/4/5) |
| 3 | `tradingagents/graph/trading_graph.py` | `_create_tool_nodes` uses `kr_toolsets()` in KR; `_resolve_benchmark` → KOSPI/KOSDAQ index code; `_fetch_returns` reads `reflection_holding_days` and delegates to `_fetch_returns_kr` (pykrx); reflection label "KOSPI(1001)" | §8-1, §8-7 |
| 3 | `tradingagents/agents/utils/agent_utils.py` | `resolve_instrument_identity` KR branch (pykrx name/market/sector + DART profile); `get_price_example()` | §8-6, §8-8 |
| 3 | `tradingagents/agents/trader/trader.py` | price example via `get_price_example()` (71500 in KR) | §8-8 |
| 3 | `tradingagents/agents/schemas.py` | KRW examples in field descriptions; `_coerce_optional_float` strips 원/₩/KRW, returns None for 만원/억원/천원 | §8-8 |
| 3 | `tradingagents/default_config.py` | `reflection_holding_days: 5` | replaces the hardcoded 5 (§8-7) |
| 3 | new: `tradingagents/agents/kr_analysts.py`, `tradingagents/dataflows/kr/identity.py`, `kr/{config_kr,run,http_audit,llm_stats}.py`, `tests/kr/test_agents_kr.py` | KR analysts, identity, CLI, HTTP audit | Phase 3 |
| 4 | `tradingagents/llm_clients/openai_client.py` | `LocalCompatibleChatOpenAI.with_structured_output` honours `kr.structured_output_method` (json_schema) | grammar-constrained output on llama-server removes prose fallbacks (time) |
| 4 | `tradingagents/agents/kr_analysts.py` | length caps (~900 words; sentiment narrative ~500 words) | run time |
| 4 | new: `kr/report.py`, `kr/telegram.py`, `watchlist.txt`, `tests/kr/test_report_telegram.py`; `kr/run.py` wired for Obsidian md + Telegram | Phase 4 |
| 5 | `tradingagents/dataflows/kr/krx.py` | `top_market_cap(date, n)` for `--universe top-mcap:N` | survivorship guard (§11) |
| 5 | `pyproject.toml` | kr extra += matplotlib, scipy | equity PNG, Spearman |
| 5 | new: `kr/backtest.py`, `kr/metrics.py`, `tests/kr/test_backtest.py` | backtest runner + LLM-free metrics | Phase 5 |
| 5 | `kr/run.py`, `kr/backtest.py` | Telegram is opt-in (`--telegram`); `--no-telegram` kept as a hidden no-op | user runs the system on demand and reads the md report |
| 5 | new: `docs/kr_usage.md`, `docs/phase5_backtest.md` | usage guide, partial backtest record | wrap-up |
| review | `tradingagents/dataflows/kr/dart.py` | quarterly IS: FY column labelled Q4, `영업외손익` row, ANNUAL FY reference lines, 금융/기타손익 accounts; `filings_between`, `corporate_actions` (365-day capital-structure filter); disclosures default window 90 days with event flags | 290650 review: net loss misread from a quarter column; 무상증자·파생손실 filings fell outside the 30-day window |
| review | `tradingagents/dataflows/kr/krx.py` | corporate-action lines in `get_stock_data` header and `get_fundamentals`; 52-week high/low dates; `get_investor_flow` notable-day flags with same-day filings | price levels must know about share-count events; block trades were read as distribution |
| review | `tradingagents/agents/kr_analysts.py` | prompt rules: annual figures from annual lines only, explain 영업외 swings with the new rows/filings, filings outrank headlines, notable days are blocks not trends | interpretation-layer mitigations |
| review2 | `tradingagents/dataflows/kr/dart.py` | `latest_equity(ticker, curr_date)` returns raw-KRW equity from the newest observable balance sheet | per-share maths moves out of the model |
| review2 | `tradingagents/dataflows/kr/krx.py` | `_book_value_lines`: `get_fundamentals` prints BPS and implied PBR computed from DART equity and the KRX share count, with the not-yet-listed-증자 caveat | v2 run divided 억원 by a share count and landed 10x low |
| review2 | `tradingagents/agents/schemas.py` | `_coerce_optional_float` drops zero/negative levels; entry_price and price_target descriptions say to omit rather than write 0 | Hold proposals reached the report as `entry_price: 0` |
| review2 | `tradingagents/agents/utils/agent_utils.py` | `get_language_instruction` KR branch: 한글 only, no 한자, no phrase repeated more than twice | every saved report carried stray Chinese words |
| review2 | `tradingagents/dataflows/kr/__init__.py`, `tradingagents/llm_clients/openai_client.py` | `kr.sampling` (DRY defaults) forwarded to llama.cpp via `extra_body`, KR mode only | a decoding loop wrote "哪怕" 4,552 times into the 000660 report |
| review2 | new: `kr/text_quality.py`, `tests/kr/test_text_quality.py`; `kr/run.py`, `kr/report.py` | Han-character and repetition scan in run stats; report collapses a loop to two copies plus a `[반복 N회 축약]` marker; omitted frontmatter numbers render as `null` | detection and readable reports; raw text stays in `final_state.json` |
| review2 | `tradingagents/dataflows/kr/__init__.py`, `tradingagents/llm_clients/openai_client.py` | `kr.ban_han_characters`: GBNF grammar excluding CJK ideographs, sent to llama.cpp on calls that carry neither `tools` nor `response_format` | the prompt rule alone did not stop Han characters (9 in the v3 run); the server refuses a custom grammar with tools, so analyst nodes are out of reach |
| review3 | `tradingagents/dataflows/kr/dart.py` | `trailing_earnings(ticker, curr_date)`: single-quarter net income (지배주주순이익, 당기순이익 fallback) as raw KRW, trailing-four-quarter and year-to-date sums | per-share earnings maths moves out of the model |
| review3 | `tradingagents/dataflows/kr/krx.py` | `_earnings_lines`: `get_fundamentals` prints trailing-4Q EPS/PER and year-to-date EPS annualised x4/n with its PER, quarters and factor spelled out | 005930 run (2026-12-03) doubled a 9-month EPS and quoted PER 3.0 instead of about 4.5 |
