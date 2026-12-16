Frontend: React + Vite + Tailwind + shadcn, igual que evara-admin. Responsive para desktop y movil.
Backend: Node.js + Fastify + Prisma,.
Base de datos: PostgreSQL en Neon, en Virginia.
Dónde se publica:
el frontend en Cloudflare Pages, gratis;
el backend en Render o Railway, porque Fastify no corre en Cloudflare Workers sin reescribirlo.