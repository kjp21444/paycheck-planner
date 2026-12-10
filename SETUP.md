# Payfrog: setup guide

Allow about 15 minutes for setup. You only do it once. After that, the app installs on your Windows PC and your iPhone, signs you in with your email, and keeps both in sync. It also works offline.

You'll set up three things, all free:
1. **Firebase** (Google), which stores and syncs your budget
2. **GitHub Pages**, which hosts the app so your phone and computer can open it
3. **Installing it** on your PC and iPhone

---

## Step 1: Create your Firebase project

1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Click **Create a project** (or **Add project**). Name it something like `payfrog`. You can turn Google Analytics off. Click **Create project**.
> **Can't find a menu item?** Firebase moves its menus around. Type the name, like *Authentication* or *Firestore*, into the search bar at the top of the console. Or go straight to `https://console.firebase.google.com/project/YOUR-PROJECT-ID/authentication` (or `/firestore`). Your project ID is in the browser's address bar once you're inside the project.

3. **Turn on email sign-in:** open **Authentication** from the left menu (older layouts put it under *Build*; newer ones under *Security*), or search for it, then click **Get started**. Under **Sign-in method**, click **Email/Password**, switch on the first toggle and click **Save**.
4. **Create the database:** open **Firestore Database** (under *Build* or *Databases & Storage*, or search "Firestore"), then click **Create database**. Pick the location nearest you, choose **Start in production mode** and click **Create**.
5. **Lock it down so only you can see your data:** in Firestore, open the **Rules** tab. Delete everything there, paste in the contents of the `firestore.rules` file from this folder, and click **Publish**.

## Step 2: Connect the app to Firebase

1. In Firebase, click the **gear icon → Project settings**.
2. Scroll down to **Your apps** and click the **web icon `</>`**. Give it a nickname, leave Hosting unchecked, and click **Register app**.
3. Firebase shows you a code block with `const firebaseConfig = { apiKey: "...", ... }`.
4. Open `config.js` from this folder in Notepad. Copy each value (`apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`) into the matching line between the quotes. Save the file.

It's fine for these values to be public. They only identify your project, and the rules from Step 1 are what keep your data private.

## Step 3: Put the app online with GitHub Pages

1. Go to https://github.com/new. Name the repository `payfrog`, set it to **Public** and click **Create repository**. (GitHub Pages is free for public repos. Your budget data lives in Firebase, not on GitHub.)
2. On the new repo's page, click **uploading an existing file**. Drag in **all the files from this folder**, including the edited `config.js`, and click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**. Click **Save**.
4. Wait a minute or two. Your app will be live at
   `https://YOUR-GITHUB-USERNAME.github.io/payfrog/`
5. **Allow that address in Firebase:** go to **Authentication → Settings → Authorized domains → Add domain**, and add `YOUR-GITHUB-USERNAME.github.io`.

## Step 4: Install it

**On your Windows PC (Edge or Chrome):**
1. Open your app address.
2. In Edge, click the **App available** icon in the address bar, or go to **… → Apps → Install this site as an app**. In Chrome, click the **install icon** at the right of the address bar.
3. It opens in its own window and shows up in your Start menu. You can pin it to the taskbar.

**On your iPhone (must use Safari):**
1. Open your app address in **Safari**.
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. Open it from the Home Screen icon.

**Sign in:** on the first device, tap **Create account** with your email and a password. On the other device, use **Sign in** with the same email and password. Everything you enter shows up on both.

---

## Sharing with your friend

Send them your app link. They tap **Create account** with their own email, and they get their own private budget. They can't see yours, and you can't see theirs. They don't need Firebase or GitHub. Their data uses your free Firebase project, and two people's budgets fit easily within the free limits.

## Updating the app later

If you change any app file, upload the new version to the GitHub repo. Then open `sw.js` and change `payfrog-v1` to `payfrog-v2` (and so on), so installed copies pick up the update. Close and reopen the app once or twice to see it.

## Troubleshooting

- **"Saved on this device only" with no sign-in screen:** `config.js` is still empty or has a typo. Check that the apiKey line is filled in.
- **Sign-in fails on the live site:** make sure you added your `github.io` domain in Firebase (Step 3.5) and turned on Email/Password (Step 1.3).
- **"Missing or insufficient permissions":** the Firestore rules from Step 1.5 weren't published.
- **Forgot your password:** type your email on the sign-in screen and tap **Forgot password?**
