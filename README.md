# Folio Books — your PDF reader on the web, synced with GitHub

Folio is a book-style PDF reader that runs in any browser and installs on your phone like an app. It remembers the page you stopped on. With GitHub sync, your **books, page, bookmarks and reading time** follow you to every device.

You'll set up two things on GitHub, both free:

| Repository | Visibility | What it holds |
|---|---|---|
| `folio` | Public | The app itself, served as your website |
| `folio-library` | **Private** | Your books and reading progress |

> Never put your access token or setup code in the public app repository.

---

## 1. Put the app online with GitHub Pages (~3 minutes)

1. Sign in at **github.com** → **+** (top right) → **New repository**.
2. Name it `folio`, choose **Public**, then **Create repository**.
3. Click **uploading an existing file**. Drag in **all the files from inside** the `folio-web` folder (index.html, sw.js, manifest.webmanifest, the .png icons and this README) → **Commit changes**.
4. Open **Settings → Pages**. Under *Branch*, choose **main** and **/ (root)** → **Save**.
5. After about a minute, the page shows your link: `https://YOUR-USERNAME.github.io/folio/`

## 2. Install it on your phone

- **iPhone (Safari):** open your link → **Share** → **Add to Home Screen** → **Add**.
- **Android (Chrome):** open your link → **⋮** → **Install app** (or **Add to Home screen**).

It opens full screen from its own icon and works offline once loaded.

## 3. Turn on GitHub sync (~5 minutes, once)

### a. Create the private library repository
1. **+** → **New repository**. Name it `folio-library`, choose **Private**, tick **Add a README file** → **Create repository**.

### b. Create an access token that can only reach that repository
1. Click your profile picture → **Settings** → **Developer settings** (bottom of the left menu) → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. **Token name:** `Folio`. **Expiration:** pick what you like, e.g. 1 year. You'll make a new token when it expires.
3. **Repository access:** **Only select repositories** → choose `folio-library`.
4. **Permissions → Repository permissions → Contents:** **Read and write**. Leave everything else as it is.
5. **Generate token** and copy it. It starts with `github_pat_`, and GitHub shows it only once.

### c. Connect Folio
1. Open your Folio link on your computer → tap **Sync off** at the top.
2. **Repository:** `YOUR-USERNAME/folio-library`
3. **Access token:** paste the token → **Turn on sync**. The button turns green: **Synced**.
4. Tap the sync button again → **Copy setup code**. Send the code to yourself privately, e.g. a message to yourself.
5. On your phone, open Folio → **Sync off** → paste the code into the **Repository** box → **Turn on sync**.

Your books now appear on the phone marked **In GitHub**. Tap one and it downloads once, then opens on the page where you stopped.

## How sync works

- Each book is saved in your private repository as `files/<id>.pdf`, with its progress in `library/<id>.json`. You can browse them on github.com.
- Progress is saved a few seconds after you stop turning pages, when you leave a book, and when you switch away from the app. Devices check for changes every 30 seconds and whenever you return to Folio.
- If you read ahead on your phone, your computer offers **"Go to page X"** when you have that book open.
- Each save is a small commit in `folio-library`. That's normal, and you never need to touch them.
- **Size limit:** books up to **45 MB** sync. Bigger ones stay on the device where you added them, and the book's menu says so.
- **Free up space:** a book's **⋯** menu → **Free up space on this device** removes the local copy. It downloads again when you open it.
- **Removing** a book deletes it from GitHub and from all devices.

## Keep it safe

- The token can only read and write `folio-library`, nothing else in your account.
- It's stored only in the browser on each device where you turn on sync. Anyone who has your setup code or token can see your library, so keep them private.
- If a token leaks, delete it on GitHub (*Fine-grained tokens* → the token → **Delete**), make a new one, and enter it in Folio's sync settings on each device.
- Keep `folio-library` **private**. Folio warns you if it's public.

## Using Folio

- **Add books:** **Add PDF**, or drag PDFs onto the page on a computer.
- **Turn pages:** swipe, tap the left or right edge, use the arrow keys or Space, or scroll.
- **Hide the bars:** tap the middle of the page.
- **Contents, bookmarks, search:** the list icon and the magnifier at the top. Keyboard shortcuts: **B** bookmark, **T** contents, **F** search, **Esc** back to the library.
- **Appearance (Aa):** Paper, Sepia, Dim and Night themes, brightness, single or two-page layout, zoom.

## Troubleshooting

- **"GitHub didn't accept the token"** — it expired or was copied incompletely. Make a new one (step 3b).
- **"Can't find that repository"** — check the spelling `username/folio-library`, and that the token was given access to that repository.
- **Sync button says "Offline · saved here"** — no connection right now. Your reading is kept on the device and syncs when you're back online.
- Scanned PDFs that are only pictures can be read but not searched.
