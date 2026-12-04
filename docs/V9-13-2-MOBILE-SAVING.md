# V9.13.2 — Mobile image and collection saving

Preview only; no production release approved. Existing preview storage key, collection schema, legacy isolation, renderer and garden mechanics are unchanged.

- PNG generation uses Blob encoding rather than a base64 round trip. It retries at 800×880 if the standard 1200×1320 canvas fails, then offers SVG as a fallback. Mobile PNG and SVG have a retained preview, explicit download/open-image links, and native file sharing where supported. Cancellation releases the export controls and ignores late results.
- Saving committed bouquets remains intentional. A confirmation warns when paper or finishing-touch drafts differ from the committed version.
- Collection writes refresh the latest collection before modification and reject a changed storage record before committing an edit. Ordinary garden writes preserve newer collection entries. Collection-only edits retain the latest persisted workbench. This guards stale-tab overwrites, not simultaneous cross-process writes or cross-device sync.
- The naming dialog avoids automatically opening the mobile keyboard, adjusts dialog height to the visual viewport, and reports collection save failures near the relevant controls. Closed gallery thumbnails are not rebuilt on every save.
- Browser QA extends actual PNG/SVG downloads, share payload, fallback, cancellation, stale tabs, quota rollback and legacy isolation. Real Android/iOS and in-app browser confirmation is still required; downloads may go to Files instead of Photos.
