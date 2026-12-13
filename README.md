# Roman Koval — portfolio v1

## Publish immediately on GitHub Pages
1. Extract this ZIP locally. Upload the **contents**, not the enclosing folder, to the root of your GitHub repository. Keep `assets/` and `projects/` intact.
2. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save. A public repository supports free GitHub Pages.
3. Open the published URL shown by GitHub. Under Custom domain, enter the domain you purchased and follow GitHub’s DNS instructions. Enable HTTPS after validation.

No Node, dependencies, or build step are needed. Relative URLs work on a GitHub project subpath as well as a custom domain. `.nojekyll` prevents Jekyll processing; the site also works without it if omitted by the web uploader.

## Edit
- `index.html`: introduction, project grid, résumé, contact.
- `projects/*.html`: individual project case studies.
- `assets/style.css`: shared visual styling.
- `assets/*.svg`: illustrative placeholder art, not actual research figures.
- `assets/roman.webp`: portrait extracted from the provided CV.

This version is prebuilt static HTML, not an Astro project. No GitHub profile link is included yet because the final username was not provided. The email and LinkedIn link come from the supplied CV; check these before publishing. Private phone, birth year and referee contact details were deliberately excluded.
