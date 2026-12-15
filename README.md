# GharBhojan

## Project overview

GharBhojan is a landing page for a homestyle tiffin service. It introduces the service and helps visitors find out how to order.

## Live website

[Visit GharBhojan](https://rajeshm100.github.io/AUSPIFY-TASK1-LANDING-PAGE/)

## Screenshots

![GharBhojan landing page displayed on desktop](screenshots/desktop1.png)

![GharBhojan landing page displayed on desktop](screenshots/desktop2.png)

## Project structure

```text
AUSPIFY-TASK1-LANDING-PAGE/
├── index.html          # Landing page content
├── styles.css          # Page styling and responsive layout
├── README.md           # Project documentation
└── screenshots/
    ├── desktop1.png     # Desktop preview
    └── desktop2.png     # Desktop preview
```

## Features

- Responsive layout for desktop and mobile screens
- Custom SVG illustrations
- Contact options for customer inquiries
- Static website suitable for hosting on GitHub Pages

## Built with

- HTML5
- CSS3
- SVG

## Responsive design

The page adjusts its layout for different viewport widths:

- **600px and below:** Feature cards appear in one column.
- **Above 600px to 900px:** Feature cards appear in two columns, with the third card centered below.
- **Above 900px:** All three feature cards appear in one row.
- **Below 768px:** The hero content and contact section use a stacked layout.
- **768px and above:** The hero content and contact section use side-by-side layouts.

At 768px and below, the contact illustration uses a smaller maximum width. The page also respects reduced-motion preferences by disabling smooth scrolling and button transitions.

## How to use

1. Browse the page to learn about GharBhojan.
2. Go to the order section.
3. Use an available contact option to ask about a meal.

## Run locally

Clone the repository:

```bash
git clone https://github.com/rajeshm100/AUSPIFY-TASK1-LANDING-PAGE.git
```

Open the project folder, then open `index.html` in your browser.

## Future improvements

- Add a menu with meal options and prices.
- Include customer testimonials.

## Known limitations

- Meal availability and prices are not displayed online.
- Orders are not processed directly through the website.
- The placeholder phone number, email address, and form ID must be replaced before the contact options can be used.

## Deployment

The website is hosted with GitHub Pages.
