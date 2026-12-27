# FURSAD – Global Marketplace

A mobile-first React + TypeScript + Vite starter application.

## Included
- Somali and English language toggle
- Welcome / landing page
- 17 marketplace categories, including salons and beauty
- Search and category filtering
- Create listing form (local browser state only)
- Sign-in choice screens prepared as UI placeholders
- Responsive mobile and desktop layout
- Payment processing intentionally disabled

## Run locally / in StackBlitz
1. Open this folder as a project in a React + TypeScript Vite environment.
2. Run `npm install`
3. Run `npm run dev`

## Important production requirements
This is a working frontend starter, not a deployed production marketplace.
Before real users or money are involved:
- Connect Supabase project URL and anon key through environment variables.
- Implement and test Supabase Auth for Google, phone and Apple.
- Add database tables, row-level security, storage and moderation.
- Implement server-side owner/admin authorization.
- Implement verified ZAAD/eDahab/Mastercard integrations only after provider approval.
- The $2 one-time access purchase remains unimplemented and disabled.
- Add privacy policy, terms, abuse reporting, backups and security review.
- Build and test Android/iOS binaries using an appropriate build pipeline.

No private keys or payment account details are included.
