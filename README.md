# Payday race

A shared take-home pay leaderboard. Competitors log each payment they receive and the date it arrived. Each game lasts one calendar quarter (Jan–Mar, Apr–Jun, Jul–Sep, Oct–Dec).

The page is hosted free on GitHub Pages, and the data is saved free in Google Firebase (Firestore). The board is locked with a shared PIN.

## Files

| File | What it is |
|---|---|
| `index.html` | The app |
| `firebase-config.js` | Your Firebase settings (you paste these in, step 2) |
| `firestore.rules` | Security rules you paste into Firebase (step 3) |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Home-screen app name and icon |

---

## Step 1: Create the Firebase project (about 5 minutes)

1. Go to <https://console.firebase.google.com> and sign in with a Google account.
2. Click **Create a project** (or **Add project**). Name it something like `payday-race`.
3. When it asks about Google Analytics, you can turn it **off**. Click **Create project**.
4. In the left menu, open **Build → Firestore Database** and click **Create database**.
5. Pick a location close to you (for example `us-central`), then choose **Start in production mode**. Click **Create**.

You stay on the free **Spark** plan. You don't need to add a credit card.

## Step 2: Get your app settings and paste them in

1. In Firebase, click the **gear icon → Project settings**.
2. Scroll to **Your apps** and click the **web icon `</>`**.
3. Give it a nickname (for example `payday-race-web`). Leave "Firebase Hosting" **unchecked**. Click **Register app**.
4. Firebase shows a block of code with `const firebaseConfig = { ... }`. Copy the values inside the braces.
5. Open `firebase-config.js` and replace each `PASTE_...` value with the matching value from Firebase. Keep the quotes and commas.

These values aren't secret. Every Firebase web app includes them in its page.

## Step 3: Turn on the security rules

1. In Firebase, go to **Firestore Database → Rules**.
2. Delete everything in the editor.
3. Open `firestore.rules`, copy all of it and paste it into the editor.
4. Click **Publish**.

## Step 4: Put the files on GitHub

1. Open your **Earned-Income-Competition** repo on github.com.
2. Click **Add file → Upload files** and drag in all the files from this folder.
3. Click **Commit changes**.
4. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, then **Save**.
5. Wait a minute or two, then refresh. GitHub shows your link, which looks like  
   `https://YOUR-USERNAME.github.io/Earned-Income-Competition/`

Note: GitHub Pages is free for **public** repos. A private repo needs a paid GitHub plan for Pages. The PIN still protects the data either way, because the data isn't stored in the repo.

## Step 5: Create the board

1. Open your link.
2. Type a PIN of **at least 6 characters** and tap **Open the board**.
3. The first time, it says no board uses that PIN yet. Type the PIN again in **Confirm PIN** and tap **Create a new board**.
4. Add the competitors under **Competitors**.

Share the link and the PIN with everyone else. They type the PIN once, and their phone remembers it.

**About the PIN:** a longer PIN is safer. Anyone who has the link and the PIN can add or delete payments. A short phrase such as `blue-taco-2027` is much harder to guess than six digits.
**If you forget the PIN,** the board can't be opened again. Keep it somewhere safe.

## Step 6: Add it to the home screen

- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.
- **Android (Chrome):** open the link, tap **⋮ → Add to Home screen** (or **Install app**).

It opens full-screen with its own icon, like a normal app.

---

## Good to know

- **Cost:** the Firebase free tier allows 50,000 reads and 20,000 writes per day. A handful of people logging paychecks uses a tiny fraction of that.
- **Your data:** you can see every saved payment in Firebase under **Firestore Database → Data → boards**.
- **Locking a phone:** the **Lock this phone** button at the bottom makes that phone forget the PIN.
- **Changing the app later:** edit the files in the repo. GitHub Pages updates within a minute or two, and the saved data isn't affected.
