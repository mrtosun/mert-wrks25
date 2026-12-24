# Songbook on mert.works — setup

Your songs are plain `.chordpro` text files in the Google Drive folder **Chord database**.
The page itself is one static file. It has no database and no server code.

## 1. Google Cloud — done (project `songbook-518013`)

Already set up on 24 Dec 2026: Drive + Picker APIs enabled, sign-in screen in Testing mode with you as the test user,
web client "Songbook web" (origins mert.works, www.mert.works, localhost:8000) and a Picker-only API key.
The steps below are kept for reference.


1. Go to https://console.cloud.google.com and create a project called **Songbook**.
2. Open **APIs & Services → Library** and enable **Google Drive API** and **Google Picker API**.
3. Open **Google Auth platform → Branding** and click **Get Started**:
   - App name: `Songbook`, User support email: your Gmail address
   - Audience: **External**
   - Contact information: your Gmail address. Agree to the policy, then click **Create**.
4. Open **Google Auth platform → Audience**. Under **Test users**, click **Add users** and add your Gmail address.
5. Open **Google Auth platform → Data Access → Add or Remove Scopes** and add
   `https://www.googleapis.com/auth/drive.file`. Then click **Save**.
6. Open **Google Auth platform → Clients → Create client**:
   - Application type: **Web application**
   - Authorized JavaScript origins: `https://mert.works`, plus `https://www.mert.works` if your site uses www, and `http://localhost:8000` for `gatsby develop`.
   - Leave redirect URIs empty. Copy the **Client ID**.
7. Open **APIs & Services → Credentials → Create credentials → API key**. Then restrict the key:
   - Application restrictions: **Websites**, set to `https://mert.works/*` and `http://localhost:8000/*`
   - API restrictions: **Google Picker API** only. Copy the key.
8. Copy your **Project number** (digits only) from **IAM & Admin → Settings**.

## 2. The three values (already filled in)

Near the top of `index.html`, fill in the settings block:

```js
window.SONGBOOK_CONFIG={
  clientId:'1234-abc.apps.googleusercontent.com',
  apiKey:'AIza…',
  appId:'123456789012',
  folderId:'1CKjKu5axKjEhC7eL6G12avnxkmCSrQ0r'
};
```

None of these values is a secret. Only you, signed in to your Google account, can open your files.

## 3. Add it to the Gatsby site

- Put the file at `static/songbook/index.html` in your site repository.
- Commit and push. Netlify serves it at **https://mert.works/songbook/**.
- When you link to it from the site, use a plain `<a href="/songbook/">`, not Gatsby's `<Link>`.
  This page isn't part of Gatsby's router.
- The page tells search engines not to index it (`noindex`).

## 4. First visit

1. Open https://mert.works/songbook/ and tap **Connect Google Drive**.
2. Tap **Choose folder** and pick **Chord database**. You only do this once.
   With the `drive.file` permission, the app can only see that folder and the files it creates.
3. To bring over the songs from the Claude version, tap **Download backup** there.
   Then tap **Import files** here and choose that `.json` file. Each song becomes a `.chordpro` file in Drive.
4. Open the **Send songs from chord sites** page in the songbook. Set up the iPhone shortcut and drag the bookmark button.
   Both are built from your site's address.

## Good to know

- Google sign-in lasts about an hour. After that, a **Reconnect** bar appears.
  Changes you make in the meantime wait until you reconnect.
  Songs you've already loaded stay readable on that device, even offline.
- If you drop `.chordpro` files into the folder from your computer, the app can't see them until you tap
  **Add files from Drive** and pick them once. Plain chords-over-lyrics `.txt` files work too.
  They're cleaned up when they open.
- Deleting a song moves its file to the Drive trash, so you can restore it from there.
- Each file looks like this. Other ChordPro apps (SongbookPro, OnSong) can open it.

```
{title: Kara}
{artist: Somebody}
{capo: 3}
{meta: language tr}
{meta: status playing}
{meta: tags campfire}
{meta: plays 2026-12-17}

{start_of_verse: Verse}
[Am]Bir iki [G]üç
{end_of_verse}
```
