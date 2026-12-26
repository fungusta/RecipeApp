# Homecooked

**Save a recipe from a link and keep all your recipes in one place.**

[Open Homecooked](https://home-cooked-gamma.vercel.app)

Paste a link to a recipe page and Homecooked pulls out the title, picture, ingredients and steps. If something is missing, you can fill it in before saving. You can also add recipes by hand and edit them later.

## Built with

- Next.js, React, TypeScript and Tailwind CSS
- Clerk for sign-in
- MySQL for recipes and Supabase Storage for pictures
- OpenAI to tidy up imported recipes

## Run it yourself

```bash
cd recipe-app
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

Put these in `recipe-app/.env.local` first:

| Variable | For |
|---|---|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | Clerk |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | MySQL |
| `DB_SSL`, `DB_SSL_REJECT_UNAUTHORIZED` | MySQL over SSL |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase |
| `OPENAI_API_KEY` | OpenAI |

Homecooked creates its database table the first time it needs it.

## Tests

```bash
cd recipe-app
npm test
```
