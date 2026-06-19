# GitHub Pages Deployment

This project is a static HTML/CSS/JS website. The root `index.html` redirects visitors to `landing/landing.html`, so GitHub Pages can open the landing page automatically.

## One-time setup

1. Create a new GitHub repository.
2. Upload or push all project files to the repository root.
3. Open the repository on GitHub.
4. Go to Settings > Pages.
5. Under Build and deployment, choose:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)
6. Click Save.
7. Wait until GitHub shows the published URL.

## Firebase settings after publishing

If login, register, Google sign-in, or database access is blocked on the live site, add the GitHub Pages domain to Firebase:

1. Open Firebase Console.
2. Select the project used in `firebase/firebase-config.js`.
3. Go to Authentication > Settings > Authorized domains.
4. Add your GitHub Pages domain, usually:
   - `your-username.github.io`
5. For Realtime Database, confirm the rules allow the expected read/write access for your demo users.

## Live URL format

For a normal project repository, the site URL will usually be:

```text
https://your-username.github.io/your-repository-name/
```

The root URL redirects to:

```text
https://your-username.github.io/your-repository-name/landing/landing.html
```

## Update/redeploy

After editing the site, push the updated files to the `main` branch. GitHub Pages redeploys automatically.
