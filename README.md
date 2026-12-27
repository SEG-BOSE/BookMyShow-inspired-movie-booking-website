# 🎬 Movie Ticket Booking Website: Workflow Documentation

A front-end prototype of a movie ticket booking platform, inspired by BookMyShow and built with **HTML5 and CSS3 only**. It contains no JavaScript, backend, database or payment processing.

> **Disclaimer:** This is a student prototype, not affiliated with BookMyShow or the named cinemas. Films, events, prices, theatres and showtimes are sample content. No booking is made and no ticket is valid.

## Table of Contents

1. [Project Introduction](#1-project-introduction)
2. [Project Objectives](#2-project-objectives)
3. [Website Features](#3-website-features)
4. [Technology Stack](#4-technology-stack)
5. [Project Architecture](#5-project-architecture)
6. [Repository Structure](#6-repository-structure)
7. [HTML Component Structure](#7-html-component-structure)
8. [CSS Architecture and Design System](#8-css-architecture-and-design-system)
9. [Movie Discovery Workflow](#9-movie-discovery-workflow)
10. [Search and Language Filtering Workflow](#10-search-and-language-filtering-workflow)
11. [Movie Details and Trailer Workflow](#11-movie-details-and-trailer-workflow)
12. [Theatre and Showtime Selection](#12-theatre-and-showtime-selection)
13. [Interactive Seat Selection Workflow](#13-interactive-seat-selection-workflow)
14. [Food and Beverage Selection](#14-food-and-beverage-selection)
15. [Booking Summary Workflow](#15-booking-summary-workflow)
16. [Ticket Generation and Presentation](#16-ticket-generation-and-presentation)
17. [Responsive Design Workflow](#17-responsive-design-workflow)
18. [Accessibility and User Experience](#18-accessibility-and-user-experience)
19. [Development Workflow](#19-development-workflow)
20. [Testing and Quality Assurance](#20-testing-and-quality-assurance)
21. [Performance Optimization](#21-performance-optimization)
22. [Future Improvements](#22-future-improvements)

---

## 1. Project Introduction

The website walks a visitor from movie discovery to a sample ticket. All "pages" are sections inside one `index.html`, and `style.css` controls which of them is visible and which selections are displayed.

## 2. Project Objectives

- Present a modern movie-booking experience with a clear visual hierarchy.
- Demonstrate multi-view navigation and interactive state without JavaScript.
- Adapt the layout to desktop, tablet and mobile widths.
- State clearly where the demonstration differs from a real booking system.

## 3. Website Features

### Complete booking journey

```mermaid
flowchart TD
    A["Movie Discovery<br/>#home or #movies"] --> B["Select Movie<br/>card link"]
    B --> C["View Movie Details<br/>#m0 to #m11"]
    C -->|Coming soon| X["Bookings not open"]
    C -->|"Book Tickets, then Continue to theatres"| D["Choose Theatre<br/>#book"]
    D --> E["Select Showtime<br/>#book"]
    E --> F["Select Seats<br/>#seats"]
    F --> G["Choose Food Add-ons<br/>#food"]
    G --> H["Review Booking Summary<br/>#summary"]
    H --> P["Demo Payment<br/>#pay"]
    P --> I["View Sample Ticket<br/>#confirm"]
```

| Stage | Purpose | Implementation |
| --- | --- | --- |
| Movie Discovery | Browse titles and events | Hero, scrolling rows, Movies grid |
| Select Movie | Open a title | Anchor link to `#m0`–`#m11` |
| View Details | Read about the film | Banner, synopsis, cast, trailer placeholder |
| Choose Theatre | Pick a venue (and date) | Radio groups `th` and `dt` |
| Select Showtime | Pick a time | Radio group `tm` |
| Select Seats | Mark preferred seats | Checkboxes `A1`–`J12` |
| Food Add-ons | Mark snacks | Checkboxes `f0`–`f4` |
| Booking Summary | Review choices | CSS shows the matching text; prices are fixed |
| Demo Payment | Illustrate payment methods | Radio group `p`; nothing is charged |
| View Ticket | Show a sample ticket | Poster, details and QR-style placeholder |

The flow is not enforced. Any section can be opened directly by its URL hash, and no step is validated.

### Feature comparison

| Feature | What works | What it does not do |
| --- | --- | --- |
| Navigation | Switches sections with `:target` | No server routing |
| City selection | Shows the chosen city in the header, summary and ticket | Does not filter theatres or movies |
| Search | Opens a panel with two quick links and a text field | Does not search |
| Language filter | Filters the Movies grid | Does not filter home rows |
| Seat selection | Toggles and lists chosen seats | No reservation, limit or live availability |
| Food selection | Toggles and lists items | No quantities or price changes |
| Coupons | Shows a message for the chosen code | No discount is calculated |
| Payment | Shows text for the chosen method | No payment fields or processing |
| Ticket | Reflects selections | Not issued, saved or scannable |

Other sections: Stream, Events, Plays, Sports, Activities, Offers, Gift Cards, My Bookings (static sample), User Profile (no sign-in, although the header button reads "Login"), List Your Show, Help and FAQ.

## 4. Technology Stack

| Technology | Role |
| --- | --- |
| HTML5 | Structure, native inputs, `<details>` menus |
| CSS3 | Layout, visuals, view switching and selection state |
| CSS `:target` and `:has()` | Script-free navigation and state display |
| Flexbox and Grid | Responsive layout |
| Google Fonts (Manrope 400, 600, 800) | Typography; the only external resource |

Posters and the QR-style graphic are drawn with CSS and emoji. There are no image files or package dependencies.

**Browser support:** `:has()` is essential. Use Chrome or Edge 105+, Safari 15.4+ or Firefox 121+.

## 5. Project Architecture

```mermaid
flowchart LR
    U["User input<br/>link, label, keyboard"] --> S["Browser state<br/>URL hash, checked inputs"]
    S --> C["style.css selectors<br/>:target, :checked, :has()"]
    C --> V["Visible view and selections"]
```

State lives only in the current page. The URL hash chooses the view. Do not rely on input selections surviving a reload.

## 6. Repository Structure

```text
.
├── index.html     # All views and sample content
├── style.css      # Design tokens, layout and interaction rules
└── WORKFLOW.md    # This document
```

No installation or build step is required. Open `index.html` in a supported browser.

## 7. HTML Component Structure

```text
body
├── header          city radios, logo, search, city menu, Login, navigation
├── main
│   ├── #m0–#m11    movie detail views
│   ├── #book → #seats → #food → #summary → #pay → #confirm
│   ├── secondary views (movies, events, offers, profile, faq, ...)
│   └── #home       hero, content rows, trending searches
└── footer          Explore, Account, Support links and disclaimer
```

`#home` must stay **last** in `<main>`: `.page:target~#home` hides it only when it follows the targeted view.

| Class | Component |
| --- | --- |
| `.page` | A switchable view |
| `.hero`, `.banner` | Home feature area and movie detail header |
| `.row`, `.grid`, `.card`, `.tile` | Content listings |
| `.poster` with `.p0`, `.p1`, `.p2` | CSS posters, coloured by `--h` |
| `.sr` + `label` | Visually hidden input with a styled control |
| `.chip` | Selectable option |
| `.v` | Hidden text revealed by a matching selection |
| `.theatre`, `.hall`, `.seat`, `.food`, `.ticket` | Booking components |

## 8. CSS Architecture and Design System

`style.css` is organised broadly as: font and tokens, base, header, pages and hero, cards and posters, booking components, footer, media queries, then selection display rules.

| Item | Actual value |
| --- | --- |
| Primary red | `--red: #E31837` |
| Dark ink | `--ink: #222432` |
| Grey background | `--grey: #f3f4f6` |
| Border | `--line: #e2e3e8` |
| Footer background | `#2b2d3b` |
| Success green | `#176b3a` (tags, times), `#1d8a4b` (seats) |
| Selection blue | `#1769e0` (seats, focus outline) |
| Typography | `15px/1.5 Manrope, system-ui, sans-serif` |
| Container | `.wrap`: `max-width: 1180px`, `padding: 16px` |
| Card radius | `.card`: `12px` |
| Primary button | `.btn`: red, white text, radius `8px`, padding `9px 18px`, weight `600` |
| Button variants | `.alt` (ink), `.light` (white with red text) |
| Button hover | `brightness(1.1)`, `translateY(-1px)`, `.2s` transition |
| Card hover | `translateY(-4px)`, larger shadow, `.25s` transition |
| Breakpoints | `max-width: 800px`, `max-width: 480px` |

## 9. Movie Discovery Workflow

1. The hero offers **Explore movies** beside three posters.
2. Home rows cover Recommended, Now Showing, Coming Soon, Tamil, Telugu and English movies, plus events, sports, activities and trending searches.
3. The **Movies** view shows the catalogue as a grid.
4. A card's **Book Tickets** link opens that title's detail view.

There are 12 fictional titles, four per language. Nine can be booked. *Madras Melody*, *Pushpaka Yatra* and *Redline Summer* are coming soon.

## 10. Search and Language Filtering Workflow

**Search** is visual only. Typing has no effect. The panel links to *Marina Nights* (`#m0`) and *The Last Orbit* (`#m8`).

**Language filtering** works in `#movies` through radios `lg0`–`lg3`:

```css
.filter:has(#lg1:checked) .card:not(.Tamil),
.filter:has(#lg2:checked) .card:not(.Telugu),
.filter:has(#lg3:checked) .card:not(.English){display:none}
```

`lg0` (All) has no hiding rule, so every card shows.

## 11. Movie Details and Trailer Workflow

Each detail view shows a poster, rating or "New", genre, duration, language, release date, synopsis and cast. The trailer box is a **placeholder** with no video.

For bookable titles:

1. **Book Tickets** is a `<label>` that checks the movie's radio in `#book`.
2. CSS then reveals **Continue to theatres**.
3. That link opens `#book`.

*Marina Nights* is checked by default, so its Continue link is visible immediately. Coming-soon views show a note instead of booking controls.

## 12. Theatre and Showtime Selection

`#book` offers, in order:

| Choice | Options | Default |
| --- | --- | --- |
| Movie (`mv`) | The nine bookable titles | Marina Nights |
| Date (`dt`) | Mon 28 Dec to Sun 3 Jan | Mon 28 Dec |
| Theatre (`th`) | PVR Cinemas, INOX, AGS Cinemas, SPI Cinemas, Luxe Cinemas | PVR Cinemas |
| Showtime (`tm`) | 10:00 AM, 1:30 PM, 4:45 PM, 7:30 PM, 10:15 PM | 7:30 PM |

Each theatre lists a location and formats. Times are the same everywhere and do not depend on the movie, date or city. Dates are hard-coded and will need updating.

## 13. Interactive Seat Selection Workflow

### Layout and identifiers

The hall has 120 seats: rows **A–J**, 12 seats each, with an aisle after seat 6. IDs combine row and number, such as `A1` or `J12`.

| Category | Rows | Displayed price |
| --- | --- | --- |
| Normal | A–C | ₹150 |
| Executive | D–G | ₹220 |
| Premium | H–J | ₹320 |

**Unavailable (sample):** `A8, B11, C3, D6, E9, F1, F12, G4, H7, I10, J2`. These use the `disabled` attribute.

### Visual states and legend

Each seat is a checkbox followed by its label:

```html
<input class="sr" type="checkbox" id="A1">
<label class="seat" for="A1">1</label>
```

| State | Selector | Colour | Legend |
| --- | --- | --- | --- |
| Available | `.seat` | `#1d8a4b` | Available |
| Selected | `.sr:checked+.seat` | `#1769e0` | Selected |
| Unavailable | `.sr:disabled+.seat` | `#b7b9c0` | Occupied (sample) |

### Selection display rules

The `+` combinator colours the seat. `:has()` lets a checkbox reveal text elsewhere on the page:

```css
body:has(#A1:checked) .sA1{display:inline}
body:has(.srow input:checked) .none{display:none}
```

The first rule shows "A1" wherever a `.sA1` span exists. The second hides "None selected". Each enabled seat has its own rule. Selections appear in row and seat order, not click order.

> Seat states are a static demonstration. They are not synchronised with a theatre database, and they are the same for every movie, theatre and showtime.

## 14. Food and Beverage Selection

| ID | Item | Sample price |
| --- | --- | --- |
| `f0` | Popcorn | ₹220 |
| `f1` | Coke | ₹120 |
| `f2` | Pepsi | ₹120 |
| `f3` | Nachos | ₹180 |
| `f4` | Food Combo | ₹399 |

A selected card gets a red border, pink background and "✓ Added". The summary lists the items or "None selected". The ticket does not list food.

## 15. Booking Summary Workflow

The summary reflects movie, theatre, city, date, showtime, seats and food.

**Prices are fixed** for a sample of two Executive seats and one popcorn, and do not change with selections:

| Line | Amount |
| --- | --- |
| Tickets | ₹440 |
| Food | ₹220 |
| Convenience fee | ₹40 |
| Taxes | ₹35 |
| **Total** | **₹735** |

Choosing `MOVIE50` or `SNACK20` shows an explanation but leaves the total unchanged. `#pay` offers UPI, Credit/Debit Card, Net Banking and Wallets as choices only. **Show demo confirmation** is a plain link.

## 16. Ticket Generation and Presentation

Nothing is generated. `#confirm` is pre-written markup whose matching poster and text are revealed by CSS. It is headed "Demo booking confirmed" and shows a sample booking ID, movie, theatre, city, date, showtime, seats and a ₹735 sample amount. The QR-style square is a CSS gradient and cannot be scanned.

To print, use the browser's Print command (Ctrl+P or Cmd+P). The **Print Ticket** disclosure only shows these instructions.

**Known issue:** print styles hide `header, footer, details, .note`. The `.note` rule also removes "No booking was made and this is not a real ticket" from the printout. Keep that disclaimer visible in print before sharing the project widely.

## 17. Responsive Design Workflow

| Width | Changes |
| --- | --- |
| All | Flexible hero type, auto-fill grid, horizontally scrolling rows, nav, dates and seat map |
| 800px and below | Header wraps, search takes a full row, hero wraps, banner and ticket stack |
| 480px and below | Two-column grid, narrower row cards, one-column footer, smaller poster titles |

## 18. Accessibility and User Experience

**In place**

- `lang="en"` and a responsive viewport tag.
- Native radios, checkboxes, links and `<details>` controls.
- ARIA labels on posters, food icons, the search field and QR placeholder.
- `.sr:focus-visible+*` draws a focus outline next to hidden inputs.
- `prefers-reduced-motion` disables transitions and smooth scrolling.
- Notes explain what is sample or unavailable.

**Gaps to address**

- City radios sit apart from their labels, so keyboard focus is not shown on the matching city.
- Seat labels read as numbers only, without row, category or price.
- Seat state relies mainly on colour.
- Seats are 30×28px, which may be small for some touch users.

## 19. Development Workflow

```mermaid
flowchart LR
    A[Planning] --> B[HTML Structure] --> C[CSS Styling] --> D[Component Development]
    D --> E[Interactive State Styling] --> F[Responsive Design] --> G[Accessibility Testing]
    G --> H[Quality Assurance] --> I[Deployment]
```

- [ ] **Planning:** define views, journey and sample data.
- [ ] **HTML:** add semantic sections with unique IDs.
- [ ] **CSS:** reuse the tokens.
- [ ] **Components:** reuse `.card`, `.chip`, `.btn` and `.poster`.
- [ ] **State:** add inputs, labels and matching selectors.
- [ ] **Responsive:** check both breakpoints.
- [ ] **Accessibility:** test keyboard, focus, contrast and screen reader output.
- [ ] **QA:** complete section 20.
- [ ] **Deployment:** publish both files together on any static host, such as GitHub Pages (suggested; no configuration is included).

### Maintaining and extending

**Adding a bookable movie** (using a new index `N`):

1. Add its card to the home rows and Movies grid, with the language class.
2. Add the `#mN` detail view before `#home`.
3. Add the `mvN` radio and label in `#book`.
4. Add `.vmvN` text in the summary and ticket, including the ticket poster.
5. Add `body:has(#mvN:checked) .vmvN` and `.nextN` rules.

**Adding a seat:** add the input and label, `.sID` spans in both the summary and ticket, and a `body:has(#ID:checked) .sID` rule. If a disabled seat becomes available, add its rule too.

## 20. Testing and Quality Assurance

- [ ] Every navigation and card link opens the intended view.
- [ ] All nine bookable titles carry through to the ticket.
- [ ] Coming-soon titles offer no booking control.
- [ ] City, date, theatre and time appear correctly.
- [ ] Every enabled seat appears in the summary and ticket; disabled seats cannot be selected.
- [ ] Food and language filters behave as described.
- [ ] Layout checked at desktop, 800px and 480px.
- [ ] Keyboard, reduced motion and print preview checked.
- [ ] Tested in Chrome, Edge, Firefox and Safari.
- [ ] HTML and CSS validated.

## 21. Performance Optimization

**Current strengths:** no scripts, image files or frameworks, and `display=swap` for the font.

**Possible improvements**

- Load the font with a `<link>` and `preconnect` instead of CSS `@import`.
- Minify files for deployment while keeping readable sources.
- Generate the repetitive seat markup and selectors at build time.
- Measure with Lighthouse before optimising; many `:has()` rules add style-matching work.

## 22. Future Improvements

None of these is implemented.

- [ ] Fix the print disclaimer and accessibility gaps.
- [ ] Calculate ticket, food and coupon totals.
- [ ] Add working search and city-based listings.
- [ ] Validate that seats are selected before continuing.
- [ ] Add real trailers and poster artwork.
- [ ] Add a backend and database for listings and seat reservations.
- [ ] Add authentication and booking history.
- [ ] Integrate a payment provider with server-side verification.
- [ ] Issue verifiable tickets with scannable QR codes.
