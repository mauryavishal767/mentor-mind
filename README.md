## Deployed here 
 - [Mentor Mind](https://mentor-mind-nine.vercel.app/meetings)

## Mentor Mind — Real-Time AI Agent Video Calling & Meeting Intelligence Platform

Mentor Mind is a full-stack AI-powered video calling application built for real-time, role-driven conversations with custom LLM agents. Rather than just summarizing calls after the fact, it lets you spin up custom agents tailored to specific roles—such as a teacher, mentor, peer, language tutor, interview coach, or sales assistant—and talk with them live in a familiar Zoom-style call interface.

After a session wraps up, meetings transition into background processing to generate structured notes, searchable transcripts, and video replay, alongside a context-aware AI chat that answers questions grounded in what happened during the call.

#### Key Features
 - Custom Role-Based AI Agents: Create agents with tailored instructions and personalities (e.g., teacher, mentor, peer, or custom roles) and join live calls with real-time voice/video interaction.
 - Meeting Lifecycle & Lobby: Schedule upcoming calls, check camera and microphone permissions in a pre-call lobby, and track meeting statuses across upcoming, processing, and completed states.
 - Asynchronous Post-Call Processing: Automatically trigger background workflows when a call ends to generate structured topic/timestamp summaries, capture transcripts, store recordings, and persist results.
 - Post-Call Review Hub: Replay call recordings, browse formatted markdown summaries, search transcripts with highlighted matches, and ask follow-up questions in a meeting-aware AI chat.
 - Authentication & Responsive UI: Support email and social sign-ins, mobile-friendly drawers and modals, and branch-based pull request workflows with automated AI code reviews.

#### Technologies Used
 - __Frontend & Full-Stack Framework__: Next.js 15, React 19, TypeScript, Tailwind CSS v4, Shadcn/ui, React Markdown
 - __Data & API Layer__: tRPC, TanStack Query, Drizzle ORM, PostgreSQL (Neon)
 - __Real-Time Audio/Video & Chat__: Stream Video SDK, Stream Chat SDK
 - __AI & Background Workflows__: OpenAI (Realtime API & AI summaries/Q&A), Inngest (background jobs & AgentKit workflows)
 - __Auth & Dev Workflow__: Better Auth, Git/GitHub PR workflow, CodeRabbit

   
---

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
