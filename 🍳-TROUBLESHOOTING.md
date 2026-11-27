# 🧰 Troubleshooting

*Running into trouble with EHSAAN PLAY? Start here. This guide covers common issues, practical fixes, and what to include when reporting a bug.*

---

## 🧭 Before You Start

Try these quick checks before troubleshooting a specific issue:

- 🔄 **Refresh the app** — Reload the page and check whether the issue persists.
- 🌐 **Check your connection** — Some discovery, artwork, and external metadata features require internet access.
- 🧹 **Check browser storage** — Make sure your browser has enough available site storage.
- 🔑 **Review your settings** — Confirm that your API keys and Supabase credentials are entered correctly, if you're using those features.
- 🧪 **Reproduce the issue** — Try the same action again and note what happens.

> 💡 **Important:** Avoid clearing browser data or local storage until you have exported a JSON backup of your library. Your locally stored data may otherwise be lost.

---

## 🗂️ Library & Watchlist Issues

### ❌ My movies or TV shows are missing

Possible reasons:
- You are using a different browser or browser profile.
- You opened the app on another device without configuring cloud sync.
- Browser storage was cleared or reset.
- You imported a backup that did not contain the expected entries.

➡️ **Try this:**
1. Open the same browser and profile you originally used.
2. Check whether your entries are still present.
3. If you previously exported a backup, use the JSON import option to restore it.
4. If you use Supabase Sync, check your connection and pull your cloud data.

### 🔄 My watchlist is not updating across devices

EHSAAN PLAY stores your library locally by default. Cross-device synchronization requires your own Supabase configuration.

➡️ **Try this:**
1. Open the cloud sync settings.
2. Verify your Supabase Project URL and Publishable Key.
3. Confirm that the database schema has been applied to your Supabase project.
4. Sign in using the same account on both devices.
5. Try **Push to Cloud** on the device containing the latest data.
6. Use **Pull from Cloud** on the other device.

⚠️ **Be careful:** Before pushing or pulling, make sure you understand which device has the latest library. Export a backup first.

### 📦 JSON import or export is not working

➡️ **Try this:**
- Check that the exported file is a valid EHSAAN PLAY JSON backup.
- Make sure you selected the correct file.
- Avoid editing the backup structure manually.
- Try exporting again and importing the newly generated file.

---

## ☁️ Supabase Cloud Sync Issues

### 🔴 Supabase connection failed

➡️ **Check the following:**
1. The Project URL belongs to the correct Supabase project.
2. The Publishable Key is copied correctly.
3. Your Supabase project is active and accessible.
4. Your browser has an active internet connection.
5. The database schema and required policies have been configured.

### 🔐 Login or registration is not working

➡️ **Try this:**
- Check your email and password.
- Make sure you are using the correct Supabase project.
- Check whether email confirmation is required by your Supabase authentication settings.
- Review the authentication error displayed by the app.

### ⚠️ Cloud sync completes but data is missing

➡️ **Try this:**
1. Confirm that you are signed into the same account on both devices.
2. Check that the expected library exists on the device where you are pushing data.
3. Export a local backup before attempting another sync.
4. Check the Supabase database and its access policies.
5. Try the sync operation again.

📌 **Remember:** Supabase sync is intended for library data and metadata. Movie posters and backdrops are fetched from external image sources; they are not uploaded as your personal library artwork files.

### 💤 My Supabase project is paused

Supabase projects on free plans may become inactive and be paused under Supabase's policies.

➡️ **Try this:**
1. Open your Supabase dashboard.
2. Select the project.
3. Check its project status and available recovery options.
4. Follow Supabase's instructions to restore or resume the project, if available.
5. Return to EHSAAN PLAY and verify the connection.

🔗 Supabase Dashboard:

https://supabase.com/dashboard

---

## 🎬 Discovery, Search & Metadata Issues

### 🔍 Search is not returning results

➡️ **Try this:**
- Check your internet connection.
- Verify the spelling of the movie or TV show title.
- Try searching with the original title.
- Retry after refreshing the app.

### 🖼️ Posters or backdrops are not loading

Artwork is retrieved from external image sources, so availability can depend on those services and your connection.

➡️ **Try this:**
1. Refresh the page.
2. Check your internet connection.
3. Open the title again after a short wait.
4. Try another title to determine whether the issue affects one item or the entire app.

### 🔑 IMDb, OMDb or other metadata lookup is not working

➡️ **Try this:**
- Check whether the relevant API key is configured correctly.
- Confirm that the key is active and has not exceeded its usage limit.
- Check your internet connection.
- Retry the lookup with a more precise title.

### 📺 Trailer or streaming availability is missing

Some titles may not have available trailers or streaming information from the external services used by the app.

➡️ **Try this:**
- Check another title.
- Verify your internet connection.
- Retry later.

📌 Missing external information does not necessarily mean the app is malfunctioning.

---

## 🎨 Interface & Display Issues

### 📱 The layout looks broken or elements overlap

➡️ **Try this:**
1. Refresh the app.
2. Set your browser zoom back to its default level.
3. Try a different screen size or orientation.
4. Update your browser to a recent version.

### 🌗 Theme or colour palette is not applying correctly

➡️ **Try this:**
- Select the palette again from the appearance settings.
- Switch between light and dark mode.
- Refresh the app and check whether the selected appearance remains active.

### 📲 PWA installation or fullscreen mode is not working

➡️ **Try this:**
- Open EHSAAN PLAY in a supported browser.
- Check whether the browser offers an installation option.
- Make sure the app is being opened from the installed shortcut if you want its standalone experience.

---

## 🧹 Last-Resort Recovery

If the app is still behaving unexpectedly, follow these steps in order:

1. 📤 **Export your library** — Create a JSON backup.
2. 🔄 **Refresh the app** — Check whether the issue disappears.
3. 🌐 **Try another browser** — Determine whether the issue is browser-specific.
4. 🔑 **Review configuration** — Recheck API keys and Supabase settings.
5. 📥 **Restore if necessary** — Use your exported backup if your library needs to be recovered.

⚠️ **Do not clear site data, local storage, or browser storage before backing up your library.**

---

## 🐛 Report a Bug

If none of the suggested fixes work, report the issue through the project's GitHub Issues page.

➡️ **Please include:**

- **Issue location:** Which page, tab, or feature is affected?
- **Description:** What exactly went wrong?
- **Expected behaviour:** What should have happened?
- **Reproduction steps:** How can the issue be reproduced?
- **Frequency:** Does it happen every time or occasionally?
- **Screenshots or screen recording:** Attach visual evidence if possible.
- **Environment:** Browser, device, and operating system.

🔗 GitHub Issues:

https://github.com/ehsaanullah0/ehsaanplay/issues

🔒 **Security-related issues:** Do not publish API secrets, passwords, access tokens, or private credentials in a public issue. Use the project's security reporting process instead.

---

## 📚 Useful Resources

- 🏠 **EHSAAN PLAY:** https://ehsaanplay.ai.studio/
- 💻 **GitHub Repository:** https://github.com/ehsaanullah0/ehsaanplay
- 📦 **Latest Releases:** https://github.com/ehsaanullah0/ehsaanplay/releases
- ☁️ **Cloud Sync Activation Guide:** https://github.com/ehsaanullah0/ehsaanplay/blob/main/CLOUD_SYNC_ACTIVATION_GUIDE.md
- 🐛 **Report a Bug:** https://github.com/ehsaanullah0/ehsaanplay/issues

---

### 💛 Still having trouble?

*Your feedback helps make EHSAAN PLAY better.*

**You can contact me on worsmon@proton.me and i will help you with the issue**

</div>