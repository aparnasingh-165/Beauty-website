# Glowora - Beauty Products Website

A responsive beauty-products e-commerce website with a modern, user-friendly interface, built as a front-end student project.

## Features

- Responsive layout that works on mobile, tablet and desktop
- Product search and category filtering (Skincare, Makeup, Haircare, Fragrance)
- Product detail pages with images, descriptions and related products
- Login and Sign Up pages with form validation
- Multiple pages: Home, Shop, Product Details, About, Contact, Login, Sign Up

## Tech Stack

HTML, CSS, Responsive Web Design, UI/UX Design (plus a small amount of vanilla JavaScript for search, filtering and form handling)

## Project Structure

```
beauty-website/
├── index.html        # Home
├── products.html     # Shop with search and filters
├── product.html      # Product detail page (loads by ?id=)
├── about.html
├── contact.html
├── login.html
├── signup.html
├── css/style.css
├── js/
│   ├── products-data.js   # Product catalogue (edit to add products)
│   └── main.js            # Search, filter, auth and form logic
└── images/                # Product images (SVG)
```

## Run Locally

No installation needed. Download or clone the repository and open `index.html` in a browser.

```bash
git clone https://github.com/aparnasingh-165/beauty-website.git
cd beauty-website
# then open index.html
```

## Live Demo

After enabling GitHub Pages: `https://aparnasingh-165.github.io/beauty-website/`

## Adding Products

Add a new object to the `PRODUCTS` array in `js/products-data.js` and put its image in `images/`.

## Note

Login and Sign Up are front-end demos. Accounts are saved in the browser's `localStorage`, with no server or database, so do not use real passwords.

## Author

Aparna Singh - [GitHub](https://github.com/aparnasingh-165)

## License

MIT
