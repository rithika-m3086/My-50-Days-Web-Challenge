# Day 01 - Semantic HTML

Today's task was building the basic HTML structure for a community landing page,
using proper semantic tags instead of just divs everywhere.

## What I built
- header with a nav bar (logo + links)
- main section split into 4 parts: hero, about, initiatives, core team
- footer with copyright + social links
- added ARIA roles as the bonus (banner, navigation, main, contentinfo)

## What I learned
Honestly didn't realize how much semantic tags actually matter until I read into it.
Like <article> isn't just a "fancy section" - it's supposed to be content that could
stand on its own if you pulled it out of the page (like a blog post or project card).
Also learned only one <h1> is allowed per page, which I didn't know before.

The ARIA roles felt a bit redundant since HTML5 tags already do most of that job in
modern browsers, but apparently older screen readers still rely on them so it's a good
habit either way.

