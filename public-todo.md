# TODO notes! I might wanna have some other place where this is synchonized.

There's an overall problem with maintaining the site as-is: There's a LOT of what's functionally boilerplate code in the HTML documents. After I'm done with this problem set I should figure out some way to have a little bit of downstreaming to make edits easier in the future (so probably JavaScript or CSS).

### Website... essentials? I'm not sure what to name this.

- Clean up this list. It seriously needs it.
- Fix index.html
    - Make index.html have links one on top of another, since main container is where main content is; It's the point of the homepage!
- Start a music directory inside /projects - four variants of the main music track I made should be in there!
- Start not-found.html
- Make a 'preferred theme' implementation that knows if light/dark should be the default. Favour light theme from now on.
- Add terminal shortcuts to /resources.html (probably Bash, I'll need to study to understand how to interpret this)
- Figure out a way to use JavaScript to start downstreaming; Have JavaScript auto-generate commonly-used HTML, like top navigation or footer content
- Learn how to make a dialoge box (i.e. Like Ena: Dream BBQ)
- Maybe have a separate style in /resources.html for code blocks? I haven't developed anything proper for this yet.
- Add to changelog page: Glossary, "Top-of-page" links
- TODO page has assessible design risk: I don't want to have a massive glossary thing at the very top of the page. Three proposed solutions:
  - (This might be Changelog-specific; It seems I'm about to redo how this page presents) Make newest log above glossary...? This doesn't make much sense after the changes I've made with how I'm storing my TODO logs; I cannot recall what I was thinking here.
  - (Not happening) Add an interactive menu that'd pop up when clicked on. I'm not doing this.
  - (*Maybe* with the desktop-large site variant) Allow page adjusting content so that leftmost glossary section shows leftside
- Add a way to have accurate headers/footers with consistent design with sitewide, likely with JavaScript (This should absolutely be a downstreaming idea)
    - Ensure email is on all footers
    - Ensure "Go home" link is on all footers
    - Ensure "Go to top" link is on al footers
    - Ensure "Powered by neocities" line is on all footers
    - Ensure GitHub link is on all footers; This is good navigation for anyone who wants to see my work quickly.
- Add a "Go to previous page" link on all subpages, ultimately flowing back to the homepage.
- Add a mobile layout variant on all (relevant) pages (Wait for redesign before doing this)
- Add a general directory page (which really should be the home page; I might need to redesign around that). "projects.html" should ideally have a primary focus on gamedev stuff; I was going to say that this extends to tutorials and the experiments, which is just what it is currently. Maybe it's just what has the most content right now?
- Fix "Active projects" text scrolling
- Change values for scrolling background's background-position animation to X 400% Y 400% site-wide; Delete scrolling-checkerboard-background-image from HTML docs
- Make sure style.css is removable, then delete it (Wait for redesign)
- Make a baseline HTML layout file to make new pages creation easier
- (When finished) Clean up all pages (Wait for redesign)
- Decide if there needs to be a local HTML tags reference
- "Three icons" idea for topmost header for homepage: Gamepad, Cube, Website, Pencil
```CSS
@keyframes animation-marquee-infinite-text-illusion {
    0% {
        transform: translateX(0%);
    }
    10% {
        transform: translateX(0%);
    }
    100% {
        transform: translateX(-50%);
    }
}
```
```HTML
<div style="display:flex; width: max-content; animation: animation-marquee-infinite-text-illusion 25s linear infinite;">
    <span style="flex: none; padding-right: 0;">&nbsp;Gabriel Habimana - Games developer |</span>
    <span style="flex: none; padding-right: 0;" aria-hidden="true">&nbsp;Gabriel Habimana - Games developer |</span>
</div>
```

### Big features

- Add a public bulletin board for easier feedback/input from visitors; Something like [this user's](https://00s.atabook.org/)'s public guestbook could be a good study point. I'll probably need to pick up PHP and SQL skills for this to work out. There's a ton of talented people on here. I might add a reference point page for sites I like when I get to it.
- Videos and sounds.
- Add background autoplaying videos for style points.
- (Maybe) Add an "Entertain me" variation of the page, as opposed to a "Keep it sober" variant we're going to assum as this site's default as it currently is. Although I should note this now: The original vision I had for this might not make as much sense as when I was first making this page; I'm sure I could still do it, but if I want to pursue this, then I'd probably either make it limited to its own playground subpage, or just make it another Godot idea. - I actually recently learned that you can use keyboard inputs for HTML pages via JavaScript; I might make the website itself work like a videogame UI with its own music!
- Add a "You're headed to" external site notifier for style points (which will likely require JavaScript)
- Prepare a site redesign:
  - If I'm still going to use the current footer design, have text contrast better.
  - Remove styles.css; I want to remove my training wheels.
  - Make sure all sober pages have layouts: Mobile, desktop (small); Desktop (big) will be dealt with much, much later. I can't tell if I want to have more compact, visual-heavy design, or very simple design that the bigger layouts will challenge me on yet.
  - Have the mobile-version "light theme"/"dark theme" button on the desktop (small) pages

### Gamedev-specific

- Finish tinkering with the main menu prototype and move on to making an actual character controller!

### Documentation, notes

- It doesn't feel good that the homepage doesn't feel like a decent dropping-off point for the rest of the site at large. I might start by having all relevant links inside the main content container? On that note, I might remove the sidepanel idea entirely from desktop layouts, or have them be less visually cramping.
- Add a file that notes where all Neocities files are being used in order to keep track of unenforced dependencies on both the website and on my tutorials (the XKB tutorial references content I'm serving from my Neocities portfolio site).
