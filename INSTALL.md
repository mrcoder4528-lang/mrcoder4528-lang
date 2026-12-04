# Installation & publishing

1. Extract this ZIP. The extracted folder is `mrcoder4528-lang/`.
2. Open your existing profile repository: `https://github.com/mrcoder4528-lang/mrcoder4528-lang`.
3. Replace the repository contents with the contents of this folder, preserving the `.github/workflows/snake.yml` path.
4. Commit and push to the default branch (usually `main`).
5. In GitHub, open **Settings → Actions → General** and ensure workflows are allowed. The workflow requests only `contents: write` permission so it can publish the generated snake to the `output` branch.
6. Open **Actions → Generate contribution snake** and confirm the workflow completes. The snake will then render in the README. It is also scheduled to run daily.
7. Add verified project URLs in `README.md` where marked `add verified URL`. Do not leave placeholders in the public profile.

## Notes

- GitHub profile README display requires the repository name to match the username exactly: `mrcoder4528-lang`.
- GitHub stats, top languages and streak are fetched from third-party public widgets at render time. Their availability and rate limits are controlled by those services.
- The snake image is generated after the first successful Actions run; it is not bundled as a fake pre-generated contribution history.
- All local image paths in the README are relative to the repository root.
- The artwork is newly generated for this profile, not copied from the reference developer's assets.
