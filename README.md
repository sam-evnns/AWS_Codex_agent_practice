# AWS practice project

This small static site is used to practice deploying a GitHub repository with AWS Amplify.

## Build locally

Run these commands from the repository root.

```bash
npm ci
npm run build
```

Open `dist/index.html` in a browser to check the result.

## Deploy with Amplify

Connect the repository's `main` branch and use the repository root as the app directory. The build runs `npm ci` and `npm run build`, then publishes `dist`. The repository's `amplify.yml` specifies these steps and the output directory.

After deploying, open **Deployments** in the Amplify console and select the latest entry to check its build status and site URL.
