# MahiStore

A simple, responsive product showcase built with HTML and CSS. Browse a selection of products and follow links to view them on Amazon.

## Features

- Responsive product cards
- Product names, categories, descriptions, and sample prices
- “Buy Now” links to Amazon listings
- Optional Flask server for local preview

## Built With

- HTML
- CSS
- Python
- Flask

## Run Locally

### Open the page directly

Open `myhw.html` in your web browser.

### Run with Flask

1. Install Flask:

   ```bash
   python -m pip install flask
   ```

2. Rename `myhw.html` to `index.html`. The Flask app looks for a file named `index.html` when serving the home page.

3. Start the server from the project folder:

   ```bash
   python app.py
   ```

4. Open [http://localhost:8000](http://localhost:8000) in your browser.

## Project Files

- `myhw.html` — storefront page
- `myhw.css` — page styles
- `app.py` — optional Flask server

## Notes

This is a static demo storefront. The cart is a visual placeholder, and purchases are handled on the linked Amazon pages. Prices and availability may change, so check Amazon for current details.

Product photos are loaded from Unsplash and need an internet connection to display.



