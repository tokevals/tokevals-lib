# Catalog changelog

## 0.2.0 — 2026-12-13

- Hosted rows: `gemini-default` now targets `gemini-4-carbon` (Google retired
  `gemini-4-argon`; requests are rerouted after 2026-12-15 and the model already
  returns 404 for new API users). Added `google-gemini-4-neon`,
  `google-gemini-4-hydrogen`, and `anthropic-claude-fable-5-2`. The Gemini 2.5
  rows stay `enabled: false`.
- New tokenizer `mistral-large-4` (mistralai/Mistral-Large-4-1T-A52B
  @6c0166e1, tokenizer.json 27,851,075 bytes, vocabulary 204800; byte-level,
  no normalizer) with model `mistral-large-4`.
- New tokenizer `alibaba-qwen4` (Qwen/Qwen4-35B-A3B @c93e56b8, tiktoken-format
  `tiktoken.model`, SHA-256 0962a705…dda7315, same 248320-entry vocabulary as
  Qwen3.5 but no NFC normalization; pre-tokenizer regex translated to
  ECMAScript) with model `alibaba-qwen4`.
- Identical-artifact aliases (SHA-256 of the tokenizer file matches the pinned
  repository): Kimi K2.5, K2.6, K2.7 Code, K3, K3.1 Pro → `moonshot-kimi-k2-instruct`
  (same `pat_str`); DeepSeek V4.1 Flash 1017 → `deepseek-v4.1-flash`; DeepSeek
  V3.2 Speciale → `deepseek-v3.2`; DeepSeek V3.1 Terminus → `deepseek-v3.1`;
  Granite 4.2 3B and 30B → `ibm-granite-4.2-8b`; Devstral 2 123B →
  `ministral-3`.
- GPT-5.2, 5.4, 5.4 mini, 5.4 nano, 5.5, 5.6 Sol/Terra/Luna → `openai-o200k`
  per the `gpt-5` prefix mapping in openai/tiktoken `model.py` (v0.14.0).
  GPT-6 is not added: tiktoken publishes no mapping for it.
- Corpus-equivalent aliases (identical token ids and byte spans on a 13-input
  corpus including decomposed Unicode, checked with the Explorer's
  maintainer-only `scripts/catalog-equivalence.mjs`): Mistral Large 3 →
  `ministral-3`; Nemotron 3.5 Lightning 30B-A3B, Bolt 74B-A9B, Super VL
  120B-A12B → `mistral-nemo-2407`; Gemma 4 E2B, E4B, 12B, 26B-A4B, 31B and
  Nemotron 3.5 Bolt E2B/E4B → `google-gemini-3-pro-preview` (the gemma3
  SentencePiece artifact); Muse Glimmer 30B → `meta-llama-4`. Muse Spark Open
  is gated and was not verified.
- Relabeled the Kimi tokenizer ("Moonshot Kimi K2–K3") and the Google local
  tokenizer ("Google Gemma 4 / Gemini local"); the `gemini-3-pro-preview`
  local row notes the upstream model is retired.
- Totals: 148 models (18 API-backed), 37 tokenizer integrations.

## 0.1.0 — 2026-10-23

- Initial public snapshot: 14 providers, 35 tokenizer integrations, and 112
  model entries from the Explorer's schema version 2 catalog.
- Added standalone structural validation. Behavioral tokenizer-equivalence
  reports are not yet available.
- Kept Worker deployment overrides outside the public catalog.
