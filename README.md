# URSA — Telegraph Season II Part 2

Entrant: **ursaprotocol** (GitHub edanteuu). Solo entry, $0 real-money budget, Ethereum Sepolia testnet only.

## Tracks

1. **Miners / Providers** — 60 distinct single-intent miner services, registration IDs 7196-7255, live at https://ursa-miners.bossasdav1.workers.dev (`/health`, manifests at `/manifests/<slug>.yaml`).
2. **Evaluation Pool Material** — 5,605 preference-pair rows across 18 intents uploaded to the eval pool (synthetic provenance, honestly labelled `source_kind: synthetic`, unverified). Eligible/admitted/quarantine counts in `material-counts.json`, updated as the pool grades them.
3. **Evaluator Adapters** — LoRA adapters for 18 judgment families trained on free Kaggle GPU (pilot + batch), registered on Sepolia when packaging completes.

## MCP usage evidence

Official package `@telegraphprotocol/telegraph-protocol-mcp@2.4.4` run locally over stdio (client `ursa-mcp-client 1.0.0`), wallet mode on Ethereum Sepolia. Backend ask evidence: BHP ASX 58.66 AUD, cost 0.01 test USDC, receiptHash `0xf55e510557a1149b94b0d2995368286599de8169eb5829df6712f6b1f7aab5c8`. See `mcp-evidence.md`.

## Honest limitations

- Miner upstreams are public no-key APIs plus local NLP; each miner is a distinct intent with its own mapping, not aliases of one service.
- Material rows are synthetic and labelled unverified; only pool-eligible rows count.
- Adapters may sit in `awaiting_seed_epoch`; canonical activation is the network's decision.
- Testnet fees/bonds use mintable test USDC; no real money spent.

## Miner inventory

