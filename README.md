# Feeling the Space

Project page for *Feeling the Space: Egomotion-Aware Video Representation for Efficient and Accurate 3D Scene Understanding* by Shuyao Shi and Kang G. Shin, University of Michigan, Ann Arbor.

Open `index.html` directly in a browser. The site uses plain HTML, CSS, a small playback script, and local images and video. There is no build step.

## Animated figure

The figure above the abstract uses `assets/teaser.mp4` on desktop and
`assets/teaser-mobile.mp4` on narrow screens, each with a matching WebP poster.
The page pauses the loop off screen and respects reduced-motion preferences.
The animation illustrates spatial reasoning using a simulated trajectory and scene geometry.

## Enable the Paper link

In `index.html`, change the opening tag `<a class="paper">` to the following, replacing `ARXIV_ID` with the actual identifier.

```html
<a class="paper" href="https://arxiv.org/abs/ARXIV_ID">
```

The stylesheet hides “Coming soon” when the link is present. Until then, leave the `href` attribute off entirely.

## Publish the site

1. Create an empty [GitHub repository](https://github.com/new) named `feeling-the-space` with no initial files. A public repository works with GitHub Free.
2. From this website directory, run the commands below after replacing `YOUR_USERNAME` with the repository owner's GitHub username.

   ```sh
   git add .gitignore .nojekyll README.md index.html style.css teaser.js assets/
   git commit -m "Add the Feeling the Space project page"
   git remote add origin https://github.com/YOUR_USERNAME/feeling-the-space.git
   git push -u origin main
   ```

3. In **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then **main** and **/(root)**. Save. See [GitHub's publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
4. Open the URL shown in Pages and check the images before sharing it. Future pushes to `main` update the page at the same address.

## Link from the paper

In the ICLR version, insert this block just before `\begin{abstract}` in `main.tex`. Replace the example URL with the verified Pages URL. The conditional hides the link in the template's anonymous mode.

```tex
\ificlrfinal
  \centerline{\small\hypersetup{hidelinks}Project page\quad\url{https://username.github.io/feeling-the-space/}}
  \smallskip
\fi
```

For a different template, use the `\centerline` and `\smallskip` lines in the public version with `hyperref` loaded.
