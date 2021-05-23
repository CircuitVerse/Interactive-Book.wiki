Interactive Book uses [Just The Docs](https://pmarsceill.github.io/just-the-docs/) Gem and many other plugins to deliver rich content to our audience. Interactive Book is primarily hosted on GitHub Pages configured on the sub-domain [learn.circuitverse.org](https://learn.circuitverse.org).

GitHub Pages uses the root of `gh-pages` branch as the source for serving the generated builds. `gh-pages` is a deploy-only branch and read-only. Changes on this branch will always gets override with the new changes done by our [Deployment Workflow](https://github.com/CircuitVerse/Interactive-Book/actions/workflows/deploy.yml) using GitHub Actions.

Interactive Book Deployment Workflow generates a fresh Jekyll build and force-pushes our `gh-pages` branch every time, when there is a commit on `master` branch.

![Deployment Graph](https://user-images.githubusercontent.com/22657113/119259517-4d63e380-bbec-11eb-9256-9459ed6a4a80.jpg)