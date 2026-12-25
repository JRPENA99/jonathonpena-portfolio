---
title: "Woodfox Coffee: A Simpler Storefront"
date: 2026-12-24
project: woodfox-roasters
status: live
tags: [web, ecommerce, ux, testing]
summary: Rebuilt the site around the products, cut it to three main pages, and made the cart work ahead of launch. Checkout stays closed.
images:
  - { src: ../../assets/projects/woodfox-storefront-product.png, alt: "The Woodfox Single Origin product page with size, grind and quantity options, an Add to cart button, and a note that checkout is closed." }
---

The October site explained the brand well but made people look for the coffee. This version puts the coffee first.

- **Three main pages.** Shop, Why Woodfox and Contact. The homepage is the shop. Our Story, Sourcing and Wholesale are gone, and their old links redirect.
- **A working cart.** Size, grind and quantity all work, and the cart keeps each combination as its own line. Coffees are marked "Coming soon" with "Price at launch".
- **Better on phones.** Two products per row, and a fix for a menu that opened with no height on every page except the homepage.
- **Checkout, written but not connected.** A small function looks up prices on the server and hands off to Stripe. It's tested against a simulated Stripe and isn't deployed.

One bug worth catching early: the live site runs on the `www` address, but the checkout function only trusted the bare domain. Browsers would have blocked every order on launch day. A test now keeps the two in step.

Next: connect the contact form, then real coffees, prices and shipping rates before checkout opens.
