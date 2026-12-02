# Macau family trip site

The trip page plus a trip assistant that answers questions and gives recommendations (food, things to do, getting around), using your OpenAI API credit. It knows the itinerary as background but isn't limited to it.

```
macau-trip/
├── index.html      the trip page
├── api/chat.js     the trip assistant (holds the itinerary, calls OpenAI)
├── .env.example    settings, for local testing
└── README.md
```

## Before you deploy

1. Create an API key at https://platform.openai.com/api-keys and add credit under Billing.
   A ChatGPT Plus subscription does not cover API use; API credit is billed separately.
2. In the OpenAI dashboard, set a monthly budget for the project the key belongs to, so the
   assistant can never spend more than you want.

## Deploy on Vercel

1. Push this folder to a GitHub repo and import it in Vercel (framework preset: Other),
   or run `vercel` inside the folder. If the folder sits inside a bigger repo, set the
   project's Root Directory to this folder (the one holding `index.html` and `api/`).
2. In the Vercel project, open Settings > Environment Variables and add:
   - `OPENAI_API_KEY`: your key (required)
   - `FAMILY_CODE`: a short code the family types once (recommended; stops strangers using your credit)
   - `OPENAI_MODEL`: optional, defaults to `gpt-5-mini`
3. Redeploy so the variables take effect.
4. Check the assistant is live: open `https://<your-site>/api/chat` in a browser. You should see
   `{"ok":true,...}`. A 404 there means Vercel isn't using this folder as the project root.
5. Share the URL and the family code.

## Good to know

- The key stays on the server. The page and your family never see it.
- Each question sends the itinerary plus the last few messages, and answers are kept short, so cost per question is small.
- If you change the plan, update both `index.html` and the `ITINERARY` text at the top of `api/chat.js`.
- To change how the assistant behaves, edit the instructions in `systemPrompt()` in `api/chat.js`.
