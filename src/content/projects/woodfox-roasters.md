---
title: Woodfox Coffee
summary: Website for a young specialty coffee company, now a product-first storefront getting ready to launch. Six versions in 2026, from a hand-built page to a three-page shop with a working cart and checkout closed until launch.
status: live
statusNote: Pre-launch · checkout closed
year: "2026"
type: Web product · ecommerce
categories: [web]
tech: [Astro, TypeScript, CSS, Data-driven catalog, Browser-stored cart, Stripe-ready checkout]
links:
  - { label: Visit live site, href: "https://woodfoxcoffee.com/", primary: true }
  - { label: View on GitHub, href: "https://github.com/JRPENA99/woodfox-roasters" }
cover: ../../assets/projects/woodfox-home.png
coverAlt: Woodfox Coffee homepage with the headline "Coffee you can actually taste." over coffee cherries being picked, and three coffee bags marked Coming soon below.
gallery:
  - src: ../../assets/projects/woodfox-storefront-product.png
    alt: The Single Origin product page with a green concept bag, bag size, grind and quantity options, an Add to cart button and a note that checkout is closed.
    caption: A product page before launch. Options and cart work; the price and checkout wait for launch.
  - src: ../../assets/build/card-woodfox-event.png
    alt: A Woodfox Coffee event-team NFC card with Save Contact, call, email and website buttons. Contact details replaced with placeholders.
    caption: Shared event-team NFC card. Contact details replaced for this screenshot.
    narrow: true
timeline:
  - when: Mar 2026
    title: "Version one: hand-built"
    body: A single hand-edited HTML and CSS site under the name Woodfox Roasters, with a hero video, product photos and a custom domain. It shipped, but every change meant editing markup, and a dozen commits in a row went to nudging the header logo.
    image: ../../assets/projects/woodfox-v1.png
    alt: The March 2026 Woodfox Roasters homepage with a large bold headline over a coffee photo.
    caption: March 2026, rendered from git history.
  - when: Sep 2026
    title: "Version two: a new voice"
    body: A redesigned landing page that moved from loud, all-caps type to an editorial serif and a calmer palette. The look got closer, but it was still static pages.
    image: ../../assets/projects/woodfox-v2.png
    alt: The September 2026 Woodfox homepage with a serif headline over coffee cherries on the branch.
    caption: September 2026, rendered from git history.
  - when: Oct 2026
    title: "Version three: rebuilt on Astro"
    body: Rebuilt as a content-driven site. Each coffee is a Markdown file with a status, so the menu changes with the harvest without touching the layout. Forms say plainly when nothing was sent, and the whole site ships about 3 KB of JavaScript.
    image: ../../assets/projects/woodfox-v3.png
    alt: The October 2026 Woodfox Roasters homepage built on Astro.
    caption: October 1, 2026.
  - when: Oct 2026
    title: "Woodfox Coffee: shop in preview"
    body: Renamed to Woodfox Coffee and added commerce, clearly marked as preview. Products, prices and bag art are placeholders, and checkout explains that payments aren't live.
    points:
      - Filterable shop and product pages with size, grind, and subscribe-and-save (15%)
      - Cart stored in the visitor's browser, so no accounts or server are needed
      - Checkout hands off to a hosted payment page through a configurable endpoint, so card details never touch the site
      - "Next: real products, then Stripe through a small serverless function"
    image: ../../assets/projects/woodfox-shop.png
    alt: The Woodfox shop page in preview mode, with a notice that products are placeholders and checkout isn't taking payments.
    caption: October 4, 2026. The preview shop.
  - when: Oct 2026
    title: Getting ready to launch
    body: Moved to woodfoxcoffee.com and prepared for production. Packaging mockups replaced the drawn placeholders, the palette shifted to forest, rust and copper, and every page was rewritten in a plainer, more human voice. Online ordering is switched off behind a config flag until payments are approved.
    points:
      - Three packaging concepts, labeled in development and not on sale
      - Copy rewrite with no new factual claims
      - Separate inboxes for general inquiries and orders
      - NFC cards for the owner and a shared event team
    image: ../../assets/projects/woodfox-v5.png
    alt: The October 2026 Woodfox Coffee homepage with the headline "Coffee you can actually taste." over coffee cherries.
    caption: October 2026.
  - when: Dec 2026
    title: A storefront, simplified
    current: true
    body: Rebuilt around the products and cut down to three main pages. The homepage is now the shop, and visitors can pick options and fill a cart. There are no prices yet and checkout is closed.
    points:
      - "Three main pages: Shop, Why Woodfox, Contact. Old links redirect"
      - Product options and photos driven by one data file
      - Two products per row on phones
      - Stripe checkout function written and tested against a simulated Stripe, not deployed
    image: ../../assets/projects/woodfox-home.png
    alt: The December 2026 Woodfox Coffee homepage, with a shorter hero and three coffee bags marked Coming soon directly below it.
    caption: woodfoxcoffee.com, December 2026.
