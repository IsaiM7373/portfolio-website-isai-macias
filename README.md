For this project, I wanted a clean layout that didn't feel clunky or rely on a random hamburger menu. I went with a split-pane style inspired by some developer portfolios I liked.

### 1. Sidebar (Left Pane)
* **Desktop:** Stays locked on the left side of the screen so my profile picture, title ("Future Network Admin"), and navigation links are always right there.
* **Mobile:** Turns into a compact sticky header at the top with a small avatar, my name, and a nav row that scrolls sideways. I moved my full bio over to the About page so people don't have to scroll past a wall of text just to see the actual content.
* **Navigation:** Switches smoothly between tabs without forcing the page to reload, and jumps back to the top of the page each time you change tabs.

### 2. Main Content Area (Right Pane)
This is where the different pages load, with a quick fade when you switch between them:
* **Home:** A hero welcome with two buttons ("View my project" and "About me"), plus a card with chips for what I'm currently studying (CompTIA Network+, Networking Fundamentals, System Configuration).
* **About:** My bio up top, then cards breaking down my education and goals and the networking/tech stuff I'm interested in.
* **Portfolio:** Pulls this project's repo straight from the GitHub API automatically and shows the name, description, language, stars, forks, and last updated date.
  * **Loading:** Shows a skeleton card while it waits on GitHub instead of plain "Loading..." text.
  * **Errors:** If something goes wrong (like GitHub rate limiting or a network issue), it shows a friendly message and a Retry button so people don't get stuck.

### 3. Design & Colors
* **Color Theme:** Dark slate and sky blue. I wanted something dark that looks sleek and makes project cards stand out without blinding anyone with a bright white background.
* **Design Tokens:** All the colors, the corner radius, and the font stack live in CSS variables at the top of the stylesheet, so I can change the look of the whole site in one place.
* **Grid System:** Uses CSS grid so everything stays responsive whether someone is on a phone, tablet, or desktop. The About cards and the repo card reflow on their own as the screen gets smaller.
* **Polish:** Cards lift and glow a little on hover, links and buttons have clear focus outlines for keyboard users, and animations turn off for anyone who has reduced motion enabled.
* **Fonts:** Just the system font stack, so there are no extra downloads and it loads fast.
* **Color Scheme**
    * Deep slate base `#0f172a`
    * Card/sidebar slate `#1e293b`
    * Border slate `#334155`
    * Sky blue accent `#38bdf8`
    * Deep blue accent `#0284c7`
    * Muted text slate `#94a3b8`
    * Error red `#f87171`