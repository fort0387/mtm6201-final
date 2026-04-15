# mtm6201-final 
Green Garden Restaurant — MTM6201 Final Project
A fully responsive, accessible, three-page vegetarian restaurant website built with Bootstrap 

Process
Planning
I started with the Figma wireframes provided in the design brief, then created higher-fidelity mockups for three breakpoints: mobile (375 px), tablet (768 px), and desktop (1280 px). This helped me plan the Bootstrap grid column spans before writing any code.
Development
I set up the project folder structure first, then built a shared style.css with CSS custom properties (variables) to override Bootstrap's default colour palette. This made it easy to apply a consistent green brand colour throughout all three pages by changing a single variable.
I used Bootstrap's grid (container > row > col-*) for all layouts, and its component library for the navbar, pills/tabs, accordion, and form validation states. The <picture> element with srcset and media attributes was used for all hero and dish images to serve appropriately sized files at each breakpoint.
Challenges & Solutions
Challenge 1 — Responsive hero image The hero section needed to look good on both small phones and wide desktop monitors. I solved this by using a CSS clamp() function for font sizes, and a <picture> element with two srcset variants (600 px wide for mobile, 800 px for desktop).
Challenge 2 — Accessible tab navigation on the Menu page Bootstrap's pill tabs use role="tablist" / role="tab" / role="tabpanel" ARIA attributes. I had to make sure keyboard navigation worked correctly by testing tab-key and arrow-key behaviour, and ensuring the active tab was correctly communicated to screen readers via aria-selected.
Challenge 3 — Form accessibility Each input needed a visible <label>, appropriate autocomplete values, and aria-required="true". Invalid feedback messages are triggered by Bootstrap's .was-validated class on form submit, and I added JS to focus the first invalid field so keyboard/screen-reader users know where the error is.
Challenge 4 — Scroll-to-top button visibility I used a scroll event listener to toggle a .visible class that switches display from none to flex, avoiding layout shifts.
What I Learned
How to use CSS custom properties to theme Bootstrap without overriding dozens of individual classes.
The proper use of <picture>, srcset, sizes, and media for responsive images.
How to write semantic, accessible HTML: skip links, ARIA roles, aria-label, aria-current, role="region", and keyboard-operable components.
How to publish a static site to GitHub Pages from a repository.
The value of designing in Figma at multiple breakpoints before writing CSS — it saved significant rework time.
 Frameworks & Libraries
Asset
Source
Licence
Bootstrap 5.3.3
https://getbootstrap.com
MIT
Bootstrap Icons 1.11.3
https://icons.getbootstrap.com
MIT
AOS (Animate On Scroll) 2.3.4 (additional CSS library)
https://michalsnik.github.io/aos/
MIT
Playfair Display font
https://fonts.google.com/specimen/Playfair+Display
OFL
Nunito font
https://fonts.google.com/specimen/Nunito
OFL
mage Credits (Unsplash — free to use under Unsplash Licence)
All images are from Unsplash and are free for personal and commercial us
 Accessibility Features
Skip-to-main-content link
Semantic HTML5 elements (<header>, <nav>, <main>, <section>, <article>, <footer>, <address>, <blockquote>)
Logical heading hierarchy (h1 → h2 → h3)
All images have descriptive alt text
ARIA roles & attributes on interactive components (tabs, accordion, form)
aria-current="page" on active nav link
aria-label on icon-only buttons and social links
Keyboard-operable navbar, tabs, accordion, and form
Sufficient colour contrast (green on off-white)
role="alert" on form success message for screen readers
<iframe> map has a title attribute

Figma link https://www.figma.com/board/3nYAc51Fi2uE8BE0VI1Yom/Sans-titre?node-id=0-1&p=f&t=mDeBVKlK66PJH4I2-0