# Marketing Studio Uber — Interactive Demos

Four standalone interactive prototypes for the Marketing Studio Uber design exploration. Each demo is a single self-contained HTML file that runs in any modern browser — no server, no build step.

## Live demos

Once GitHub Pages is enabled for this repo, the demos are available at:

- **Landing page:** `https://<username>.github.io/<repo>/`
- **Marketing Studio Uber:** `https://<username>.github.io/<repo>/marketing-studio-uber.html`
- **IA Views Matrix:** `https://<username>.github.io/<repo>/ia-views-matrix.html`
- **Edit Workflow Components:** `https://<username>.github.io/<repo>/edit-workflow-components.html`
- **Pattern Wireframes:** `https://<username>.github.io/<repo>/pattern-wireframes.html`

## Enabling GitHub Pages

1. Go to the repo on GitHub → **Settings** → **Pages**
2. Under **Source**, select **Deploy from a branch**
3. Branch: `main`, folder: `/ (root)`
4. Click **Save**
5. Wait ~1 minute → your site is live at the URL shown at the top of the Pages settings screen

## Sharing in Slack or email

Once Pages is live, paste the URL directly into Slack, email, or any chat app. The link unfurls with a preview and opens the full interactive demo in the user's browser — no download required.

## Stack

- React 19 + TypeScript 6
- Tailwind CSS 3.4 + shadcn/ui + Radix UI
- Bundled to single HTML via Parcel 2.16 + html-inline
- Inline SVG icon system
- Token-based design system (see `CLAUDE.md` in the source repo)

## Local viewing

Clone the repo and open any `.html` file directly in Chrome, Safari, or Firefox. Everything runs locally with no dependencies.

```bash
git clone https://github.com/<username>/<repo>.git
cd <repo>
open index.html
```
