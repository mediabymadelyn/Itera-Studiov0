# Itera Studio

Itera Studio is an AI-assisted reference search for artists. Type what you
need, like "dramatic lighting on face," and Itera returns real, credited
artworks and photographs. It never generates images and trains no model.

Every result shows its image, title, creator, source, license and a link to
the original.

Built as a senior comprehensive project (comps) in computer science at
Occidental College, 2026.

## Paper and research data
- **Paper:** [itera-studio-paper](https://github.com/mediabymadelyn/itera-studio-paper),
  the LaTeX source of the comps paper, with a copy of its data.
- **Data in this repository:** [data/README.md](data/README.md) lists the
  SUS survey answers, the 40-image model comparison and the lighting
  evaluation.

## Sources
| Source | What Itera shows |
|---|---|
| [Metropolitan Museum of Art](https://metmuseum.github.io/) | Public-domain (CC0) works only |
| [Art Institute of Chicago](https://api.artic.edu/docs/) | Public-domain (CC0) works, shown from their Wikimedia Commons copies |
| [Unsplash](https://unsplash.com/documentation) | Photos under the Unsplash License, credited to the photographer |

Copyrighted museum works are never shown. Itera also looks up
[Wikidata](https://www.wikidata.org/) to find museum works by artists and
movements known for dramatic light.

## How a search works
1. **Read the search.** Rules find the subject, action, setting and
   lighting. Longer searches are also rewritten by Llama 3.3 70B, which can
   suggest how a museum catalog might word the search.
2. **Search the sources** in parallel. Lighting searches also draw on a
   library of museum works already judged for their lighting, and a few
   labeled searches broaden who appears in the results.
3. **Normalize** every result into one shared format, then remove
   duplicates and anything without an image, credit or open license.
4. **Look at the images.** Gemini 3.8 Flash rates each image as a wrong,
   partial or full match and describes its light, color and up to three
   categories. Fixed rules turn the light description into a lighting
   score from 0 to 5.
5. **Choose and arrange** the results: Best matches (up to 12, with places
   for museum works and one work per artist), then More results.

If a model is slow or missing, rules take over, so search still works.
Saved images and collections stay in your browser; nothing is sent to a
server.

## Running Itera
Requires Node.js 22 (developed on 22.23.3) and npm.

```
git clone https://github.com/mediabymadelyn/Itera-Studiov0.git
cd Itera-Studiov0
npm ci
```

Create `.env.local` in the main folder. Never commit it.

```
UNSPLASH_ACCESS_KEY=your_key
HUGGINGFACE_API_KEY=your_key
GEMINI_API_KEY=your_key
ENABLE_LLM_QUERY_LAYER=true
```

Keys come from Unsplash Developers, Hugging Face and Google AI Studio. The
Met, AIC and Wikidata need no key. Gemini and Hugging Face may charge for
use, and one search can send up to 40 images to Gemini. Without any keys,
Itera still searches the Met and AIC using rules only.

Then run `npm run dev` and open http://localhost:3000. For a production
build, run `npm run build`, then `npm run start`.

## Checks and scripts
| Command | Purpose | Needs keys? |
|---|---|---|
| `npx tsc --noEmit` | Type check | No |
| `npm run check:parsing` | Tests how 17 example searches are read | No |
| `npm run eval:validate` | Checks the lighting evaluation's labels | No |
| `npm run eval:provenance` | Confirms each evaluation work's source and license | No |
| `npm run eval:run` | Sends the 38 evaluation works to Gemini, 3 times each | Gemini |
| `npm run eval:report` | Writes a report for the latest evaluation run | No |
| `npm run build:museum-library` | Rebuilds the pre-judged museum library | Gemini |
| `npm run build:palettes` | Rebuilds the home page's featured palettes | No |

## Code overview
| Folder | What it holds |
|---|---|
| `app` | Pages (search, About, Saved) and server endpoints (`app/api`) |
| `components` | Interface pieces: cards, filters, image viewer, saving |
| `lib/search` | Reading the search, the vision check, ranking and selection |
| `lib/sources` | One adapter each for the Met, AIC and Unsplash |
| `lib/types` | The shared result format, `ArtworkResult` |
| `lib/saved` | Saved images and collections in the browser |
| `lib/data` | Generated data: museum library, featured palettes |
| `scripts`, `data` | Checks, data builders and evaluation data ([data/README.md](data/README.md)) |

A search enters at `app/api/search`, and `lib/search/searchAll.ts`
coordinates each step above. Every adapter returns an `ArtworkResult`, so
the interface never sees a source's raw response.

To add a source, first confirm its license, whether AI may view its images,
and whether images may be hotlinked. Then write an adapter that returns
`ArtworkResult`, add it to the searches in `lib/search/routeQuery.ts` and
`lib/search/searchAll.ts`, and add its image host to
`lib/sources/imageHosts.ts`.
Project rules for contributors are in [AGENTS.md](AGENTS.md).
