# Learn2Code

Read a short program and explain the highlighted lines in your own words. Learn2Code points out the ideas you covered and gives you a chance to try again.

## What changes on each pass through this loop?

```python
numbers = [1, 2, 3, 4, 5]
total = 0

for num in numbers:
    total = total + num

print(f"Sum: {total}")
```

| Your explanation | Feedback |
| --- | --- |
| “It repeats for each item.” | **Partially Correct** · Consider the list and the running total. |
| “The loop adds each number in the list to a running total.” | **Correct** · All four concepts matched. |

The [Python sample](src/lib/data/sample-snippets.ts) prints `Sum: 15`. This example uses the [practice screen’s checker](src/app/practice/page.tsx) with four fixed concepts (loop, list, running total and calculation). The checker looks for words and synonyms in your browser, so it can miss a valid explanation phrased another way.

## Explore the app

Browse the [language notes](https://nhat-learn2code.vercel.app/docs/languages) and [algorithm examples](https://nhat-learn2code.vercel.app/docs/algorithms), or read the [sample programs](src/lib/data/sample-snippets.ts) in this repository. The practice screen supports C, Python, C++ and Java across three difficulty settings.

**Exercise generation needs an update.** The [generator](src/app/api/generate/route.ts) requests `gemini-2.0-flash`, which [Google shut down on June 1, 2026](https://ai.google.dev/gemini-api/docs/models/gemini-2.0-flash). To generate new exercises, update the model in that route to a supported text model and provide a compatible Gemini API key. API use may incur charges.

## Run locally

Install Node.js 18.17 or newer and npm. Use a separate PostgreSQL development database for accounts and practice statistics. This checkout pins Next.js 14.0.4. Review the [Next.js security update](https://nextjs.org/blog/security-update-2025-12-11) and upgrade before deploying.

```bash
git clone https://github.com/iamducnhat/Learn2Code.git
cd Learn2Code
npm ci
```

Create a local `.env` file in the project root. Replace the placeholders with development values and keep the file private. The Gemini key is only needed for generation.

```dotenv
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/learn2code"
NEXTAUTH_SECRET="replace-with-a-random-development-secret"
NEXTAUTH_URL="http://localhost:3000"
GEMINI_API_KEY=""
```

Check that `DATABASE_URL` points to your development database before applying the [Prisma schema](prisma/schema.prisma).

```bash
npx prisma generate
npx prisma db push
npm run dev
```

Open [localhost:3000](http://localhost:3000) to browse the lessons. Sign in to save practice statistics and streaks.

The [design notes](SYSTEM_DESIGN.md) describe the original plans for the Next.js and TypeScript app. For the current grading and generation logic, see the practice screen and generator linked above.

## License

MIT
