# Maths explainer site — design

## Purpose
A personal site where I take interesting results in mathematics, work through them until I understand them, and write that understanding up for other maths enthusiasts. Readers are curious people with some undergraduate maths, not specialists. Each write-up favours intuition and "why it is true" over formal completeness, but every proof step it gives must be correct.

## Decisions
- **Tool:** Quarto website (LaTeX maths, theorem/lemma/proof blocks with cross-references, optional embedded Python).
- **Hosting:** GitHub Pages, public repo `pokhiii/math`, served at `https://pokhiii.github.io/math/`. (`pokhiii.github.io` already exists, so the site lives under `/math`.)
- **Deploy:** `quarto publish gh-pages` from this machine (renders locally, pushes to the `gh-pages` branch). No CI to begin with.
- **Maths rendering:** KaTeX.

## Structure
```
_quarto.yml          site config: title, navbar, KaTeX, theme
index.qmd            home: what the site is, list of results
about.qmd            short "who / why"
results/
  aks-primality/
    index.qmd        the write-up
    figures/         any images or plots
docs/superpowers/specs/   design notes (excluded from render)
```
Each result is its own folder so it can carry figures and code. The home page lists results automatically (Quarto listing of `results/*/index.qmd`) with title, date, one-line summary.

## Write-up template (per result)
1. The statement, in one plain sentence and then precisely.
2. Why it is interesting / what came before.
3. Prerequisites, each with a short refresher or link.
4. The idea in brief (the one-paragraph intuition).
5. The full argument, broken into lemmas with Quarto `#lem-` / `#thm-` blocks.
6. Worked small example(s) with actual numbers.
7. What came after / further reading, with the source cited.

## First result: AKS "PRIMES is in P"
Source: Agrawal, Kayal, Saxena, *Annals of Mathematics* 160 (2004), primality_v6.pdf. Planned sections: warm-up (Fermat, binomial identity, Carmichael numbers); the algorithm, step by step; bound on r (Lemma 4.3); introspective numbers and the two groups; the lower and upper bounds and the contradiction; running time and later improvements. A small Python implementation run on small n is included as a worked example.

The write-up is produced by working through the paper together section by section; prose is drafted only after each section is understood.

## Out of scope for now
Comments, custom domain, analytics, interactive widgets, CI deploy.

## Done when
- `quarto preview` shows the home page and the AKS page with maths rendering.
- The site is live at `https://pokhiii.github.io/math/`.
