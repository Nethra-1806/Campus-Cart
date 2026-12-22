🛒 Campus Cart

A mini e-commerce web app for student supplies, built with HTML, CSS and vanilla JavaScript. Browse products, manage your cart and preview your order before checkout.

<img width="1339" height="628" alt="Screenshot 2026-12-22 132543" src="https://github.com/user-attachments/assets/220e2303-e00f-49d8-a445-7b6bdc22ab80" />


Features
Product cards rendered dynamically from a JavaScript array of objects
Add and remove items, with live item count and total price
Checkout preview in a modal window (demo only, no real payment)
Cart saved in localStorage, so it survives a page reload
Responsive layout with light and dark mode
Tech Stack
HTML5 (including the <dialog> element)
CSS3 (Grid, Flexbox, custom properties)
JavaScript (ES6+)
Getting Started

No installation or build step is needed.

bash
github:https://github.com/Nethra-1806

Then open index.html in your browser.

How It Works
The products array holds each item's id, name, price and icon.
The cart object stores quantities by product id, such as { "1": 2 }.
A single click listener handles every add and remove button.
render() uses filter(), reduce() and map() to update the cart, totals and order summary.
Adding a Product

Add an object to the products array in index.html:

js
{ id: 7, name: "Calculator", price: 550, icon: "🧮" }
Future Improvements
Search and category filters
Real product images
Checkout form with validation
Author

Nethra Kumar B.E. Computer Science and Engineering, V.S.B. College of Engineering Technical Campus
