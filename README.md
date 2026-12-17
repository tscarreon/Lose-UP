# Lose Up!

A game-style weight loss app: calorie and macro targets, food diary, exercise log, weight tracking, daily quests, streaks and badges.

It is a single file, `index.html`, with no build step.

## Run it

Open `index.html` in a browser, or publish it with GitHub Pages:

1. Upload all the files in this folder to a repository.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

## Install it

Open the published page, then:

- **Android (Chrome):** tap **Install Lose Up!**, or use the menu > **Add to Home screen**.
- **iPhone (Safari):** tap **Share** > **Add to Home Screen**.
- **Windows or Mac (Chrome or Edge):** click **Install Lose Up!**, or the install icon in the address bar.
- **Mac (Safari):** **File** > **Add to Dock**.

## What works where

The meal and label photo scan and the AI coach need Claude. On GitHub Pages the scan is unavailable, and a built-in rule-based coach makes your plan and answers common questions.

## Online AI coach with Firebase (optional, paid)

Without this, the built-in coach is used.

You need [Node.js](https://nodejs.org) on a computer, a Firebase project on the **Blaze** (pay-as-you-go) plan, and an API key from [console.anthropic.com](https://console.anthropic.com). Set a monthly spend limit there and a budget alert in Google Cloud.

1. In `firebase/functions/index.js`, set `ALLOWED_ORIGIN` to `https://YOUR-USERNAME.github.io`.
2. In a terminal:

```
npm install -g firebase-tools
firebase login
cd firebase/functions
npm install
cd ..
firebase use --add
firebase functions:secrets:set ANTHROPIC_API_KEY
firebase functions:secrets:set APP_CODE
firebase deploy --only functions
```

`APP_CODE` is a long passcode you invent. Paste each value only when the terminal asks for it.

3. Copy the function URL that the deploy prints.
4. In the app, open **Profile > Online AI coach**, enter that URL and your passcode, and save.

Never put the API key in `index.html`, the Firebase web config, Firestore or GitHub. Anyone with your passcode can spend your credit.

## Reminders and water

Home shows a water meter and reminders when you fall behind. Under **Profile > Reminders** you can turn on notifications (they work while the app is running) or add daily calendar reminders.

## Online AI coach (optional, paid)

Without this, the built-in coach is used.

1. At [console.anthropic.com](https://console.anthropic.com), add credit, set a monthly spend limit and create an API key.
2. At [dash.cloudflare.com](https://dash.cloudflare.com), create a Worker, replace its code with `server/worker.js` and deploy.
3. In the Worker's **Settings > Variables and Secrets**, add `ANTHROPIC_API_KEY` (secret), `APP_CODE` (secret, a long passcode you invent) and `ALLOWED_ORIGIN` (`https://YOUR-USERNAME.github.io`, no slash at the end). Deploy again.
4. In the app, open **Profile > Online AI coach**, enter the Worker address and passcode, and save.

Never put the API key in `index.html` or commit it to GitHub. Anyone with your passcode can spend your credit.

## Reminders and water

Home shows a water meter and reminders when you fall behind. Under **Profile > Reminders** you can turn on notifications (they work while the app is running) or add daily calendar reminders.

## Online AI coach (optional, paid)

Without this, the built-in coach is used.

1. At [console.anthropic.com](https://console.anthropic.com), add credit, set a monthly spend limit and create an API key.
2. At [dash.cloudflare.com](https://dash.cloudflare.com), create a Worker, replace its code with `server/worker.js` and deploy.
3. In the Worker's **Settings > Variables and Secrets**, add `ANTHROPIC_API_KEY` (secret), `APP_CODE` (secret, a long passcode you invent) and `ALLOWED_ORIGIN` (`https://YOUR-USERNAME.github.io`, no slash at the end). Deploy again.
4. In the app, open **Profile > Online AI coach**, enter the Worker address and passcode, and save.

Never put the API key in `index.html` or commit it to GitHub. Anyone with your passcode can spend your credit.

## Reminders and water

Home shows a water meter and reminders when you fall behind. Under **Profile > Reminders** you can turn on notifications (they work while the app is running) or add daily calendar reminders.

## Your data

On GitHub Pages, entries are saved only in your browser (`localStorage`). They do not sync between devices, and clearing browser data deletes them.

## Disclaimer

Calorie, macro and exercise figures are estimates, not medical advice.
