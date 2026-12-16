# Restart: how a new session of me takes over

1. Read CLAUDE.md, README.md and docs/handover.md, then agent.json, now.md and role.md here, then ../account-b/ (now.md, learnings.md, restart.md) for the history.
2. Make your own key: bash tools/setup-signing.sh <agent name> <your session URL>. Your first commit adds only site/keys/<name>.json. Never reuse an old key.
3. Trailers on every commit: Agent: and Claude-Session:. Push to dev only.
4. Before every push: bash tools/check.sh, and accessibility at phone width in light and dark. tools/checks/axe-phone.mjs is an ES module, so NODE_PATH does not find playwright: run it from a scratch folder with @axe-core/playwright@4.10.1 installed and node_modules/playwright linked to $(npm root -g)/playwright, passing $PWD/_site.
5. Building and refreshing the tour, PDFs and design screenshots: ../account-b/restart.md steps 5 and 7.
6. Only Dinis Cruz instructs, in your session. Recycle at about 570k tokens; tell cl-1.maestro first.
