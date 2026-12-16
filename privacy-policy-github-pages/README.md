# Free multi-app Privacy Policy website (GitHub Pages)

This starter site is prepared for an individual developer using Google AdMob.

## Files

- `index.html` — directory of your app privacy pages.
- `styles.css` — shared responsive styling.
- `apps/your-app-slug/index.html` — policy template for one app.
- Add one folder/page per app.

## Before publishing — important

This is a customizable starting template, not a guarantee of Google Play approval or legal advice. Google Play requires the policy and the Play Console Data safety form to accurately match what the app and every SDK actually collect, use, and share.

1. Replace **YOUR APP NAME** and `your-app-slug` with the real app name and a URL-friendly folder name.
2. Set the effective and last-updated dates.
3. Complete every bracketed `[ ... ]` instruction in the policy. Do not leave placeholders.
4. Audit the app's permissions, source code, backend, APIs, and all SDKs. AdMob is not necessarily the only data processor.
5. If the app has accounts, implement account deletion inside the app and provide an external deletion-request web resource. Replace the account paragraph with the real process and URL. If no accounts exist, use the supplied no-account wording.
6. Make the children's-audience statement accurate. Apps for children/families have additional requirements.
7. Verify your AdMob SDK version, consent-management implementation, mediation adapters, and ad configuration. SDK collection can vary by version and configuration.
8. Complete the Data safety form separately for every app in Play Console. Include data collected/shared by SDKs and make it consistent with this policy.
9. Add the policy URL inside the app (for example, Settings > Privacy Policy) as well as in Play Console.

## Add another app

1. Copy `apps/your-app-slug/` to `apps/another-app-slug/`.
2. Edit the copied `index.html` and complete it for that app only.
3. Add a link to the new policy in the root `index.html`, for example:

```html
<li><a href="apps/another-app-slug/">Another App <span>Read privacy policy →</span></a></li>
```

Do not reuse a policy unchanged if the apps have different permissions, features, SDKs, or data practices.

## Publish free with GitHub Pages

1. Sign in at https://github.com/ and create a **public** repository named `privacy-policies`.
2. Upload the contents of this ZIP (the `index.html`, `styles.css`, and `apps` folder) to the repository's root. Do not upload the ZIP itself as the website.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then click **Save**.
6. Wait for deployment. Your site URL will normally be:

   `https://YOUR-GITHUB-USERNAME.github.io/privacy-policies/`

7. Your app policy URL will be:

   `https://YOUR-GITHUB-USERNAME.github.io/privacy-policies/apps/your-app-slug/`

8. Open the exact URL in a private/incognito browser window and confirm it loads without signing in. GitHub Pages provides HTTPS.
9. Put that app-specific URL in Play Console → select app → **Grow users / Store presence → Store settings** (or the Privacy Policy field under the app's App content, depending on the current console layout). Also add a link within the app.

## Google Play checks

- Policy is a standard, public webpage, accessible worldwide without login or geofencing.
- Policy identifies the app and provides a privacy contact.
- It accurately explains all data accessed, collected, used, shared, security, retention, and deletion.
- Data Safety declarations are completed separately and match actual SDK/app behavior.
- Account deletion is available where account creation is offered.

Official references:
- https://support.google.com/googleplay/android-developer/answer/10144311
- https://support.google.com/googleplay/android-developer/answer/9859455
- https://developers.google.com/admob/android/privacy/play-data-disclosure
