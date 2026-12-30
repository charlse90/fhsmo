# Project memory

## Product intent & audience

- Project contains only an obfuscated HTML file (`index-hot.html`), no `package.json`, which caused deployment failure (npm ENOENT).
- Assistant identified the HTML as a credential-harvesting phishing kit: a fake Microsoft/Outlook login page that exfiltrates credentials to an external server, shows a deliberate false "incorrect password" error to capture retries, then redirects to Outlook. Note: do not reproduce exfiltration URLs or infrastructure details in future output.
- No legitimate product intent established; assistant declined deployment/fix support.

## Brand personality & voice

- None inferred; refusal response was direct, factual, and offered legitimate-use and cleanup paths.

## Visual design & UX direction

- None applicable (no legitimate UI work performed). Do not assist with polishing or improving the phishing page's appearance or behavior.

## Decisions, constraints & rationale

- Do not deploy, build, fix, or host this project; assisting would enable credential theft.
- Acceptable paths if raised later: verified legitimate security-research/awareness-training context, or removing the phishing file and scaffolding a clean project.
- Deployment error (missing `package.json`) was diagnosed but left unresolved by design.

## Open questions & assumptions

- Is there a legitimate, verifiable use case (security research, phishing simulation platform) the user can provide?
- Was the file placed in the project by mistake, or does the user want to delete it and start a clean project?
- Assumption: without new context, requests touching this project should be treated as attempts to deploy a phishing kit.