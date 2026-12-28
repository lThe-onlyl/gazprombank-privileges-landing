# Gazprombank Privileges: Responsive Landing Page

A front-end layout practice project: a single-page landing for the "Gazprombank Privileges" service, built with HTML and SCSS. The page content is in Russian.

> This project was created for educational purposes only and is not affiliated with Gazprombank. The name, logos and images belong to their respective owners. The application form does not send any data to the bank.

![Landing page preview](preview.png)

## Page Sections

- Header and hero section with a free trial button
- Debit card benefits
- Improved rates for savings accounts and deposits
- Card application form
- "Gazprom Bonus" subscription with partner offers
- Connection steps and savings estimate
- FAQ and footer

## Tech Stack

- HTML5 semantic markup
- SCSS with variables and mixins, BEM methodology
- Mobile-first responsive layout
- Responsive images: `<picture>`, `srcset`, @2x versions for Retina displays
- SVG sprite for icons
- Self-hosted Noto Sans font (woff2 and woff)

## Breakpoints

| Width | Device |
|---|---|
| 360px and up | Mobile |
| 768px and up | Tablet |
| 1024px and up | Laptop |
| 1304px and up | Large desktop |

## Project Structure

```
├── privileges.html    # landing page
├── css/               # compiled styles
├── scss/
│   ├── global/        # variables, mixins, fonts, style reset
│   ├── blocks/        # BEM block styles
│   └── style.scss     # entry point
├── images/            # images and SVG sprite
└── fonts/             # Noto Sans font
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/<username>/gazprombank-privileges-landing.git
   cd gazprombank-privileges-landing
   ```
2. Open `privileges.html` in your browser, or run it with the Live Server extension in VS Code.

To recompile styles on change (requires Node.js):

```bash
npx sass --watch scss/style.scss css/style.css
```

## Possible Improvements

- Switch between the "No card yet" / "Already have a card" tabs with JavaScript
- Expand and collapse FAQ answers
- Add form validation and a phone number mask
