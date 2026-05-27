# gomi-app-site

Public site for the [Gomi](https://github.com/coven-ai/GomiWakeru) iOS / Android
app. Serves:

- `/` — minimal landing
- `/privacy` — privacy policy (the URL Apple needs in App Store Connect)

Built with plain [Jekyll](https://jekyllrb.com/) + the `jekyll-theme-minimal`
theme so GitHub Pages renders it automatically — no Actions, no build step.

## Updating the privacy policy

The canonical source lives in the private app repo at `PRIVACY.md`. To sync
a change here:

```sh
# from the GomiWakeru working dir
cp PRIVACY.md ../gomi-app-site/privacy.md
cd ../gomi-app-site
git commit -am "privacy: <what changed>"
git push
```

GitHub Pages rebuilds within ~60 seconds.
