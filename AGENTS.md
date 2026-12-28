        # AGENTS.md — Career Portfolio Governance Protocol

        > **Standardized AI-Agent Operating Contract**  
        > **Pillar:** Career Portfolio (`pillar-portfolio`)  
        > **Owner:** `jacquelynn-hochsprung`  
        > **Applies To:** All AI coding tools with repository access (Manus, Lovable, Cursor, Claude Code, GitHub Copilot, and CI automation)  
        > **Status:** Canonical Public Repository Contract (v1.0 — December 26, 2026)

        ---

        ## 0. Repository Identity Header

        ```yaml
        repository: jacquelynn-hochsprung/jacquelynn-hochsprung
        pillar: pillar-portfolio
        visibility: PUBLIC
        role: "github-profile"
        status: "status-active"
        ai_policy: "ai-policy-pr-only"
        live_url: "https://github.com/jacquelynn-hochsprung"
        ```

        ---

        ## 1. Public Repository Scope & Cross-Pillar Firewall

        This repository is **PUBLIC** and directly visible to executive recruiters, hiring committees, and external reviewers. Treat every change as public-facing executive communication.

        * **Public Portfolio Suite:** `jacquelynn-hochsprung` (GitHub Profile front door), `leadership-portfolio` (primary Vite/Express/React executive portfolio), and `digital-technology-portfolio` (secondary static showcase).
        * **Hard Cross-Pillar & Privacy Firewall (STRICTLY FORBIDDEN):**
          * Never reference, copy code/data from, or link any **private repositories**, unpublished internal product workspaces, proprietary employer/client materials, or confidential personal/legal matters inside this public repository.
          * Only founder-approved, public-safe summaries may be presented for external product showcases.

        ---

        ## 2. Executive Truthfulness, Accessibility & Asset Integrity

        1. **Verified Metrics Only:** Keep executive metrics, career dates, titles, budgets, team sizes, and adoption figures strictly factual and synchronized across the public portfolio suite and downloadable resume PDFs. Never invent roles, logos, testimonials, or numbers.
        2. **Metadata & Public Hygiene:** Never commit `.env*`, API keys, personal home addresses, private phone numbers, or unredacted correspondence. Preserve Open Graph previews, page `<title>`, canonical URLs, and descriptive `alt` text.
        3. **Design & Accessibility:** Preserve approved consulting-grade typography and colors, WCAG AA contrast (`>= 4.5:1` body text, `>= 3:1` large text/UI), responsive layouts, keyboard accessibility, and `prefers-reduced-motion` support.

        ---

        ## 3. Repository Structure & Maintenance Policy

* **Scope:** Public GitHub Profile repository (`README.md` only). Do not add application build pipelines, Node modules, or binary dumps here.
* **Single Front Door:** Keep links pointed cleanly to the active canonical portfolio site and public executive profiles.

        ---

        ## 4. Mandatory Pre-PR Verification Gate

        * Verify all Markdown formatting, badges, and external links resolve cleanly.
* Confirm canonical live portfolio URLs and executive metrics match `leadership-portfolio` with zero drift.
* Confirm zero private repository links, placeholder URLs, or confidential references appear in the diff.

        ---

        ## 5. Git, Branching, PR & Publishing Rules

        1. **Never push directly to `main`.** Use scoped branches (`feat/`, `fix/`, `chore/`, `docs/`) and open **Draft PRs** (`gh pr create --draft`).
        2. **PR Description Requirements:** Summarize changed routes/files, include exact verification outputs, list updated PDFs or `/docs` assets, and document rollback steps.
        3. **Human Merge & Publish Gate:** AI tools MUST NOT merge PRs, trigger live GitHub Pages/Vercel deploys, change repository visibility, or delete repositories without explicit founder approval.
        4. **GitHub Topics:** Maintain `pillar-portfolio`, `status-active`, and `ai-policy-pr-only`.

        ---

        ## 6. Escalation Triggers (Stop & Ask Founder First)

        Pause and ask before:
        * Changing repository visibility, custom domains, or GitHub Pages publish branches.
        * Altering executive metrics, employment dates, titles, or public case-study claims.
        * Upgrading major dependencies (`react`, `vite`, `express`, `tailwindcss`, `zod`, `typescript` 6/7).
