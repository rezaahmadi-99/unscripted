# Unscripted frontend

Next.js App Router with TypeScript, Tailwind CSS, ESLint, and shadcn/ui (Base UI,
Nova style, neutral theme). The frontend is an independent npm project alongside
the FastAPI backend. API and authentication integration are not configured yet.

## Local development

Use the Node version in `.nvmrc`; the machine’s default Node 15 is too old.

```bash
cd frontend
nvm use
npm ci
npm run dev
```

Open http://localhost:3000. Edit `src/app/page.tsx` to change the home page.
Start the backend separately using its existing development command.

## Checks

```bash
npm run lint
npm run typecheck
npm run build
```

## Structure

- `src/app/`: pages, layouts, and global styles
- `src/components/ui/`: editable shadcn/ui components
- `src/lib/utils.ts`: shared styling utilities
- `components.json`: shadcn/ui configuration and aliases
- `public/`: static assets
- `@/*`: import alias for `src/*`

## UI components

Button, Card, Input, Label, Dialog, DropdownMenu, and Tabs are installed in
`src/components/ui/`. Import them with aliases such as
`import { Button } from "@/components/ui/button"`.

Add more with the [official CLI](https://ui.shadcn.com/docs/installation/next):

```bash
npx shadcn add select textarea tooltip
```
