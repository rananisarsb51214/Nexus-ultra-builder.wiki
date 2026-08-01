# Quick Start

Get **Nexus Ultra Builder** running in just a few minutes.

---

# 1. Clone the Repository

```bash
git clone https://github.com/rananisarsb51214-web/nexus-ultra-builder.git

cd nexus-ultra-builder
```

---

# 2. Install Dependencies

Using npm:

```bash
npm install
```

Or with pnpm:

```bash
pnpm install
```

Or with Yarn:

```bash
yarn install
```

---

# 3. Configure Environment Variables

Create a `.env.local` file in the project root.

```env
OPENAI_API_KEY=your_openai_api_key
ANTHROPIC_API_KEY=your_anthropic_api_key
GEMINI_API_KEY=your_gemini_api_key

DATABASE_URL=your_database_url

SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key

NEXTAUTH_SECRET=your_nextauth_secret
NEXTAUTH_URL=http://localhost:3000
```

---

# 4. Start the Development Server

```bash
npm run dev
```

Open your browser:

```
http://localhost:3000
```

---

# 5. Create Your First Project

1. Open the Dashboard.
2. Click **New Project**.
3. Enter a project name.
4. Select a template.
5. Choose your preferred AI model.
6. Click **Generate**.

---

# 6. Generate an Application

Example prompt:

```text
Build a modern SaaS dashboard using Next.js, Tailwind CSS, TypeScript, PostgreSQL, and Supabase authentication with responsive design and dark mode.
```

The builder will generate:

- Project structure
- Frontend
- Backend
- Database schema
- Authentication
- API routes
- Configuration files

---

# 7. Preview

Run the generated project locally:

```bash
npm run dev
```

Test:

- Pages
- API endpoints
- Authentication
- Database
- Responsive layout

---

# 8. Deploy

Supported platforms:

- Vercel
- Netlify
- Railway
- Render
- Docker
- AWS
- Google Cloud

---

# Next Steps

Continue with:

- [[Architecture]]
- [[AI Builder]]
- [[Website Builder]]
- [[API Builder]]
- [[Database Builder]]
- [[Deployment]]

---

# Troubleshooting

If the application doesn't start:

- Verify Node.js version (20+ recommended)
- Ensure dependencies are installed
- Confirm `.env.local` is configured
- Check terminal logs for errors

---

# Need Help?

- Read the [[FAQ]]
- Review the [[Troubles