| ID | Slug | Intent | Status |
|---|---|---|---|
| 7196 | ursa-asx-stock-price | STOCK_PRICE_ASX_EQUITY | active |
| 7197 | ursa-us-stock-price | STOCK_PRICE_US_EQUITY | active |
| 7198 | ursa-fx-eur-rate | FX_NOW_EUR | active |
| 7199 | ursa-fx-cad-rate | FX_NOW_CAD | active |
| 7200 | ursa-fx-sek-rate | FX_NOW_SEK | active |
| 7201 | ursa-currency-convert | CURRENCY_EXCHANGE_CONVERT | pending |
| 7202 | ursa-crypto-spot-price | CRYPTO_PRICE_USD | active |
| 7203 | ursa-weather-temperature | WEATHER_CHECK_TEMPERATURE | pending |
| 7204 | ursa-cve-cvss-score | CVE_LOOKUP_CVSS | active |
| 7205 | ursa-ssl-cert-check | SSL_VERIFICATION_CERT | active |
| 7206 | ursa-weather-forecast | WEATHER_FORECAST_GENERAL | active |
| 7207 | ursa-weather-verify | WEATHER_FORECAST_VERIFY_GENERAL | pending |
| 7208 | ursa-air-quality | AIR_QUALITY_INDEX_GENERAL | active |
| 7209 | ursa-storm-alerts | STORM_ALERT_GENERAL | active |
| 7210 | ursa-eth-gas-price | GAS_PRICE_GENERAL | pending |
| 7211 | ursa-wallet-balance | WALLET_BALANCE_CHECK_GENERAL | active |
| 7212 | ursa-onchain-tx-lookup | ONCHAIN_TX_LOOKUP_GENERAL | active |
| 7213 | ursa-token-total-supply | TOKEN_TOTAL_SUPPLY_VERIFY_GENERAL | active |
| 7214 | ursa-onchain-metrics | ONCHAIN_METRIC_VERIFY_GENERAL | pending |
| 7215 | ursa-mining-hashprice | MINING_HASHPRICE_VERIFY_GENERAL | active |
| 7216 | ursa-validator-performance | VALIDATOR_PERFORMANCE_VERIFY_GENERAL | pending |
| 7217 | ursa-defi-tvl | TVL_LOOKUP_GENERAL | pending |
| 7218 | ursa-crypto-yield | CRYPTO_YIELD_RATE_GENERAL | pending |
| 7219 | ursa-dex-liquidity | LIQUIDITY_DEPTH_VERIFY_GENERAL | active |
| 7220 | ursa-dns-lookup | DNS_RECORD_LOOKUP_GENERAL | active |
| 7221 | ursa-email-security | EMAIL_SECURITY_GENERAL | active |
| 7222 | ursa-ip-geolocation | IP_GEOLOCATION_GENERAL | rejected |
| 7223 | ursa-threat-ip-reputation | THREAT_IP_REPUTATION_GENERAL | pending |
| 7224 | ursa-port-scan-audit | PORT_SCAN_AUDIT_GENERAL | pending |
| 7225 | ursa-vuln-triage | VULNERABILITY_TRIAGE_GENERAL | active |
| 7226 | ursa-package-security-review | SECURITY_REVIEW_GENERAL | pending |
| 7227 | ursa-malware-hash-check | MALWARE_DETECTION_HASH | active |
| 7228 | ursa-threat-intel-indicator | THREAT_INTELLIGENCE_INDICATOR | active |
| 7229 | ursa-url-safety | URL_SAFE_GENERAL | active |
| 7230 | ursa-url-scan-history | URL_SCAN_VERDICT | pending |
| 7231 | ursa-academic-search | ACADEMIC_SEARCH_GENERAL | pending |
| 7232 | ursa-research-query | RESEARCH_QUERY_GENERAL | active |
| 7233 | ursa-research-synthesis | RESEARCH_SYNTHESIS_GENERAL | active |
| 7234 | ursa-news-search | NEWS_SEARCH_GENERAL | pending |
| 7235 | ursa-news-headlines | NEWS_HEADLINES_GENERAL | active |
| 7236 | ursa-fact-check | FACT_CHECK_GENERAL | pending |
| 7237 | ursa-question-answering | QUESTION_ANSWERING_GENERAL | pending |
| 7238 | ursa-web-search | WEB_SEARCH_GENERAL | pending |
| 7239 | ursa-translation | LANGUAGE_TRANSLATION_GENERAL | pending |
| 7240 | ursa-sentiment-analysis | SENTIMENT_ANALYSIS_GENERAL | pending |
| 7241 | ursa-text-classification | TEXT_CLASSIFICATION_GENERAL | pending |
| 7242 | ursa-keyword-extraction | KEYWORD_EXTRACTION_GENERAL | active |
| 7243 | ursa-entity-extraction | ENTITY_EXTRACTION_GENERAL | pending |
| 7244 | ursa-text-summarization | TEXT_SUMMARIZATION_GENERAL | active |
| 7245 | ursa-grammar-check | GRAMMAR_SPELL_CHECK_GENERAL | pending |
| 7246 | ursa-ai-text-detection | AI_TEXT_DETECTION_GENERAL | pending |
| 7247 | ursa-content-moderation | CONTENT_MODERATION_GENERAL | pending |
| 7248 | ursa-semantic-similarity | SEMANTIC_SIMILARITY_GENERAL | pending |
| 7249 | ursa-text-embedding | EMBEDDING_GENERATION_GENERAL | pending |
| 7250 | ursa-corporate-registry | CORPORATE_REGISTRY_LOOKUP_GENERAL | active |
| 7251 | ursa-macro-indicator | MACRO_ECONOMIC_INDICATOR_GENERAL | active |
| 7252 | ursa-financial-data | FINANCIAL_DATA_GENERAL | pending |
| 7253 | ursa-event-outcome | EVENT_OUTCOME_RESOLUTION_GENERAL | pending |
| 7254 | ursa-sec-filings | REGULATORY_FILING_MONITOR_GENERAL | active |
| 7255 | ursa-route-eta | ROUTE_ETA_GENERAL | pending |

Status snapshot at repo creation; live status: `GET https://devnode.telegraphprotocol.com/engine/validator/v1/miners/<slug>`.
