# Whose Hand Do You Prefer?

A two-pane poster companion for **Whose Hand Do You Prefer? The Steerability of Machine Aesthetic Judgment**, accepted to the NeurIPS Creative AI Track 2026, by Maya Ferrín, Jeffrey C. Chen, and Gary Cornwall.

## Open the website

Open [`docs/index.html`](docs/index.html) directly in a browser. The website needs no build process, packages, API keys, or internet connection for its images and interactions.

For a local web server, run from this repository:

```sh
python3 -m http.server 8000 --directory docs
```

Then visit <http://localhost:8000>.

## Experience

- The dark left pane introduces the paper, reports its key finding, includes the complete abstract in an expandable section, and presents author portraits, affiliations, and links.
- The larger right pane shows five human–machine pairs extracted from the paper. Visitors choose their preferred artwork, reveal its maker, inspect an enlarged view, and move between pairs. Each pair randomly places the original on the left or right at page load. Choices remain in memory only and disappear on reload.
- The results disclosure reports Table 3’s model-implied probabilities at the reference persona. These are published model results, not visitor statistics or live inference.
- The “Meet Maya” view features three portfolio illustrations with a gallery selector, enlargement, and prominent links to her website and Instagram.
- Mobile screens stack the panes. Native buttons, keyboard-operable tabs, visible focus indicators, live announcements, native dialogs, and reduced-motion support keep the interactions accessible.

## Files and editing

`docs/index.html` contains the markup, CSS, and JavaScript. All content and styling are editable in that one file. `docs/assets/` contains local artwork crops, portfolio images, and author portraits. `docs/paper.pdf` is the supplied paper.

The `pairs` array controls technique descriptions. The five corresponding `pair-N-human.png` and `pair-N-machine.png` files hold matched images. The `portfolio` array controls the artist gallery. Keep image provenance accurate when replacing assets. Pair choices and reveal states persist while navigating during one page session, and the page performs no vote collection, tracking, or backend requests.

## Sources and attribution

The paper and its first figure supply the abstract, affiliations, results, quotes, and test pairs. The provided PDF is `10_Whose_Hand_Do_You_Prefer_Th (2).pdf`; the paper record is <https://openreview.net/forum?id=ptWrsB5PBW>. The user-supplied OpenReview metadata lists CC BY 4.0. The interactive images are crops from Figure 1: human originals in the top row, generated counterparts in the bottom row. The crops remove figure labels and borders without altering the artwork. The source illustration limits each crop to approximately 354 × 354 pixels; use original experimental assets if larger scans become available.

Maya Ferrín created the human works. Nano Banana (Gemini 2.5 Flash Image) generated the machine counterparts from descriptions made by Gemini 2.5 Flash and reviewed by Maya. The page’s five matched examples demonstrate the corpus; they do not reproduce the full randomized 150-pair study design. The roughly six-fold result refers to odds, not a six-fold probability change. Table 3 reports truthful/swapped probabilities of 84%/67% for Gemma, 83%/41% for Mistral, and 92%/40% for Qwen. The study uses one artist and one generator and does not establish a general ranking across all art or models.

The separate portfolio gallery uses images from <https://mayaferrin.com>. Its descriptive scene captions are not verified artwork titles. These images are not represented as experimental stimuli. Portfolio artwork and author portraits retain their owners’ rights; the paper’s license should not be assumed to cover external portfolio assets.

Portfolio source images:

- Flower shop: <https://static.wixstatic.com/media/802591_9b5228be1e974e9f8a4724872eb2f3c8~mv2.jpg>
- Around the table: <https://static.wixstatic.com/media/802591_580427881c23436c9e814a86c97d2fdb~mv2.jpg>
- Street café: <https://static.wixstatic.com/media/802591_db0acd0dc8ca44bcb9efa1748cf6355a~mv2.jpg>

Portraits were downloaded from the user-provided LinkedIn image URLs for Maya and Jeff, and <https://grycrnwll.github.io/images/profile.jpg> for Gary. Local copies avoid expiring image URLs on the deployed page.

## Publish manually with GitHub Pages

The `docs/` directory is the canonical website source, ready for branch-based GitHub Pages hosting. All image and PDF paths are relative, so the website works under a repository URL without configuration changes. The `.nojekyll` file keeps it a plain static site.

1. Commit and push `README.md`, `.gitignore`, and the complete `docs/` directory to your GitHub repository.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select your publishing branch (usually `main`) and the **/docs** folder, then save.
5. Wait for GitHub’s Pages deployment to finish. The Pages settings will show the website URL.

Future changes go in `docs/index.html` or `docs/assets/`; commit and push them to the selected branch to update the site. No custom Actions workflow or build step is needed.

Official instructions: <https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site>.

The earlier `poster-site/` directory is retained locally as a legacy Sites checkout and ignored by the outer Git repository. Do not use it for GitHub Pages edits. Its nested Git metadata and Sites configuration are not needed for GitHub deployment. The existing private Sites preview is separate and has not been updated with Gary’s LinkedIn addition.

## Verification

The original page passed JavaScript syntax and local asset-reference checks. Browser checks covered the 1440px desktop layout and 390px mobile layout without horizontal overflow, preference selection and reveal, pair navigation and state retention, artwork enlargement, portfolio switching, and keyboard tab navigation. The GitHub Pages copy has also been checked for local asset references and Gary’s LinkedIn URL. GitHub publication is left to the repository owner.
