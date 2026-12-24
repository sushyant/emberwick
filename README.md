# Emberwick

A website theme for burger and pizza restaurants, in plain HTML.

**[See the live demo](https://sushyant.github.io/emberwick/)**

[![Emberwick home page, with a large cheeseburger beside the headline](images/preview.jpg)](https://sushyant.github.io/emberwick/)

Emberwick is an invented restaurant in Hackney Wick, London. Every page in the demo is filled in, so you can see how the theme looks with a real menu in it.

## Pages

- [Home](https://sushyant.github.io/emberwick/): weekly offers, nine dishes, the booking form and a map
- [Menu](https://sushyant.github.io/emberwick/menu.html): twelve dishes with prices and allergens, then dips, drinks and afters
- [About](https://sushyant.github.io/emberwick/about.html): the oven, the ingredients and the dining room
- [Book a table](https://sushyant.github.io/emberwick/book.html): form, opening hours, directions and common questions
- A 404 page

## What it does

- **Order list.** Visitors add dishes, change the amounts and see the total. The list stays in their browser when they move to another page, and they send it by phone or email. There is no online payment.
- **Menu filter.** One press shows only burgers, pizza, pasta or chips.
- **Booking form.** It refuses past dates and Mondays, when the restaurant is closed. As it stands, it opens the visitor's email app with the request filled in.
- **Map.** Google Maps loads only after someone presses the button, so nothing is requested from Google before that.
- **Copyright year.** It changes by itself.

## Speed

The home page scored 100 in all four Lighthouse categories, on mobile and on desktop, in a local test on 24 December 2026. The first load was about 260 KB on mobile.

- CSS and JavaScript are inside each page, so the browser has no extra files to wait for.
- Photos come in AVIF and WebP at several sizes, and the phone version of the main photo has its own crop.
- The two fonts are served from the site itself and hold only the characters it needs.
- No jQuery, no Bootstrap and no other library.

## Search and accessibility

- Structured data for the restaurant, its opening hours, the menu and the booking questions
- A title, description, canonical link and share image for each page, and a sitemap
- Works with a keyboard, has labels for screen readers, and stops all movement for visitors who ask their device for less motion
- Tested at widths of 360, 390, 820, 1280 and 1440 pixels

## Use it

1. Press **Code**, then **Download ZIP**, and unpack it.
2. Open `index.html` in a browser. It runs without a server or a build step.
3. Change the text and prices in the HTML files, and put your own photos in `images/` under the same names.
4. Upload everything to any host. All links are relative, so a subfolder works too.

Before a real restaurant goes live:

- Replace `https://sushyant.github.io/emberwick/` in the page heads, `sitemap.xml` and `robots.txt` with your own address.
- Replace the address, phone number, email, prices and allergens.
- Replace the three customer quotes on the home and about pages. They are invented.

## Credits

Designed and developed by [Technolectual](https://technolectual.net) and [Sushyant Watkinson](https://sushyant.com).

Fonts: Oleo Script and Hanken Grotesk, under the SIL Open Font License 1.1. Both licences are in `fonts/`.

## Licence

Free for personal and commercial sites, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use, change and share it.

In return, keep the credit in the footer, with its links to Technolectual and Sushyant Watkinson, and say so if you changed the theme. The full text is in `LICENSE`. The two fonts keep their own licence.
