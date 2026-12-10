![Wake up, samurai GIF](/projects/danielmendoza-website/gifs/wake-up-samurai.gif)

## What comes up when you search my name

For a long time I wanted a website named after myself. Nothing fancy, just a place that was mine and looked cool.

The real reason is simpler: people search you up. A recruiter, a hiring manager, someone I met once. Whatever they find is my first impression, and I wanted that to be something I made. So this site is three things at once: a calling card, a digital resume, and a portfolio of the stuff I've built.

![Darryl from The Office GIF](/projects/danielmendoza-website/gifs/the-office.gif)

### Three hosts and a domain later

The first version lived on GitHub Pages. It was free, easy, and perfect for a static page. Then I wanted things to stick around: page views, blog comments, resume downloads. A static page can't remember anything, so I needed a database.

My next stop was Neon for the database and Vercel for hosting. Honestly, that workflow was good and straightforward. No complaints.

![Charmander GIF](/projects/danielmendoza-website/gifs/charmander.gif)

Then I bought my domain through Cloudflare, started poking around their other services, and figured that since I was already there, I might as well stay in the ecosystem. Now the site runs on Cloudflare Workers, and Neon still holds the data.

### Inspired by Night City

I used a free Figma account to design the basic UI and UX flow. I also used it to create the danielmendoza logo.

My starting point was this [Cyberpunk 2077 PPT template](https://dribbble.com/shots/21534554-Cyberpunk-2077-PPT-Template) on Dribbble, which I used as my design inspiration and reference doc. After all the redesigning, the only things left from it are the font family and how the text is styled.

![Cyberpunk 2077 logo GIF](/projects/danielmendoza-website/gifs/cyberpunk-logo.gif)

From there I pulled in the art styles and design ideas I kept coming back to. The biggest influence was CD Projekt Red's Cyberpunk 2077, especially its art and UI. I love that look, but a game menu is a lot to throw at someone who just wants to read your resume. So my spin was to keep the attitude and strip it down into something simple enough to work as a web page.

A few touches came out of that: a home screen that fades the logo and links out before you navigate, a header logo that morphs between my initials and my full name, and **English and Spanish** versions of the whole site. Under the hood there's a **markdown blog**, a **works** section (you're reading part of it), and an **about page** that pulls from the same data as my **downloadable resume**, so the two never drift apart.

### Lost in the Cloudflare dashboard

![Running through a maze GIF](/projects/danielmendoza-website/gifs/maze-runner.gif)

The code was the part I expected. The infrastructure was the part I didn't.

- **The Cloudflare dashboard.** There is a lot in there. Half the battle was just finding where things live.
- **DNS jargon.** A records, CNAMEs, IPv4. If you've never set up a domain, these are the instructions that tell the internet where your website actually is. Getting them wrong means your site simply doesn't show up, and the error rarely tells you why.
- **Troubleshooting blind.** When something broke, I often didn't know enough to even search for the right thing.

A few years ago, this is the stuff that would have made me give up. This time I had AI to help me find the right docs, explain the jargon, and point me toward answers. It was frustrating, but it was also an eye opener and honestly a fun way to learn how the web works below the code.

![WALL-E holding a plant GIF](/projects/danielmendoza-website/gifs/wall-e.gif)

### My biggest fans are robots

From what I can tell, most of my visitors are crawlers, AI scrapers, and other bots. Very important guests, clearly.

The funny part is that I built a public [dashboard](/dashboard) to show off the site's stats anyway: visitors, countries, devices, and resume downloads. Right now it's mostly a chart of robots reading my resume.

![T-1000 running GIF](/projects/danielmendoza-website/gifs/t-1000.gif)

My top country is the Netherlands, with 4,997 requests in a single week. Only 70 of those were actual page views, so someone over there keeps knocking on my door and never comes inside. Netherlands, if you're that interested, my resume is one click away.

That's fine. I set out to own my first impression, and I do. When someone does search me up, they land on something I designed, built, and deployed myself, and I learned a lot more about the internet getting it there.
