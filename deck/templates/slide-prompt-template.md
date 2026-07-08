Use your image generation tool to generate exactly ONE image, then print the absolute file path of the saved image. Do nothing else.

The image: a premium presentation slide, 16:9, in the exact style of the FIRST attached reference ({{PALETTE_DESCRIPTION from theme contract, e.g. "off-white bg #F5F6F8, white content panels with slate-navy header bars #3D5A73, charcoal text, ONE red-accent emphasis phrase"}}, {{TYPOGRAPHY_DESCRIBABLE, e.g. "clean geometric sans, Inter/Pretendard-like"}}{{if ko/mixed: ", crisp Hangul"}}{{if mixed: "; Hangul and Latin must read as one type family"}}). The FIRST attached image defines STYLE ONLY — do not copy its text or diagrams.

LAYOUT RULE: {{DENSITY_RULE from theme contract — default: "the body must be dominated by rich, information-dense artifacts (labeled multi-row charts, multi-stage diagrams with a detail line under every stage, annotated timelines, 3+ row tables, LARGE real screenshots). NEVER a row of cards each holding one giant number — numbers appear only as labels inside artifacts."}}

FIXED FRAME (identical on every slide of this deck — match the FIRST attached reference exactly):
{{if wordmark: "- {{BRAND}} wordmark (SECOND attached image) top-right corner, EXACTLY the same size and position as in the reference (~{{max_width_pct}}% canvas width, right edge aligned to the content margin)."}}
- Page number appears EXACTLY ONCE: small "{{NN}}" centered at the very bottom. NO numeral anywhere near the top edge of the canvas.

TITLE ({{TITLE_GRAMMAR from theme contract — default two-line arrow grammar}}): Line 1 "{{TITLE_LINE1 — ends with comma}}" ("{{KEY_PHRASE1}}" bold in {{header_bar color}}) / Line 2 "→ {{TITLE_LINE2}}" ("{{KEY_PHRASE2}}" bold in {{accent_emphasis}}).
{{if en/mixed: "CASING: {{casing_rule from contract}} — render exactly as written, do not restyle capitalization."}}

BODY: {{layout split, e.g. "left 55% + right 45%"}}.
{{PANEL SPECS — for each panel: header bar "…", then every row / chart bar / stage / label / annotation written out VERBATIM in its language. Real screenshots: "the THIRD attached image is a real screenshot — place it LARGE and UNMODIFIED inside a clean dark phone frame; do not redraw, recolor, or alter any pixel inside the screen." Mockups for surfaces with no screenshot: layout only, amber corner ribbon "{{prototype label per language: 시제품 / PROTOTYPE}}", NO readable numbers inside.}}

BOTTOM: {{if takeaway_bar: "»" takeaway bar: "» {{TAKEAWAY}}" +}} footnote "1) {{FOOTNOTE1}}  2) {{FOOTNOTE2}}".

CRITICAL SPELLING: {{per-language callouts for every killer word present —
KO example: the word is "웹훅" (web-hook: 웹 + 훅, vowel ㅜ), NOT "웹혹". Render letter-perfect.
EN example: render exactly "Infrastructure" — I-n-f-r-a-s-t-r-u-c-t-u-r-e, one r after the t. Render exactly "Global Launchpad" — capital G, capital L, no hyphen.
MIXED: tag each critical string with its language; a string written in Korean must appear in Korean, a string written in English must appear in English — never translate or swap scripts.}}

Numbers allowed ONLY: {{NN}}, {{exhaustive whitelist}}, 1). No other numbers. No human faces, no logos beyond the attached wordmark, no readable invented text inside any depicted screen.
