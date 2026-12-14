# In Loving Memory of Suliaman Abu Anza

A memorial website for the late **Suliaman Abu Anza**, may God have mercy on him. It is a quiet place for family, friends and visitors to remember him, listen to Quran recitations, and leave words of condolence and prayer.

Live page: [suliaman-abu-anza.vercel.app](http://suliaman-abu-anza.vercel.app/)

*We ask you to pray for mercy and forgiveness for his soul.*

---

## What the page offers

- **Quran recitations:** a short playlist (Al-Fatiha, Al-Ikhlas, Al-Falaq, An-Nas) that visitors can play or download, dedicated to his soul.
- **Condolence guestbook:** visitors can write a message of comfort, a prayer, or a memory. Messages appear on the page as they are sent.
- **Arabic, right-to-left:** the page is written in Arabic.

## Technical notes

Built with Next.js (App Router), React, TypeScript and Tailwind CSS. Messages and play counts are stored in a local SQLite database through `better-sqlite3`.

```mermaid
flowchart LR
    Visitor["Visitor"] --> Page["Next.js page"]
    Page -->|"Server Actions"| DB[("SQLite: condolences, track_stats")]
    Page --> Audio["Recitations (public/assets/audio)"]
```

```
src/
  app/page.tsx      the memorial page
  app/actions.ts    server actions for messages and play counts
  lib/db.ts         SQLite setup (creates tables on first run)
public/assets/      audio and images
```

### Run locally

Requires Node.js 20+ and npm.

```bash
npm install
npm run dev      # http://localhost:3000
```

`npm run build` and `npm start` produce and serve a production build. Locally, `taziah.db` is created in the project root and is ignored by git. On Vercel the file system is read-only, so the site uses an in-memory, read-only database holding the opening prayer; a hosted database is needed to accept new messages there.

## Author

Built by [Saif Almajd](https://github.com/Syf-Almjd).
