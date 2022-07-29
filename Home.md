# Welcome to the ReactStudy wiki!

## Environment

Is just a simple react repository. Clone it and run it with `npm run start`

## GitHub pages

This repo is using `gh-pages`. Here're the steps I've followed:

1. Install `gh-pages` npm package.
2. Set the url: `https://jjalvarezl.github.io/ReactStudy/`
3. As far as this project is using `react-router`, I've to put the `PUBLIC_URL` inside the `BrowserRouter` component inside App.tsx:

```Jsx
...
<BrowserRouter basename={process.env.PUBLIC_URL}>
...
```
