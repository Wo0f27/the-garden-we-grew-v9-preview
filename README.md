# A Garden Of Our Own — hosted V9.11 testing preview

Approved separate preview. Pinned source: [V9.11 release review](https://github.com/Wo0f27/the-garden-we-grew/tree/ca4ad52ae2e17967a9248fbc1f6ce88c398a6b8d) (source CI [passed](https://github.com/Wo0f27/the-garden-we-grew/actions/runs/46547412235)). This is not the original production garden.

## Hosting
In this repository only: Settings > Pages > Deploy from a branch > main > /(root) > Save. Intended URL: https://wo0f27.github.io/the-garden-we-grew-v9-preview/. Do not change the original repository's Pages settings. Public preview is not access-controlled; noindex is advisory only.

## Isolation
The hosted copy reads/writes only the V9 preview localStorage key, never the original production key. Legacy migration intentionally disabled in this copy. Both project sites share a GitHub Pages origin, so browser-wide clearing of site data can affect both; use the preview's own reset instead. Original personalized copy, renderer, mechanics, assets and notices preserved. No production changes. First visit starts fresh unless preview data already exists. Browser/device local storage, no cloud sync.

## Validation
Source QA passed; this repository repeats model/Chromium coverage with additional legacy access guards. Actual phone saving and visual review remain required. Peach GIF is the existing remote reference, not newly imported artwork.
