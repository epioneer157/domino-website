# Domino Words website

Marketing, support, privacy, terms and moderated feature voting. Built with Vite and Netlify Functions; feedback uses Netlify Identity and Blobs, private support uses Netlify Forms.

- `npm ci`, `npm run build`, `npm test`.
- Enable Netlify Identity with open registration and required email confirmation. Set site-specific `DOMINO_REVIEWER_EMAIL` to the authorized moderator email. Enable Forms detection for `domino-support` and configure notifications for the support inbox.
- Production feedback is separated from preview feedback.
