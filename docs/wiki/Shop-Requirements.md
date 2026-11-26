# Shop Requirements

The Layout reads everything from your shop. Nothing about Toolino is hard-coded. Here is what your shop's data needs so that each part looks as it does on [workbench.selldone.shop](https://workbench.selldone.shop). Workbench leads with the specification, so most of it comes from your products' own brand, SKU and spec. A section with no data hides itself; it never shows an empty box, and no fact is invented to fill one.

## Settings (yours to choose)

| Setting | What to set | What the Layout does |
| --- | --- | --- |
| **OAuth client id** | Set it up for your shop first | Sign-in uses your shop's own sign-in. Without it, sign-in leaves for Selldone and shows an error. |
| **Business model** | A normal shop with one seller | Workbench is made for one shop. |
| **Shop title** | The name you want read | It is drawn as the wordmark (in capitals, beside the bolt mark), the footer's name, the copyright, the tab icon's letter, the shop's mark and the page titles. |
| **Guest checkout** | Your choice | When guests may buy, the sign-in sheet offers "Continue as guest", the checkout's Contact card says "Checkout does not need an account", and a guest's account shows the orders kept on that device; otherwise the shopper signs in to place the order. |
| **Payment methods** | At least one, for your currency (cash on delivery is fine) | With cash on delivery, the service strip says "Pay on delivery" and the footer lists Cash on delivery. The product page's How to get it names your way to pay with its own description; Delivery and returns lists every way to pay with its description; the cart ("Pay in cash when the order arrives", or "when you collect it"), the checkout (**Place order** with cash on delivery or at pickup, else **Continue to payment**) and the order page name it. Without one, the checkout says "This shop is not taking payment right now" instead of showing Place order. |
| **Delivery ways** (transportations) | What you offer, each with a title, a fixed fee, a free-shipping threshold if you have one, a distance for a courier, its **days** and **time windows** | The service strip's door line (a way with no real limit: "Delivered to your door"; a courier limited to a real radius: "Delivered within n km"; post or worldwide shipping: "Ships to your address"), the footer's list of ways (each with its name and line), the product page's How to get it (each way with its fee; a courier's radius and windows; shipping's free-shipping threshold), the home's delivery promo (your door way's line), Delivery and returns (each way with its line, fee, windows and cash on delivery), the cart drawer, the cart's "How it reaches you", the delivery sheet, the checkout's method cards and windows, and the order page. A way without a title gets words from its kind ("<Shop> courier", "Worldwide shipping", "By post", "Pickup"). The windows (`time_spans`) are the choices at checkout; a window shows only for the way that offers it. |
| **Pickup point** | If orders can be collected: a Pickup way with a pickup point that has an address, a city, a location and a note that holds the hours, e.g. "Open daily, 8:00-18:00" | A Pickup way counts only with a pickup point. The service strip says "Pickup in <city>" (the point's own city; without one, "Pickup available"); the footer and the phone menu link the **Pickup point** page: its name, address, phone, its place on a map, when to collect (the way's own days and windows), the cost, your note and Directions. The product page's pickup line shows the street, the city and the opening hours, read from the note (a time range like `8:00-18:00`, `8:00–18:00` or `8:00 to 18:00`), else from the shop info's own hours line. With no hours anywhere, the hours are left out. Without a pickup point the page says so plainly. |
| **Checkout map** | On or off | On: the address sheet has a map and a pin. Off: it is a short form with search. |
| **Login modes** | Your choice | The sign-in sheet shows your shop's own ways in (social logins as you switch them on, an email code, phone). |
| **Currency, country, language** | Your market | Prices, the address form, and the language and currency pill in the service strip (the phone menu's "Language & currency" row). The pill shows even with one currency and one language ("EN · USD"). Workbench's own words are in English and Arabic; another language needs a few files (see [Customize](Customize#languages)). |
| **Home of the domain** | The shop page | The designed home is the shop page. A Page Builder page set as Home replaces it on `/`. |

## Shop info

The facts on the product page's pickup line, Contact, About and the sample pages come from the shop's own info (Selldone dashboard, the shop's contact information). Until it has loaded, every line built from it is left out, so no sentence is drawn half-made and then rewritten:

- **Address**, city, region and postal code: the product page's pickup line (the pickup point's street first), the About page (its lines and panels), Contact and the sample pages. The service strip's "Pickup in <city>" reads the pickup point's own city.
- **Location** (the pin on the map): the map on Contact. Without a location (or without a map key), Contact shows the map's calm water colour and the pin, nothing invented. The Pickup point page uses the pickup point's own location.
- **Open days:** "Open every day" or "Open n days a week", on the product page's pickup line, About and Contact's Hours card.
- **Phone** and **email:** Contact and the FAQ's "Still wondering?". The Pickup point page shows the pickup point's own phone.

## Collections (categories)

- Each **top-level category** is a **department**: a tile on the home's rail, an entry in **Departments** (with two of its own spec keys as quick links) and the phone menu (past eight, the first six and "Show N more"), a choice in the search's scope, a chip on the other listings and under the field notes, a link in the footer's Departments column (the first eight, then All departments), and its own page.
- Give each department an **image** in Selldone: it shows on the rail, in Departments and in the phone menu. Without one, its best seller's photo shows instead. Workbench does not use `col-<slug>.webp` for departments; only the About page's collection panels read it (see [Photos](#photos-for-the-photo-slots)).
- Give each one a short **description**: it shows under the department's name on its page (with the offer line when it has savings) and on the About page.
- Order them in Selldone: the rail, the menus, the chips and the footer keep your order. The home picks departments from their own data: **Side by side** takes the one with the richest spec (the most filter keys, with three tools or more), the two spec rows the biggest of the others that have a key spec.

## Photos for the photo slots

The home's hero (wide, and square for phones), the two photo promos and About are **photo slots**. Each reads one file from `skins/workbench/photos/` in the repository. The repository ships all 5 for Toolino (photos generated with Magnific (Freepik) for Toolino under the owner's Premium plan):

| File | Size |
| --- | --- |
| `hero.webp` (the hero, across the full width; the words sit on its dark left side) | 2400 × 1029 |
| `hero-sq.webp` (the hero on a phone, 560 px and narrower; it sits above the words) | 900 × 900 |
| `promo-battery.webp` (the battery promo, "Batteries matched to your platform"; only with a battery platform) | 1280 × 720 |
| `promo-delivery.webp` (the delivery promo, "How delivery works") | 1280 × 720 |
| `about.webp` (the top of the About page) | 1440 × 960 |
| `col-<slug>.webp` (a collection's photo on the About page's panels, where `<slug>` is made from its title: "Board & Card Games" → `board-and-card-games`; its address name in Selldone is tried too; the repository ships none) | 1040 × 780 |

- A slot without its file never shows an empty box, a caption or a file name: the hero shows the family's darkest band behind its words, a promo is left out (without both, the section hides), About shows your best sellers as cut-outs, and a collection without its photo shows its best sellers on the About page.
- No words, logos or price tags on any photo, and no product cut by the edge. Where the Layout's words sit over a photo (the hero's left side, the promos' top start corner) keep that part dark, calm and plain.
- The photos are part of the Layout, so a new one needs a new release, and each one is a file of the 300 the build may have. See [Customize](Customize#photos).

## Products

- The **main photo**, best as a **transparent cut-out** (PNG or WebP, the product alone on no ground). Every card, the spec table, the home's sections, the search suggestions, the product page and the cart set it on a white plate (a light neutral one in dark mode, the default), contained and never cropped; a photo with a coloured ground shows as a square, and a white ground as a lighter square in dark mode. More photos make the product page's gallery. The product page never draws the main photo much wider than its own pixels (about 1.4 times), so a larger original looks sharper.
- A **brand** (Selldone's product brand): the card's brand line (a link to the brand's tools), the spec table, the product page, the Brand filter, the **Brands** page and the home's brand tiles, the battery platforms, and More in <department> (the same brand first). The header's search matches it. Without brands, the Brands page says "No brands yet" and the brand parts hide.
- A **product code** (SKU): the product page (beside the brand, and in the spec sheet), the spec table and the search suggestions. The header's search matches it.
- A **price**, and a **discount** for a saving: the struck was-price, the saving (`−n%`) in the plate's corner, "Save $x (n%)" on the product page. **Price drops** (in the spec strip, the phone menu, the footer, the home's bento and its own listing) lists the tools with a live saving, the biggest first; the strip's, the phone menu's and the home's show only with live offers. A department's line and Price drops say "n% off every item" when every product has the same saving, else "Up to n% off".
- **Discount dates:** a deal with a real end date gets a clock on the product page. Without an end date there is no clock; no date is ever invented.
- **Pros** (Selldone's product pros, a title and a line each): the product page's Overview when the product has no article of its own, the cards' key specs when the department's filters leave room, and Compare's "Why pick it" (the first two).
- The product's own **article** (Selldone's product article): the product page's Overview.
- **Rating criteria** (for example "Power" or "Build quality"): shown as "No score yet" in the Reviews section's honest card until the first review; "No reviews yet" beside the stock.
- **Stock:** "In stock", "Only n left" at five or fewer, or "Out of stock" on the product page; the cart shows the stock too.
- **Variants** only when the product really has options: tiles with their own photo on the product page; a card's Add then says "Choose options" and opens the product.
- A **unit** (Selldone's `unit` field, for example "set"): "per set" in the cart drawer and the cart's lines, "Per set" in Compare, and the About page's sample text. Without one, the Layout says "item".
- **Sales:** Side by side, the spec rows whose values are not numbers, Against similar tools, More in <department>, the department pictures' fallback and the 404's products are ranked by Selldone's own sales count. With no sales yet, the shop's order comes first.
- Workbench reads up to **250 products** in one go; a larger catalogue shows its first 250 in the listings and on the home.

## Specs and filters

The filter bar, the cards' key specs, the spec table, the product page's spec sheet, its table against similar tools, the home's spec sections and Compare come from each product's **spec**:

- Write specs **flat**: `{"Group": "group", "Key": ["value"]}` with `spec_order`. A nested spec is not shown anywhere.
- **A department's filters** are its own spec keys: a key becomes a filter when at least half of the department's tools have it, it has 2 to 12 different values, none longer than 40 characters, and (with four tools or more) it is not different on every tool. Keep the values you want as filters short and shared. The kit rows, "Included Items" and "Tool Platform" are never filters. The department's filters, in your spec order, are also the spec table's columns (the first four; three below 1200 px), the cards' key specs (the first three that are not a "… Type" row), the Departments menu's quick links (two keys, four values each) and the rows of Side by side and Against similar tools; the first key that names a size, torque, capacity, range, voltage, length or diameter ranks the home's spec rows.
- Outside a department (every tool, a brand, the kits, the bare tools, search, Price drops) the filters are the departments the list spans, Brand, Kit or bare tool, and the power source and voltage keys.
- **Brand** (with two brands or more), **Kit or bare tool** (when the list has them), **Price** (up to four round bands from the live prices, with boxes) and **On offer** (whenever something on the page has a saving) come from the products too. Nothing else is invented, so a department may show fewer filters than another. `?brand=`, `?kit=kit|bare`, `?f=Key:Value` and `?price=lo-hi` open a filtered listing.
- The filters are dropdowns in one bar (on a phone, one row that scrolls sideways, each panel opening from the foot of the screen). They are read live from the products, so a spec change shows on the next visit. No category filter list is needed.
- Sort: Featured, Best sellers, Customer review, Price: low to high, Price: high to low, Newest. Price drops starts on Biggest saving; search starts on Best sellers.
- Compare shows the spec in your own groups, with the collections' "… Profile" groups as one "Profile".

Workbench also reads a few spec rows **by name** (the key, in any case):

- **Power Source** (for example "Cordless"): the spec strip under the header (up to three values that enough tools share), a filter and a spec table column outside a department, and the kit test below.
- **Voltage** (for example "20 V max"): the spec strip (up to six values; the "max" or "nominal" ones when there are two or more, the highest first), and the matching of batteries and battery platforms by the number before "V".
- **Battery Included** or **Power Package** (for example "2.0 Ah battery and charger", or "Sold separately"): **Kit** or **Bare tool** on the cards, the spec table and the product page, the Kit or bare tool filter, Tool kits and Bare tools in the spec strip and the footer, the home's kit or bare tool panels and the product page's kit note. Only for a cordless tool (a power source or value that says cordless, rechargeable or battery): a value with "Ah", "battery and charger", "integrated" or "Yes" is a kit; "No", "Sold separately", "Not included" or "None" is a bare tool. A tool without these rows is neither.
- **Tool Platform** (on the batteries and chargers, naming a brand and a voltage, 40 characters or fewer): the home's battery platforms (each with its batteries and the kit or bare tools of the same brand and voltage) and **Batteries that fit** on a bare tool's page (the products whose platform names the tool's brand and its voltage).
- **Included Items** (or "In the box", "What's in the box", "Package contents"), a list separated by commas or semicolons: **In the box** on the product page.

## Content

- **Articles** (blog posts) with **cover images**: the home's field notes show the four newest (Selldone's demo posts are left out); the field notes page shows every post as a dated row (the date, the title, its line and the cover), newest first, with a search once there are two or more and "More posts". A post shows its cover once: when its text opens with the same picture, that picture leaves the text and its caption goes under the cover. A post without a cover shows an empty plate in the rows and no cover on its page.
- In an article's text, **link the products** it talks about (`/product/<id>` links): the article has one panel of those products (four at most), "Shop this post", with "Add all". Without links, the panel shows the products the text names. Links inside a post's own text are underlined, the only underlined words in the Layout.
- **FAQ** entries: the FAQ page, grouped by topic (each entry's first tag), with the topics as chips. Until you add some, it shows sample questions (ordering a single tool, an account, delivery windows, shipping, pickup, the way to pay, the savings, specifications and safety, what is in the box) built from your shop's facts, under the sample label below.
- **About us, Terms, Privacy, Contact us** pages (Selldone's shop profiles). Until you write them, About, Terms and Privacy show sample text built only from your shop's facts (no invented history, names or reviews), under a clear "Sample text — the shop has not written this page yet" label. Your own Terms and Privacy headings become the page's index. Contact always shows your real lines and the message form; your own Contact text shows above the form.
- **Social links:** shown in the footer's legal row.
- Workbench's footer does not read a Selldone footer menu: its columns come from your departments, your delivery ways and the Layout's own pages (Help links Delivery and returns, Pickup point, Track order, Help and FAQ, Contact us, About us, Field notes, Terms of service and Privacy policy), and its legal row holds the copyright, your social links, Selldone's cookie settings and the "made with" credit.

## Checklist

- [ ] The shop's OAuth client id is set up
- [ ] The shop's title reads the way the wordmark should (it is set in capitals)
- [ ] Departments have an image and a short description
- [ ] Products have a cut-out main photo, a brand, an SKU, flat specs with short shared values (Power Source, Voltage, Battery Included or Power Package, Tool Platform and Included Items where they apply) and pros
- [ ] Some products have discounts, with end dates only where the deal really ends
- [ ] At least one payment method (cash on delivery is fine)
- [ ] Delivery ways with titles, fees, days and time windows; a pickup point with its city and location, whose note holds the hours
- [ ] The shop info has an address, a location on the map, open days, a phone and an email
- [ ] Articles with covers, linking the products they talk about
- [ ] FAQ entries, and your own About, Terms and Privacy
- [ ] The photos in `skins/workbench/photos/`: Toolino's kept on purpose, replaced with yours, or removed for the fallbacks
- [ ] The domain's Home is the shop page
