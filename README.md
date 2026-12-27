**Credit:** I built Basher in 2024 by following [this events app tutorial](https://youtu.be/zgGhzuBZOQg) by Adrian Hajdin of JavaScript Mastery. Most of the code comes from it. The original is at [adrianhajdin/event_platform](https://github.com/adrianhajdin/event_platform).

### Steps to run this app

Simplest way to test this app is to go to the deployed version : [https://basher-sigma.vercel.app/]

The other method is to setup all the integrations namely:

- mongodb atlas cluster
- uploadthing account
- clerk authentication and webhook

and then add all the following environment variables:

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
CLERK_SECRET_KEY

UPLOADTHING_SECRET
UPLOADTHING_APP_ID

MONGODB_URI

WEBHOOK_SECRET // for clerk

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/

# Note: Creation of event might take time initially due to free version of uploadthing service which results in slow execution. Also due to lack of time some functionalities introduced in the code are left incomplete.

---

This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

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

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.
