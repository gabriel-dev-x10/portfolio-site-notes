# TODO notes! I might wanna have some other place where this is synchonized.

I've cleaned up this site a bit more, and it's now about up to par for normal use.

---
### Website generalities.

- Start using the marquee banner again. It was fun.
- Rename music repository: gabriel-dev-music (This is what end-users see when downloading as a zip file; I also cannot find a 'change repository name' button at a glance, so I'll likely just delete the GitHub repository and make a new one with the same files - it's really not a big deal this time.)
- Git: Fix relevant origin setting:
  - git remote set-url origin git@github.com:gabriel-dev-music.git
- Fix mobile: Music is obfuscated!
- Fix mobile: Projects has desktop content in mobile! This currently breaks page bounds.
- Fix mobile: Resume page needs to have heartfelt's back to top link repaired.
- Start not-found.html
- Add a "Go to previous page" link on all subpages, ultimately flowing back to the homepage (mobile + desktop).
- Add terminal shortcuts to /resources.html (probably Bash, I'll need to study to understand how to interpret this)
- Maybe have a separate style in /resources.html for code blocks? I haven't developed anything proper for this yet.
- Add to changelog page: Glossary, "Top-of-page" links
- Experiment: Learn how to make a dialoge box (i.e. Like Ena: Dream BBQ) (Might wait until redesign for this one)
- Experiments: Videos and sounds, add background autoplaying videos.
- Add a "You're headed to" external site notifier for style points (which will likely require JavaScript)
- Start studying PHP/MySQL for guestbook. Hopefully this won't be the security nightmare I think it will be.
- Save some self-documenting templates for "Mark 1" design. I should be moving on to new site design once I'm at this point.


### Big features

- Prepare a site redesign:
  - Make sure style.css is removable, then delete it (Wait for redesign)
  - On sober, make navigation section a bit more visually distinct.
  - If I'm still going to use the current footer design, have text contrast better.
  - Remove styles.css; I want to remove my training wheels.
  - Make sure all sober pages have layouts: Mobile, desktop (small); Desktop (big) will be dealt with much, much later. I can't tell if I want to have more compact, visual-heavy design, or very simple design that the bigger layouts will challenge me on yet.
  - Have the mobile-version "light theme"/"dark theme" button on the desktop (small) pages
  - Figure out a way to use JavaScript to start downstreaming; Have JavaScript auto-generate commonly-used HTML, like top navigation or footer content
    - Ensure email is on all footers
    - Ensure "Go home" link is on all footers
    - Ensure "Go to top" link is on al footers
    - Ensure "Powered by neocities" line is on all footers
    - Ensure GitHub link is on all footers; This is good navigation for anyone who wants to see my work quickly.
  - Add a mobile layout variant on **all** sober variant pages
  - Change values for scrolling background's background-position animation to X 400% Y 400% site-wide (Probably going to be outdated, since new site design might not even use this.); Delete scrolling-checkerboard-background-image from HTML docs
  - (When finished) Clean up all pages (Wait for redesign)
  - Make sure template will have decent vertical document usage to prevent having a white space at the bottom of screens.
  - (Maybe) Make an HTML/CSS/JavaScript-focused copy/paste for interesting snippets for other people to more easily access.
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
- Add a public bulletin board for easier feedback/input from visitors; Something like [this user's](https://00s.atabook.org/) public guestbook could be a good study point. I'll probably need to pick up PHP and SQL skills for this to work out. There's a ton of talented people on here. I might add a reference point page for sites I like when I get to it.
- Add an "Entertain me" variation of the page, as opposed to a "Keep it sober" variant we're going to assume as this site's default as it currently is. Although I should note this now: The original vision I had for this might not make as much sense as when I was first making this page; I'm sure I could still do it, but if I want to pursue this, then I'd probably either make it limited to its own playground subpage, or just make it another Godot idea. - I actually recently learned that you can use keyboard inputs for HTML pages via JavaScript; I might make the website itself work like a videogame UI with its own music!

### Gamedev-specific

- Finish tinkering with the main menu prototype and move on to making an actual character controller!

### Documentation, notes

- It doesn't feel good that the homepage doesn't feel like a decent dropping-off point for the rest of the site at large. I might start by having all relevant links inside the main content container? On that note, I might remove the sidepanel idea entirely from desktop layouts, or have them be less visually cramping.
- Add a file that notes where all Neocities files are being used in order to keep track of unenforced dependencies on both the website and on my tutorials (the XKB tutorial references content I'm serving from my Neocities portfolio site).