featured: true
order: 1
---

## Overview

Woodfox Coffee is a young specialty coffee company. The site has to introduce the brand, explain how the coffees are chosen and, once the first coffees are ready, sell them.

It went through six versions in 2026, shown in the progression above. Each one was a response to what the previous one got wrong.

## The Problem

A roaster that buys by season has a menu that keeps changing. The early versions were hand-built pages, so every change to the lineup meant editing markup, and the copy leaned on generic coffee language.

## The Idea

Put the coffees first and keep everything about them in data, so the lineup can change without touching the layout. The shop and cart run in the browser, and payment will happen on a hosted checkout page once the business is ready.

## What I Built

- **A three-page structure**: Shop, Why Woodfox, Contact. Earlier versions also had Sourcing, About and Wholesale pages; those were cut, and the old links redirect.
- **A data-driven catalog.** Each coffee's status, sizes, grinds and photos live in one file that drives the shop, the product pages and the cart.
- **A shop you can use before launch.** Pick a size, grind and quantity and add it to a browser-stored cart that keeps each combination separate. Coffees say "Coming soon" and "Price at launch", and checkout stays closed.
- **A checkout function, not deployed yet.** It looks up prices itself instead of trusting the browser, verifies Stripe's signed messages, and refuses live payment keys unless they're explicitly allowed.
- **Packaging concepts** for three coffees, labeled in development and never presented as product specs.
- **NFC cards** for the owner and a shared event team. See [NFC Digital Business Cards](/projects/nfc-cards/).
- **Copy refinement.** Most of the iteration was in the words. "How we choose" became five short principles instead of a paragraph of adjectives.
- **Fast, responsive pages.** Static HTML with very little JavaScript, plus a pause control on the hero video.

## Ecommerce Considerations

GitHub Pages only serves static files, and a payment provider needs a small piece of server code to create a checkout session securely. That function is now written, with automated tests for the cart and checkout rules, so the secret key never touches the website. It isn't connected to Stripe yet, and the cart says checkout is closed rather than pretending to work.

## Challenges

- **Restraint.** Coffee branding tends toward the same visual clichés. Most of the design work was removing things, and in December that meant whole pages.
- **Truthful copy and commerce.** No sourcing claims the business can't stand behind, and no shop that looks like it takes orders when it doesn't.
- **A build bug worth remembering.** The production build silently dropped all CSS when the project sat inside a redirected folder. The fix was one Vite setting (`preserveSymlinks`); finding it meant comparing dev and production output file by file.

## What I Learned

Separating what changes from what doesn't was the best structural decision. Once coffees and products were data, the design could stay quiet and the business could move at the speed of the harvest.

## What's Next

- Finalize the first three coffees and their packaging
- Connect the contact form
- Set real prices and shipping rates, connect Stripe, then open checkout
- Publish independent lab results once there are real reports to share
