# Our Little World ♡

A romantic, responsive React website with seven experiences in one:
- Open When letters
- Our relationship timeline and anniversary countdown
- A playful question / surprise
- A photo scrapbook
- A virtual love pet
- 100 reasons to love you
- A virtual date-night picker

## Run locally
1. Install Node.js (18+ recommended).
2. In this folder run `npm install`
3. Run `npm run dev`
4. Open the local URL shown by Vite.

## Deploy to Vercel
1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Framework: Vite. Build command: `npm run build`. Output directory: `dist`.
4. Deploy.

## Personalisation and storage
Use the **Make it yours** button in the website to set names, anniversary date, a message and favourite things. Most settings and entries are stored in that browser's local storage.

**Important:** browser local storage is device/browser-specific. Uploaded photos are stored as local data in that browser, not automatically synced to another device. For shared cross-device data, connect a backend such as Supabase or Firebase before publishing private memories.

No API keys or backend are required for the starter version.