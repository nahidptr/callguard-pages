# Call Guard: privacy policy and support pages

The two public pages App Store Connect asks for. This repo holds **only these pages**, never
the app's code.

- `index.html` is the Support URL.
- `privacy.html` is the Privacy Policy URL.

Live at https://nahidptr.github.io/callguard-pages/ (Pages deploys `main` from the root).
Edit, commit and push; Pages redeploys in about a minute.

## How it was published

1. Create an empty **public** repo named `callguard-pages` on github.com. Pages needs public on a
   free account.
2. Push this folder:
   ```bash
   git remote add origin https://github.com/<user>/callguard-pages.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages → Build and deployment → Deploy from a branch →
   `main` / root**.
4. After a minute, the pages are at:
   - Support URL: `https://<user>.github.io/callguard-pages/`
   - Privacy Policy URL: `https://<user>.github.io/callguard-pages/privacy.html`
5. Turn **Issues** on (repo Settings → General → Features). The support page sends questions
   there.
