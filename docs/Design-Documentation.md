# Design Documentation — Restaurant Website UI Design (UX-RES-001)

**Student:** Srikesh · **Student Code:** DAS016454 · **Design Tool:** Figma
**Figma:** https://www.figma.com/design/4Ja0pmrfJRS3gfl7PJgZuZ/Restaurant-Website-UI-Design-%E2%80%94-UX-RES-001?node-id=2-152&t=X4KBFKMtqGaf7mg2-0
**Prototype:** https://www.figma.com/proto/4Ja0pmrfJRS3gfl7PJgZuZ/Restaurant-Website-UI-Design-%E2%80%94-UX-RES-001?node-id=2-152&t=X4KBFKMtqGaf7mg2-0&scaling=min-zoom&content-scaling=fixed&page-id=1%3A3&starting-point-node-id=2%3A152
**Task Link:** https://www.freeinternships.in/ui-ux-internship/virtual-ui-ux-internship-restaurant-website-ux-res-001.php

## Product
**Saffron Table** — an Indian fine-dining restaurant website for browsing the menu, ordering online, reserving tables and tracking orders, reflecting a warm royal brand identity.

## Screens
1. **Home** — Hero with Order Now / Reserve Table CTAs, featured dishes with prices and ratings, Weekend Thali Fest promotion, guest testimonial
2. **Menu** — Category tabs (Starters / Main Course / Desserts / Beverages), veg / non-veg / spicy filters, dish grid with dietary badges, sold-out overlay
3. **Dish Detail** — Large dish visual with thumbnails, ingredients, nutrition cards, add-on checkboxes, quantity stepper, Add to Cart
4. **Cart & Checkout** — Order items with quantities, promo code, delivery/pickup toggle, bill summary, payment options, Place Order
5. **Table Reservation** — Date picker, time slots with fully-booked state, guest stepper, table preference, reservation summary
6. **Order Tracking** — Status timeline (confirmed → preparing → on the way → delivered), live map panel, delivery partner card
7. **About & Gallery** — Restaurant story since 1998, stats, chef card, gallery grid, testimonial
8. **Contact & Location** — Map panel, address, opening hours, phone/email, contact form

Plus: Cover page, Design System page, Tablet Home (768px), Mobile Home + Mobile Menu (375px).

## Design System
Colors: Deep Red #9A1B1E (brand/primary), Orange #E86A17 (appetite accent), Cream #FFF8EE (background), Gold #C99700, Dark #2B1608. Dietary colors: Veg green #1B7A43, Non-Veg red #C0392B. Typography: Playfair Display serif headings, Poppins body. Spacing: 8px grid, 84px top navigation, 64px page margins, 18px card radius, 24px gutters.

## Key Design Decisions
- Warm palette (deep red / orange / cream) to feel appetizing and premium
- Elegant serif headings for fine-dining character, clean sans for menu scanning
- Dietary badges (Veg / Non-Veg) on every dish card — no guessing
- Prominent Order Now and Reserve Table CTAs in nav, hero and sticky mobile bar
- Sold-out, fully-booked, empty-cart, loading and confirmed states designed, not afterthoughts
- Reservation summary always visible beside the form
- Live order timeline + map + rider card reduces "where is my food?" anxiety
- Responsive: full nav → compact tablet nav → single column with sticky Order/Reserve bar

## States & Interactions
Loading skeleton for menu images, empty cart, unavailable reservation slot, order-confirmed success, sold-out dish overlay. Interactions: menu category filter transitions, add-to-cart micro-animation with cart count, dish image zoom on hover/tap, reservation date/time picker flow, order status progress animation, dissolve prototype transitions between all 8 screens.

## Learning Outcomes
Restaurant website design, menu hierarchy and dietary labelling, cart and checkout flow design, reservation date/time picker patterns, order-tracking timelines, warm color systems, serif/sans typography pairing, responsive design, and interactive prototyping in Figma.
