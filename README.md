# Pathline: candidate prototype

Pathline is a two-sided job marketplace. This prototype covers the candidate side, focused specifically on early-career professionals switching into a new kind of role or industry. Candidates tell short stories about their tangible professional experience, along with describing their ideal industry, and Pathline translates those stories into skills that industry hires for. The candidate is then shown matched roles in that industry where their previous experience already counts, plus "bridge roles" that build the skills their dream role calls for and provide other meaningful opportunities to the candidate.

**The main line for Pathline is: Matched on what you've done, not what you've been called.**

## What's in the repo

- `index.html`: the full prototype in one file
- [`Pathline_Strategy.pdf`](Pathline_Strategy.pdf): how I chose the wedge, which employers come first, how the employer side would work, and the risks associated with this product

Everything in the prototype is sample data. Sign-in is simulated, and the AI translations and matches are pre-computed.

## Why this wedge

Keyword matching fails career switchers more than anyone. They can often do the job, but their resume describes it in another industry's words. Pathline starts with early-career switchers and the startups hiring generalists who value range over a perfectly aligned resume, then expands to large companies' rotational and development programs.

The process for segmentation is in the strategy document.

## Walking through each step

1. **Get started:** Create a profile. The fields are pre-filled with a sample candidate, Maya, an insurance account manager.
2. **The basics:** Describe your dream role in your own words and why that kind of work matters to you. Pathline shows how it read your dream role, and that answer shapes the questions that come next.
3. **Your stories:** One question everyone answers regarding a story you are most proud of, and two tailored to the dream role. Any question can be swapped.
4. **Translation:** Your stories become skills, each backed by a quote from your own words. When Pathline isn't sure a claim is supported, it shows both versions and lets you choose. When a story hints at a skill without showing it, it asks a question instead of writing the answer for you.
5. **Matches:** A route from your current role to your dream role, with direct-fit roles and bridge roles. Save roles, refresh for new postings, or explore another dream role (you can keep your stories or add one for the new direction).
6. **Apply:** Each role page shows the hiring manager's requirements matched one at a time against your stories, gaps included. Attach a resume, add an optional note, and send your interest. Every employer commits to a decision, yes or no.
7. **Mutual match:** Once you show interest, an employer will contact you for a mutual match. In the demo, applying to Coverwise under "bridge roles" will give you a shortcut to see what the next stage could look like for a candidate, and the hiring manager's message references your actual work.

## Alternative features

- **Log in:** View an existing candidate, Nina, a process engineer with two dream roles already saved (product engineer and deployment strategist).
- **PM notes:** Can be toggled on the top right, showing the reasoning behind each screen. On role pages it also shows a keyword match next to the evidence match, so you can see how differently the two read the same person.

## Key decisions

- **Wedge:** early-career switchers, roughly 1–4 years in.
- **Unit of signal:** three short stories and a "why this kind of work" statement. Matching runs on the stories. A resume is required to apply, but not to get matched.
- **Who initiates:** the candidate expresses interest, the employer reviews, and a mutual match opens the conversation.
- **Transparency:** salary ranges on both sides, candidates approve their translation before anyone sees it, and every employer replies with a decision.
- **How the AI behaves:** every claim quotes the candidate. Uncertain claims are shown, not decided. Weak evidence becomes a question, never an answer written for them. Language that treats a role as a stepping stone is flagged, not rewritten.
- **Bridge roles:** framed as bridges only to the candidate. Employers just see a strong applicant who chose their role.

## Features not built in this prototype

- The employer side: posting roles, reviewing applicants, and the work-sample assessment that would follow a match (described in the strategy doc)
- Messaging and interview scheduling
- Email or push notifications for new matches, and showing candidates when an employer viewed their application
- Resume parsing
- Live AI calls

## How it was built

A single HTML, CSS and JavaScript file. I built it initially within Claude to visualize the product, then moved it into this repo and iterated on product and design choices with Claude Code.
