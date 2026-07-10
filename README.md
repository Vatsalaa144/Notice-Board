# Notice Board

A full-stack Notice Board app for creating, viewing, updating, and deleting notices. It includes server-side validation, database-level urgent-first sorting, optional notice images, and a responsive UI.

Built as a technical assignment to demonstrate full-stack fundamentals: clean API design, persistent storage, reusable components, validation, and practical engineering trade-offs.

## Features

- Full CRUD for notices
- Server-side validation for all write operations
- Urgent notices sorted first through the database query
- Red `Urgent` badge for high-priority notices
- Accessible delete confirmation modal with focus trap and Escape-to-close
- Optional external image URL per notice
- Responsive mobile and desktop layout
- Loading, empty, and error states on the list page
- Shared form component for create and edit flows

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js Pages Router |
| Database ORM | Prisma 7 with driver adapters |
| Database | PostgreSQL on Neon |
| Styling | Tailwind CSS |
| Hosting | Vercel Hobby tier |

## Project Structure

```text
components/
  NoticeCard.js       Notice card used in the list view
  NoticeForm.js       Shared create/edit form
  ConfirmDialog.js    Accessible delete confirmation modal
  Layout.js           Shared page shell
lib/
  prisma.js           Shared Prisma Client instance
  validation.js       Server-side validation helpers
  constants.js        Shared categories and priorities
  generated/prisma/   Generated Prisma Client
pages/
  api/notices/
    index.js          GET list, POST create
    [id].js           GET single, PUT update, DELETE
  notices/
    index.js          Notices list page
    new.js            Create notice page
    [id]/edit.js      Edit notice page
  index.js            Redirects to /notices
prisma/
  schema.prisma       Notice model and enums
prisma.config.ts      Prisma 7 configuration
next.config.js
styles/globals.css
```

## API

| Method | Route | Purpose | Responses |
| --- | --- | --- | --- |
| `GET` | `/api/notices` | List notices, urgent first | `200`, `500` |
| `POST` | `/api/notices` | Create notice | `201`, `400`, `500` |
| `GET` | `/api/notices/:id` | Fetch one notice | `200`, `404`, `500` |
| `PUT` | `/api/notices/:id` | Update notice | `200`, `400`, `404`, `500` |
| `DELETE` | `/api/notices/:id` | Delete notice | `200`, `404`, `500` |

Validation is enforced in `lib/validation.js`:

- `title` and `body` are required
- `category` must be `Exam`, `Event`, or `General`
- `priority` must be `Normal` or `Urgent`
- `publishDate`, when provided, must be a valid date

## Database Notes

`Priority` is declared as `Normal` before `Urgent` in the Prisma schema. PostgreSQL enums sort by declaration order, so Prisma can use `orderBy: { priority: 'desc' }` to return urgent notices first without JavaScript-side sorting.

## Running Locally

```bash
git clone https://github.com/YOUR_USERNAME/notice-board.git
cd notice-board
npm install
```

Create `.env` in the project root:

```env
DATABASE_URL="your-postgresql-connection-string"
```

Then generate Prisma files, run migrations, and start the app:

```bash
npx prisma generate
npx prisma migrate dev
npm run dev
```

Open `http://localhost:3000`.

## Validation Testing

Server-side validation can be tested directly with curl:

```bash
curl -X POST http://localhost:3000/api/notices -H "Content-Type: application/json" -d "{\"body\":\"no title\"}"
curl -X POST http://localhost:3000/api/notices -H "Content-Type: application/json" -d "{\"title\":\"t\",\"body\":\"b\",\"category\":\"Nonsense\"}"
curl http://localhost:3000/api/notices/99999
```

## Future Improvements

- Replace raw external image URLs with a proper upload flow, such as Cloudinary or Vercel Blob
- Add server-side image URL validation
- Add pagination so the list does not fetch the entire notices table as data grows

## AI Usage

Claude and ChatGPT/Codex were used as guided learning and debugging tools during the build. They helped break down the assignment requirements, explain PostgreSQL and Neon setup, sanity-check Next.js Pages Router API structure, debug Prisma 7 driver-adapter/config issues, review the Prisma schema, and identify edge cases for validation testing.

All AI-assisted code and decisions were reviewed and understood before use. The final architecture, validation approach, sorting strategy, and trade-offs were verified by me.
