# Publish checklist (about 10 minutes)

1. Create an empty public repo on GitHub named `ai-architecture-patterns` under IndianaLozano
   (no README, no license; they're already here).
2. In this folder:

   ```bash
   git init -b main
   git add .
   git commit -m "v1.0: AI Architecture Patterns field guide"
   git remote add origin github-personal:IndianaLozano/ai-architecture-patterns.git
   git push -u origin main
   git tag v1.0 && git push origin v1.0
   ```

3. GitHub → repo → Settings → Pages → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)`.
   After 1–2 minutes the site is live at https://indianalozano.github.io/ai-architecture-patterns/
4. Repo → About (gear icon): add the site URL and topics: `ai`, `llm`, `software-architecture`, `agents`, `rag`, `mcp`.
5. Optional, for a permanent timestamped record: connect the repo to Zenodo (zenodo.org → GitHub)
   and create a GitHub Release. Zenodo gives the release a DOI.
6. LinkedIn: post from LINKEDIN_POST.md with a screenshot of the hero, link in the first comment.
   Then add the site to your profile under Featured.
