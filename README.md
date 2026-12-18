# Payday race

A shared take-home pay leaderboard. Competitors log each payment they receive and the date it arrived. Each game lasts one calendar quarter (Jan–Mar, Apr–Jun, Jul–Sep, Oct–Dec).

The page is hosted free on GitHub Pages, and the data is saved free in Google Firebase (Firestore). Each person joins with their own name and PIN, and can only log their own payments.

## Files

| File | What it is |
|---|---|
| `index.html` | The app |
| `firebase-config.js` | Your Firebase settings (you paste these in, step 2) |
| `firestore.rules` | Security rules you paste into Firebase (step 3) |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Home-screen app name and icon |

---

## Step 1: Create the Firebase project

Create a project at <https://console.firebase.google.com>, then open **Firestore Database** and click **Create database** (Standard edition, a US location, **production mode**).

## Step 2: App settings

Copy the `firebaseConfig` values from Firebase (gear icon → Project settings → Your apps → web app) into `firebase-config.js`.

## Step 3: Security rules

In **Firestore Database → Rules**, replace everything with the contents of `firestore.rules` and click **Publish**. Do this again whenever `firestore.rules` changes.

## Step 4: Turn on Anonymous sign-in

In Firebase, open **Authentication** (under Build or Security) → **Get started** if shown → **Sign-in method** → **Anonymous** → **Enable** → **Save**.
This lets each phone be remembered as the person who signed in on it. Nobody needs an email or password.

## Step 5: GitHub Pages

In the repo, **Settings → Pages** → Source **Deploy from a branch** → **main** and **/ (root)** → **Save**.
The app lives at `https://thetruemichaelthompson.github.io/Earned-Income-Competition/`.

## Step 6: Start a race and invite people

1. Open the app and tap **Start a new race**.
2. Sign up with your name and a PIN (4–8 digits).
3. Tap **Invite** and have each person scan the QR code with their phone camera. They choose their own name and PIN.

**How the PINs work:** each person can only add or delete their own payments. Their phone remembers them. They only need their PIN to sign in on a new phone, or after **Sign out on this phone**.

**Adding it to a home screen:** open the invite link, tap **Share → Add to Home Screen** on iPhone or **⋮ → Add to Home screen** on Android. On iPhone, the home-screen app keeps separate storage from Safari, so the first time you open it, choose **I've played before** and sign in with your name and PIN.

**Forgotten PIN:** the race owner can delete that person's entry in Firebase (**Firestore Database → Data → boards → your race → players** and **secrets**). They can then join again under the same name, but their old payments stay under the old entry.

## Good to know

- **Cost:** the Firebase free tier allows 50,000 reads and 20,000 writes per day. A handful of people logging paychecks uses a tiny fraction of that.
- **Your data:** you can see every saved payment in Firebase under **Firestore Database → Data → boards**.
- **Signing out:** **Sign out on this phone**, at the bottom of the page, makes that phone forget who's signed in.
- **Changing the app later:** edit the files in the repo. GitHub Pages updates within a minute or two, and the saved data isn't affected.
