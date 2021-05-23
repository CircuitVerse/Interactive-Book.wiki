Interactive Book uses [Just The Docs](https://pmarsceill.github.io/just-the-docs/) Gem and many other plugins to deliver rich content to our audience. Interactive Book is primarily hosted on GitHub Pages configured on the sub-domain [learn.circuitverse.org](https://learn.circuitverse.org).

GitHub Pages uses the root of `gh-pages` branch as the source for serving the generated builds. `gh-pages` is a deploy-only branch and read-only. Changes on this branch will always gets override with the new changes done by our [Deployment Workflow](https://github.com/CircuitVerse/Interactive-Book/actions/workflows/deploy.yml) using GitHub Actions.

Interactive Book Deployment Workflow generates a fresh Jekyll build and force-pushes our `gh-pages` branch every time, when there is a commit on `master` branch.

![Deployment Graph](https://user-images.githubusercontent.com/22657113/119259624-b3506b00-bbec-11eb-8b0f-b6baebc62916.jpg)