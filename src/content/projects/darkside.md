![Sneaking around quietly GIF](/projects/darkside/gifs/sneaking.gif)
## Why I built Darkside

When the pandemic hit, my "office" became a corner of a bedroom I shared with my uncle. He had to wake up early, so I made a quiet rule for myself: once it got late, the lights stayed off. I'd work by the glow of my monitor and try not to make my presence known.

That worked fine until I opened Jira.

If you've never used Jira or Confluence, here's what you need to know: back then there was no dark mode. It was just a solid sheet of pure `#ffffff`. In a dark room, every time I clicked into a ticket it was like someone tossed a flashbang at my face. For a second I'd be completely blind, squinting and waiting for my eyes to adjust, hoping the light wasn't bright enough to wake my uncle.

![Blinded by a bright screen at night GIF](/projects/darkside/gifs/blinded.gif)

### The duct-tape phase

My first fix was about as scrappy as it gets. I wrote a small JavaScript snippet that inverted the page, and every time I opened Jira I'd pop open DevTools, paste it in, and run it. It worked, but it got old fast. Refresh the page? Do it again. New tab? Do it again.

![Anakin Skywalker GIF](/projects/darkside/gifs/anakin.gif)

Eventually I came across an old GitHub repo that did basically the same thing as an extension: it inverted the page to fake a dark mode. That was better, but it inverted everything. Photos, logos, avatars all came out looking like film negatives. It solved the flashbang and created a whole new problem.

### Making it mine

So I decided to build my own. My goal wasn't just "make it dark." Not every website is the same, and I still wanted to see a site the way its designer intended, just without hurting my eyes. Instead of one blunt invert switch, I wanted a few gentler options: **brightness**, **contrast**, and **warmth (sepia)**. Sometimes you want full dark mode, and sometimes you just want to take the edge off.

![Star Wars Episode III GIF](/projects/darkside/gifs/episode-iii.gif)

With some help from AI, I got those controls working, and Darkside slowly turned into something I actually reached for every day instead of a hack I put up with.

### The parts nobody warns you about

The code was only half the work. Some of what I ran into:

- **Sites that fight back.** Some websites run scripts that watch and rewrite their own HTML, and those scripts would clash with the styles I was injecting. Things broke in weird, very site-specific ways.
- **Syncing and saving preferences** so your settings actually stick around.
- **Learning how Chrome extensions really work.** Permissions, content scripts, how all the pieces talk to each other.
- **Branding.** Coming up with a name, a look, and a design turned out to be harder than I expected.

![Yoda GIF](/projects/darkside/gifs/yoda.gif)

The hardest part, and the one that almost made me quit, had nothing to do with code. Publishing on the Chrome Web Store means registering and paying as a developer, and whatever personal information you use there gets shown publicly on the listing. Untangling my personal details from that listing was a headache. In the end I created a separate persona to publish under and keep some of my information private. That persona is **randombranch**, and it ended up becoming its own thing.

### Where it's at now

I still use Darkside every day. As far as I know I'm also its only daily user. Not even my friends use it. 😅

That's fine. Darkside taught me that anyone can build a useful tool, and that the best reason to build one is a problem you run into yourself. Mine was a white screen in a dark room. Darkside fixed that, and now I can keep looking at my screen a lot longer than I used to.

![Darkside GIF](/projects/darkside/gifs/darkside.gif)
