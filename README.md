# actuallyfreepdfeditor

A PDF editor that is actually free. No account, no upload, no watermark, and no
"free trial" that asks for a card at the download step.

**[Try it at actuallyfreepdfeditor.com](https://actuallyfreepdfeditor.com)**

![The editor with a sample agreement open: one line of text being edited, a highlighted sentence and a typed signature](docs/images/screenshot.png)

Your file is opened with [pdf.js](https://mozilla.github.io/pdf.js/), edited in
memory, and written back out with [pdf-lib](https://pdf-lib.js.org) — all inside
your own browser tab. Nothing is sent to a server, because there is no server.

## What it does

| | |
|---|---|
| **Edit text** | Click any line of the PDF's own text and retype it. The original glyphs are removed from the page's content stream — not covered — so the old wording can't be selected, searched or copied out of the result. |
| **Find & replace** | Across every page and everything you've added, as one undo step. Same removal guarantee as above. |
| **Add text** | Click anywhere and type. Font, size, weight, slant, colour and alignment. |
| **Signature** | Draw it, type it in a script face, or upload a photo — a near-white background is knocked out automatically so it doesn't land as an opaque rectangle. |
| **Highlight** | Drag over a passage; colour and opacity are adjustable. |
| **White-out** | Drag over anything you'd rather not keep. It is painted over in the exported file, not merely hidden. |
| **Draw** | Freehand pen, with colour and stroke width. |
| **Shapes** | Rectangles, ellipses, lines and arrows; stroke colour, width and optional fill. |
| **Page numbers** | `1`, `Page 1 of N`, `1 / N`, or Bates (`ABC000123`) in any corner, optionally skipping the cover page. |
| **Images** | Drop a picture onto a page. |
| **Pages** | Reorder, rotate, duplicate and delete. |
| | Undo/redo throughout (`⌘Z` / `⇧⌘Z`), zoom, fit-to-width, and a thumbnail rail. |

Everything is flattened into the page content stream on export, so the result
looks the same in every reader and can't be undone by one that ignores
annotations.

## Running it

```bash
npm install
npm run dev          # http://localhost:3000
```

## Verifying it

```bash
npm run type-check
npm run verify:geometry   # export coordinate maths, checked against pdf.js
npm run verify:text-edit  # edit-text really removes glyphs, and nothing else moves
npm run verify:posts      # the blog precheck, applied to hand-written posts
npm run verify:redaction-check  # checker fixtures + the redact round-trip (browser; see header)
npm run verify:blog       # pipeline gates, prechecks, RSS parsing, ISO weeks
npm run verify:e2e        # full browser run-through (see script header for setup)

# Author + reviewer on one brief, offline. Nothing is written or committed.
ANTHROPIC_API_KEY=... npm run blog:draft -- --sample
```

`verify:geometry` is the one worth knowing about. Annotations are stored in the
coordinate space of the page *as displayed*, so the exporter has to undo each
page's rotation when it writes them back. The script stamps text at a known
position on pages at `/Rotate` 0, 90, 180 and 270, exports, and reads the glyph
positions back out with pdf.js — all four land within 0.5 pt of target.

### How editing existing text works

PDFs don't store paragraphs; they store "draw these glyphs here" operators. So
an edit has two halves:

1. **On screen**, pdf.js's text layer is grouped into lines. Clicking one turns
   it into an ordinary text box set in the nearest standard face (embedded
   fonts are nearly always subset, so they can't set new wording), at the same
   size, baseline and sampled colour, with the old line painted out behind it.
2. **On export**, `lib/text-edit/remove-text.ts` replays the page's content
   stream with a small text-state interpreter, drops each glyph whose centre
   falls in the edited region, and puts a positioning adjustment of exactly
   that glyph's advance in its place — so the rest of the line doesn't move.
   Everything it doesn't touch is copied byte for byte.

When it can't vouch for a region — unknown font widths, text inside a form
XObject, invisible OCR text over a scan — it falls back to painting the old
line out, as the preview does. The failure mode is "covered", never "shifted".

## Redaction, and checking a redaction

`/redact` (formerly `/extract`, which 308-redirects) finds fixed-format
personal data, lets you tick what goes, rebuilds each affected page as an image
so the text is gone, and re-reads the output to prove it. The same workspace
still exports text and tables and runs OCR.

`/check-redaction` takes any PDF, redacted by anything, and looks for text that
can still be pulled out (`lib/redaction-check/check.ts`): flat pixels where the
text layer says there are glyphs, unapplied `Redact` annotations, comment-type
boxes over text, text in earlier incremental revisions, plus metadata,
attachments, form values and bookmarks as warnings. A failing file can be
handed to `/redact` with the recovered strings listed for review, and
`/redact`'s output can be handed back for a second opinion — in memory, never
uploaded (`lib/redaction-check/handoff.ts`).

## How it fits together

```
lib/
  types.ts          document model + the display-space convention
  editor-state.ts   reducer, undo/redo
  export-pdf.ts     flattening to a new PDF (one transformation matrix per page)
  fonts.ts          text metrics shared by the preview and the exporter
  pdf-document.ts   pdf.js loading and page rendering
  session-storage.ts  localStorage + IndexedDB, with a 24-hour lifetime
  text-edit/        existing-text editing: line detection, content-stream
                    tokenizer, glyph removal, font metrics
  extract/          text layer, OCR, tables, PII patterns, flattening redaction
  redaction-check/  the checker, metadata stripping, the /redact handoff
components/
  editor/           the app
  base/ application/ foundations/   Untitled UI React (MIT), vendored
```

Text metrics live in exactly one place so the on-screen baseline and the
exported baseline are computed from the same ascent and descent numbers rather
than each guessing at line boxes.

## The guides

`/blog` is a static, statically-generated section: posts are markdown with
frontmatter in `content/blog/posts/`, rendered with Article and BreadcrumbList
JSON-LD, plus HowTo on procedural articles. Related posts and prev/next links
are computed in code from tag overlap and date order, never generated, so a
broken internal link is not a failure mode.

Guides are reachable from the landing page, from inside the editor chrome, and
from the blog's own header and footer.

### The weekly pipeline

`/api/cron/blog` runs on a Vercel cron once a week and can publish up to three
posts. The design premise is one line long:

> The trend selects the topic. The trend never appears in the title.

A trending query tells you which group of people is about to be handed a PDF
they need to do something to. The article addresses that document task, phrased
as the evergreen query the person actually types. Every article has to pass the
18-Month Test — still accurate and useful in eighteen months with no edits — or
it is discarded.

The stages, and what guards each one:

| Stage | What happens | What keeps it honest |
|---|---|---|
| Signals | Trends RSS, News RSS, a seasonal calendar, an evergreen backlog | Feeds are optional by construction; the calendar and backlog are the floor |
| Brief | One call, over-generates candidates | Must argue the 18-Month Test and name an honest limitation |
| Author | One call per brief, structured output | Capability manifest in the prompt |
| Precheck | Word count, capability set difference, CTA count and placement, banned phrases, slug collision, year-in-title, heading shape | Pure code. Free, objective, runs before any reviewer call |
| Review | Independent call, fresh context | Receives the finished article and the ground truth. Not the brief, not the signal, not the author's reasoning — there is no parameter for them |
| Gate | Publish or discard | Computed in code from the reviewer's scores, never read off a verdict field a model wrote |
| Commit | One atomic commit, or none | PR mode by default |

A failing draft is **discarded, never revised**. Revision loops are how a
pipeline talks itself into publishing what the reviewer already rejected.
Shipping two posts in a week is a fine outcome; shipping a bad third is not.

Three independent layers stand between the blog and a claim the editor cannot
back: the capability manifest in the author prompt, the set-difference precheck,
and the reviewer's `CAPABILITY_CLAIM` blocker. `lib/blog/capabilities.ts` is
written against the source and changes in the same commit as any feature.

Run logs are committed to `content/blog/_runs/`, so git history is the audit
trail — every week's decisions sit next to the posts they produced.
`/blog/ops?k=$OPS_TOKEN` renders them as a table.

Set it up with `.env.example`. Leave `AUTO_MERGE=false` for the first month:
runs open a PR instead of committing, and reading a few of those is how you find
out what your prompts actually do.

## Deploying

The project is linked to Vercel and deploys on every push to the production
branch. `vercel.json` registers the weekly cron.

The cron endpoint and the ops dashboard both **fail closed**: with `CRON_SECRET`
and `OPS_TOKEN` unset they refuse every request. That is the intended state for
a fresh deployment — the site is fully functional and the pipeline is simply
dormant, spending nothing, until you set:

| Variable | Needed for |
|---|---|
| `ANTHROPIC_API_KEY` | the agents |
| `GITHUB_TOKEN` | committing posts back (fine-grained PAT, `contents:write` + `pull-requests:write`, this repo only) |
| `GITHUB_REPO` | `HalfMillennium/actuallyfreepdfeditor` |
| `CRON_SECRET` | the weekly trigger — Vercel sends it as `Authorization: Bearer` |
| `OPS_TOKEN` | `/blog/ops?k=…` |
| `DIGEST_WEBHOOK_URL` | optional Slack/Discord digest |

Leave `AUTO_MERGE=false` to start. See `.env.example` for the rest.

## Privacy

The document never leaves your machine. To make a refresh non-destructive the
app keeps your working session in the browser itself — annotations and
preferences in `localStorage`, the document bytes in `IndexedDB` — scoped to
that one browser and dropped automatically after 24 hours. Clearing site data,
or pressing **Close document**, removes it immediately.

## Built with

[Next.js](https://nextjs.org) ·
[Untitled UI React](https://www.untitledui.com/react) (MIT) ·
[Tailwind CSS](https://tailwindcss.com) ·
[pdf.js](https://mozilla.github.io/pdf.js/) ·
[pdf-lib](https://pdf-lib.js.org) ·
[signature_pad](https://github.com/szimek/signature_pad)

The Untitled UI brand ramp is re-anchored on this project's palette in
`styles/theme.css`.

## Brand

The logo pack lives in `public/brand/` — the folded-page mark with an I-beam
cursor, in gradient, mono-ink and mono-white; the full lockup in ink, white,
mono and type-only; and the rounded app icon. The wordmark's type is outlined
(Inter Display SemiBold, with "free" in Bold), so nothing depends on a webfont.
`brand/build.py` is the generator that produced the pack, and
`brand/preview-sheet.png` is the reference sheet.

Brand colours: vermilion `#E8431C`, orange `#F07A1D`, amber `#F5B32B`, ink
`#17130F`.

One deliberate divergence: gradient-filled *text* in the product stops at
`#ED7022` rather than running all the way to amber. The full ramp reaches
1.85:1 against white, which is fine for a logotype — WCAG exempts them — but
the landing headline is a sentence people have to read, and ending early keeps
every letter at or above 3:1 for large text.
