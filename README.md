# sitianlu.github.io

This site only holds the file Apple asks for so that one personal iOS app
(VisionClaw, for Meta glasses) can be opened through an HTTPS link:

- `.well-known/apple-app-site-association` — names the app and the `/visionclaw` path
- `visionclaw/index.html` — what a browser shows if the link opens there instead
- `.nojekyll` — lets GitHub Pages serve the `.well-known` folder

Nothing here is secret.
