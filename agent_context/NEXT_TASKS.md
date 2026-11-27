# Next tasks

1. **Touchscreen-first V0.3 implementation:** make each page reflect live supported parameters for the selected algorithm; preserve stable IDs; verify `visibleWhen` choice/bool relationships, generated tabs, handles and per-tab Q-Link grouping. Remove dead controls or wire them to DSP. Build concise algorithm-specific control pages before spending on device-only visual polish.
2. **Integrate current changes safely:** active working tree has reverb rewrite/analysis and ES5510 delay validation changes. Preserve and coordinate before building shared outputs. Review their focused render/comparison evidence and update only affected context entries after they land.
3. **QA milestone:** native + focused DSP/UI regression, then ARMv7 SDK build, package and zero-error validator; record source commit, exact commands and new hashes. Keep evidence levels separate.
4. **Hardware milestone (not yet performed):** after explicit deployment authorization, verify OS/plugin support, touchscreen scaling, tab navigation, Q-Link focus and audio/performance on target; record firmware/device details and backup/rollback result.
5. **ASR-10 research cross-reference:** if parameter 29/48, HALL DECAY 0–99, rapid-edit pending writes, factory mappings or factory program initialization are in scope, first read separate research checkout reports and cite exact commits. Do not assert missing details from DP/4 evidence.

Avoid repeating resolved GUI hash investigation or delay comparison absent a changed input, source, SDK, or contradictory result.
