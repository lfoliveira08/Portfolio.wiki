text

index.html           Home
pages/               about, experience, projects, contact
styles/main.css      All styles
js/partials.js       Shared nav and footer, theme, accent, tab icon
js/main.js           Page interactions
js/globe.js          The globe (home page only)
assets/              Images and icons

How a page loads

Every page loads partials.js, which applies the saved theme and accent and then fills the navigation and footer from one shared definition. Then main.js adds the interactions. The home page also loads globe.js.

Why shared nav and footer?

Changing a link or the footer means editing one place, not five pages.

Common tasks
Add a page: add it to the link list in partials.js and copy an existing page.
Add a project: copy a project card and set its categories.
Change colors: edit the variables at the top of styles/main.css.

See also [[Theming and Accents]] and [[The Globe]].