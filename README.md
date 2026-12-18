# Biomedical Research Literature Tracker

Standalone searchable research digest website.

## Website
Expected GitHub Pages URL: https://AbrarZarif.github.io/biomedical_literature_Tracker/

**Publishing is not active until GitHub Pages is enabled** in this repository's Settings → Pages (choose **GitHub Actions** as build/deployment source). The repository is currently private; a public repository is generally the easiest way to publish on free GitHub plans. Configure repository visibility separately under Settings → General → Danger Zone if desired.

## Weekly updates
The existing ChatGPT Friday literature task should research and verify 5–10 new unique relevant papers each week and update `papers.json` in the default branch through the connected GitHub integration. On every commit to `papers.json`, the included GitHub Actions workflow deploys the site automatically once Pages is enabled.

## Data contract
`papers.json` contains `last_updated` (YYYY-MM-DD or null) and a cumulative `papers` array. Each object has `title`, `doi`, `authors`, `journal`, `published` (first-online date), `issue` (Friday YYYY-MM-DD), `tags`, `findings`, `relevance`, `gaps`, `q1_verified` (boolean), and optionally `q1_source` (category/ranking year). Preserve every prior entry rather than replacing the feed each week.

### Quality and integrity
- Confirm DOI and dates using scholarly sources. No invented papers, summaries or journal quartiles.
- Only call a paper Q1 when verified against an identified ranking, category and year.
- Research gaps are analyst interpretation, not author claims.
- Normalize DOIs case-insensitively and exclude previously archived papers.
- Keep the entire prior archive for searchability.

The webpage uses the JSON feed and has no dependency on the ChatGPT UI.
