## Why I built randombranch

I wanted a sanctuary: a place to dump my creativity and give in to my habit of poking at new styles just to see what happens. No client, no spec, no one asking for a roadmap. Just a corner of the internet where I'm allowed to experiment.

The name came from pure laziness. If you've never used Git, here's the short version: **a branch is a separate copy of your project where you can try out changes without touching the main version.** If the experiment works, you merge it back in. If it doesn't, you throw the branch away and nobody gets hurt. Every branch needs a name, and good developers give theirs clear, descriptive ones. Whenever I couldn't be bothered to come up with a proper name, mine just became a random branch.

That turned out to describe the site perfectly: a place for experiments that might not go anywhere.

### A canvas, not a resume

This site isn't meant to list my job history. It's meant to show people my designs and what I come up with when nobody is telling me what to build.

So the first thing you see is an **interactive splash page built with Shaders**, with the randombranch name drifting around the screen. Further in there's an **image gallery that changes every day**: a scheduled job pulls fresh photos from Unsplash and stores them on Cloudflare, so the site looks a little different each time you come back. There's also a section for **animation experiments**, which is really just an excuse to keep trying new things.

Underneath all of that, I wanted it to stay **lightweight**. The pages are pre-rendered ahead of time with Next.js and served from Cloudflare Workers, so the fancy parts don't come at the cost of a slow first load.

### The bug that wasn't mine

Once it was deployed, the site kept showing up broken. Not once in a while: consistently. So I did what every developer does and assumed I'd messed something up. I went back through my code, my build, and my Cloudflare settings looking for the mistake.

There wasn't one. My internet provider was flagging `.xyz` domains as dangerous and blocking them. The site was fine for everyone else. It was only broken for me, at home, on my own network. I had spent all that time debugging a problem that lived outside my code entirely.

### Where it's at now

randombranch is live at [randombranch.xyz](https://randombranch.xyz), as long as your internet provider lets you in.

Like any good branch, it's never really finished. It's where I go to try out a new style, see if it works, and keep it or throw it away. That was the whole point.
