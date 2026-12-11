# Monthly Budget — Income & Expenses

A static Progressive Web App (PWA) for tracking monthly income and expenses. It can be installed on a phone and shared using its hosted HTTPS link.

## Publish the app

Push these files to the repository's `main` branch. The GitHub Actions workflow in `.github/workflows/deploy.yml` publishes the app to GitHub Pages. In the repository, open Settings → Pages and select **GitHub Actions** as the source. When the workflow succeeds, open the Pages URL on your phone to use the app. On Android Chrome, tap **Install** or choose **Install app / Add to Home screen** from the browser menu. On iPhone, use Safari's Share menu and choose **Add to Home Screen**.

## Share the app

Send the published HTTPS URL, or tap **Share** in the app. Anyone who opens the link can install it on their phone.

## Where records are stored

Records are stored separately in each phone's browser. Sharing the app link does not share personal income or expense data, and records do not sync between phones. Clearing the browser's site data may remove its saved records.
