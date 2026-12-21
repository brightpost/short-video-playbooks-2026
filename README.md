
# Short-Form Video Ranking Signals, Hooks and Compliance by Industry (December 2026)

A practitioner dataset from **[BrightPost](https://brightpost.io)**, a Toronto-area social media and paid-ads agency, describing what short-form video platforms (TikTok, Instagram Reels, YouTube Shorts, Facebook Reels) reward for seven local-business categories, plus compliance notes for Canada and the United States.

- **Canonical record and DOI:**  [10.5281/zenodo.25468044](https://doi.org/10.5281/zenodo.25468044) (technical report PDF + data)
- **Author:** Jacky Lin, BrightPost
- **Licence:** CC BY 4.0
- **Also on Hugging Face:** [Brightpostio/short-video-playbooks-2026](https://huggingface.co/datasets/Brightpostio/short-video-playbooks-2026)

## Industries
Clinics & med spas · Dental clinics · Restaurants & cafés · Construction & renovation · Online stores · Factories & manufacturers · Home-based sellers

## Files
| File | Rows | Contents |
|---|---|---|
| `platform-signals.csv` | 28 | industry × platform: best length, top ranking signals, notes |
| `hooks.csv` | 53 | industry, opening-hook pattern, example line |
| `short-video-playbooks-2026-12.json` | 7 | full playbooks: formats with shot-by-shot beats, pacing, captions, audio, calls to action, what to avoid, compliance, sources |

## Method
Each playbook was compiled on 19 Dec 2026 by a large language model with live web search under a fixed JSON schema, with sources recorded per industry. BrightPost's video planning system uses these playbooks to choose formats, write hooks and captions, and set platform-specific length rules. See the technical report on Zenodo for details.

## Cross-industry findings
- Completion/re-watch rate, saves and shares (especially DM sends) outweigh likes.
- The first 1–2 seconds decide distribution: show the result, ask the customer's exact question, or start mid-action.
- Original audio and the owner's own voice beat stock music; trending sounds help only early in a trend.
- On-screen text and spoken keywords act as search metadata.
- In regulated sectors, education, process and team content outperform testimonials and outcome claims, and stay compliant.

## Limitations
Compiled from public sources, not controlled experiments; platform behaviour changes often. Compliance notes are not legal advice.

## Citation
```
Lin, J. (2026). Short-Form Video Ranking Signals, Hooks and Compliance by Industry: A Practitioner Dataset for Local Businesses (December 2026). BrightPost. https://doi.org/10.5281/zenodo.25468044
```

More: [brightpost.io/industries](https://brightpost.io/industries) · [brightpost.io/toronto](https://brightpost.io/toronto)
