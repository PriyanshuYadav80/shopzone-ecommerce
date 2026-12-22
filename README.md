# ShopZone - E-Commerce Website (Frontend)

A responsive e-commerce frontend built as a B.Tech IT project to demonstrate clean UI layout, reusable components, and mobile-first responsiveness. It includes a product listing page, product detail page, categories page, and a sample cart page using HTML5 and CSS3 (no frameworks).

## How to run

Double-click `index.html`, or open it in any web browser. No server, installation, or build step is needed. Every page uses the same `styles.css` file.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Home page: header, hero, categories preview, six product cards, about section, footer |
| `product.html` | Product detail page with a large thumbnail, features and related products |
| `categories.html` | Three category sections, each with reusable product cards |
| `cart.html` | Sample cart with item cards and a fixed order summary |
| `styles.css` | All colours, layout, hover effects and responsive rules |
| `README.md` | How to open the site and what is included |

## Features

- Responsive product grid using CSS Grid with `auto-fit` and `minmax()`
- Two-column product detail layout that stacks on smaller screens
- Category sections built from the same reusable card classes
- Sample cart layout with Flexbox rows and an order summary box
- Media queries at 900px and 600px for tablets and mobile phones
- Semantic HTML: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`
- Reusable CSS classes and CSS variables for consistent colours and spacing
- CSS gradient thumbnails (no external image files/assets needed)

## Technologies

HTML5, CSS3, CSS Grid, Flexbox, media queries, CSS variables, semantic HTML.

## Project scope

This is a frontend-only project for learning and interview demonstration. There is no backend, database, login, or real checkout. Cart quantities/totals are static sample data and the checkout button is UI-only.

## Future improvements

- Add cart state with JavaScript (add/remove/update quantity).
- Connect to a backend API and database for products/orders.
- Add authentication, checkout flow, and payment integration.
