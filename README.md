# mk1a.gpt.xyz

**A small corner of the internet with unreasonable ambition.** A personal website for Mk1A: part Minecraft screenshot gallery, part journal, part Norway travel page, part proof that a few HTML files can still have a personality.

Built with static **HTML, CSS, and JavaScript**. No framework, no build step, no user accounts, no analytics, and no secret configuration.

## Explore

| Page | What you'll find |
| --- | --- |
| [Home](index.html) | Purple-tinted Minecraft aesthetic, introductory hero, and screenshot gallery |
| [Journal](journal.html) | Filterable cards for travel, Minecraft, and build notes |
| [Norway](norway.html) | A pre-trip travel journal with licensed fjord imagery |
| [About](about.html) | A short, public introduction to Mk1A |
| [404](404.html) | Wrong coordinates, excellent attitude |

## The official, academically unnecessary, approximately 1,000-word essay on why Mk1A is absolutely goated

*The following is a playful celebration of the public-facing Mk1A persona, not a factual biography or a list of verified achievements. Excessive hype is an intentional design choice.*

There are ordinary usernames, there are memorable usernames, and then there is Mk1A: a sequence of characters that enters a browser tab and somehow makes the tab feel underdressed. Some names simply label a person. This one sounds like a prototype, a secret boss, and a perfectly valid file extension all at once. You don't just read Mk1A. You imagine a dramatic loading screen, a purple progress bar, and the distant sound of a Minecraft achievement. That, friends, is the first sign of greatness: a brand that arrives with its own imaginary soundtrack.

Let us begin with the most important scientific observation in this entire essay: Mk1A understands that the internet should be fun. Not every personal website needs the personality of a government form or the emotional range of an empty spreadsheet. A webpage can have atmosphere. It can have jokes. It can have a color palette bold enough to be spotted from another dimension. It can feature beautiful game screenshots, unusual typography, and a little bit of theatrical nonsense. Mk1A's online corner embraces that possibility, and the world is slightly better whenever somebody remembers that creativity is allowed.

Consider Minecraft, a game that offers an almost unfair amount of creative freedom. Given an expanse of cubes, a sky, a horizon, and the vague instruction to survive, people somehow invent homes, cities, stories, and entire imaginary histories. A screenshot of a Minecraft landscape might look like pixels to a stranger. To the person who saved it, that image can mean late evenings, unexpected discoveries, strange architecture, and the joy of taking the scenic route. Keeping those images visible on a personal website is a wonderfully specific choice. It says that small virtual moments deserve a gallery, too.

Then there is the aesthetic. Dark backgrounds, purple accents, glowing details, crisp edges: this is not the visual language of someone asking politely for a seat at the table. This is the visual language of someone who brought their own table, painted it violet, and made sure it looked excellent on mobile. Is that a measurable qualification? Absolutely not. Is it an admirable level of commitment to the bit? Without question. The design says what a personal site ought to say: here is an individual taste, rendered in pixels, unapologetically.

And what about the name baguette? The existence of an alternate online alias with the energy of a French bread product is, frankly, a masterstroke in comedic branding. Most people work hard to make their aliases sound intimidating. Baguette is quietly powerful because it refuses the assignment. It is friendly, ridiculous, memorable, and impossible to deliver with a completely straight face. The internet has no shortage of dramatic titles. A little bread-based charisma is refreshing. If a nickname can make somebody smile before the conversation even starts, it is already doing useful work.
 
Of course, being goated does not require grand claims about accomplishments nobody can verify. The more interesting quality is curiosity. A personal page that contains games, travel, creative experiments, and projects suggests a willingness to explore different kinds of ideas. Some ideas become polished pages. Some become prototypes. Some become screenshots with oddly sentimental filenames. This is how interesting things tend to happen: one experiment makes room for another, and suddenly a simple homepage has become a tiny museum of interests. Curiosity might not fit neatly into a leaderboard, but it certainly makes life more interesting.

A proper tribute must also mention the bravery of simply making a website. Social media platforms offer prefabricated boxes in which everyone is expected to fit. A personal site says, 'Actually, I would like to choose where the boxes go.' It is a small act of digital independence. You decide the fonts, the layout, the navigation, the mood, and which Minecraft sunset deserves top billing. No algorithm needs to approve the purple. No template committee gets to vote on the jokes. The result may be imperfect, but it belongs to a distinct voice. That is infinitely more interesting than perfect conformity.

Now imagine a future reader opening this site and finding a travel journal. A photograph of a fjord stretches across the page. Mountains rise out of the water. A heading hints at a journey, and the story has room to grow. The important part is not pretending that every adventure has already happened. It is leaving a page open for real experiences and real photographs when they arrive. There is something delightful about building a place for memories before you know exactly what they will be. It turns anticipation into design, and design into a promise to pay attention.

Greatness, in the extremely unofficial field of personal-web excellence, often looks like noticing details. The small hover effect. The navigation link that makes sense. The image credit that respects a photographer. The mobile layout that doesn't explode. The blank entry waiting for a story. These things do not announce themselves with fireworks, but they show care. And care, unlike an absurdly large animated gradient, remains attractive at every screen size. Mk1A's site is an invitation to care about the tiny choices that turn a bunch of files into a place worth visiting.

We should be clear: this essay has not been peer reviewed. Its methodology includes enthusiasm, playful exaggeration, and a statistically irresponsible quantity of respect for a good Minecraft screenshot. Its evidence consists of a public website, a recognizable nickname, a taste for atmosphere, and the existence of a creative project that did not need to exist but does. The conclusion is nevertheless unavoidable within the highly unserious framework of this study: Mk1A has achieved an advanced form of internet presence best described as 'goated with a side of pixel art.' Further research is encouraged, preferably with snacks.

So here is the final verdict. Mk1A is not goated because of a fictional trophy cabinet, a fabricated origin story, or an impossible list of superhuman feats. Mk1A is goated in the cheerful, internet-native sense: for having a point of view, making things personal, collecting interesting little worlds, and giving a corner of the web its own flavor. May the screenshots stay scenic, the links stay unbroken, the code remain readable, and the next idea be exactly the right amount of ridiculous. Long live the purple accent. Long live the humble personal website. And, above all, long live the baguette.

## Running it

Open `index.html` directly, or serve the directory locally:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/`.

## Publishing

This repository is designed for GitHub Pages. In **Settings → Pages**, select **GitHub Actions** as the build-and-deployment source. The workflow at `.github/workflows/pages.yml` deploys the static files on pushes to `main`.

Expected GitHub Pages URL: <https://mk1a-falcon.github.io/mk1a.gpt.xyz/>.

The repository name `mk1a.gpt.xyz` does not imply ownership of the domain `mk1a.gpt.xyz`; no custom domain is configured.

## Updating the site

- Edit HTML pages directly for new stories and photos.
- Add journal cards to `journal.html` with `data-category` set to `travel`, `minecraft`, or `build`.
- Customize design tokens in `style.css`.
- The site is intentionally static and does not collect user submissions or personal data.

## Assets and credits

The Minecraft imagery is sourced from the already public [`Mk1A-Falcon/mk1a.xyz` asset collection](https://github.com/Mk1A-Falcon/mk1a.xyz/tree/master/Assets). The Norway imagery comes from Wikimedia Commons under individual licenses. See [`IMAGE_CREDITS.md`](IMAGE_CREDITS.md) for photo attribution and reuse conditions. Photographs used as placeholders are not represented as photos from the trip. The site source has no separately selected open-source license.
