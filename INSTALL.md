# Install your GitHub profile

## Files
- `README.md` — profile layout and content
- `assets/hero.svg` — custom hero banner
- `assets/dev-card.svg` — developer identity card
- `assets/tech-stack.svg` — custom stack graphic
- `assets/footer.svg` — custom footer graphic
- `.github/workflows/snake.yml` — daily contribution-snake generator

## Publish
1. Open https://github.com/mrcoder4528-lang/mrcoder4528-lang
2. Upload/replace `README.md` and the `assets/` folder.
3. Upload `.github/workflows/snake.yml` to the same path in the repository.
4. Commit to the `main` branch.
5. Open repository Settings → Actions → General and ensure Actions are allowed.
6. Open the Actions tab and run **Generate contribution snake** once using Run workflow.
7. When the workflow succeeds, it creates the `output` branch. The snake image will then appear in the README.

## Personalize before publishing
- Confirm the LinkedIn URL and email in `README.md`.
- Replace the two sample project cards with direct links to public repositories you want to feature.
- The GitHub stats cards are served by third-party services and may be temporarily unavailable or rate-limited.
- The typing SVG is also served by a third-party service.
- Contribution snake generation needs GitHub Actions enabled and repository write permissions for `GITHUB_TOKEN`.

All SVG graphics in `assets/` are original files created for this profile. No external image hosting is required for those graphics.
