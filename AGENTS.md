# Agent instructions

Follow the VisiCore Cribl skills when you change this Pack. Install them once:

- Claude Code: `claude plugin marketplace add VisiCore/vct-cribl-pack-validator`, then
  `claude plugin install visicore-cribl@visicore-cribl`
- Codex: `codex plugin marketplace add VisiCore/vct-cribl-pack-validator`, then
  `codex plugin add visicore-cribl@visicore-cribl`
- Antigravity: `agy plugin install https://github.com/VisiCore/vct-cribl-pack-validator`

Without a plugin, read <https://github.com/VisiCore/vct-cribl-pack-validator/tree/main/skills>.

## Labels

Use `__packsource` where the VisiCore rules say `datatype`: in Sources, Routes,
and the README. Set `datatype` only for data that has a real Splunk `sourcetype`.

Set `sourcetype` only from `datatype`, never from `__packsource`.
