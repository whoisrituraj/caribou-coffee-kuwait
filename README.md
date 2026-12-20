# Caribou Coffee Kuwait

**Mobile UI/UX design · Website architecture and development**  
[Rituraj Srivastava](https://github.com/whoisrituraj) · [Kuwait website](https://www.cariboucoffee.com.kw/) · [App Store](https://apps.apple.com/in/app/caribou-coffee-kuwait/id6474421059) · [Google Play](https://play.google.com/store/apps/details?id=com.alsayer.cariboucoffee)

Someone looking for a coffeehouse needs directions. Someone ordering a latte on the way to work needs to know which branch is preparing it and when to pick it up. The branch is the detail that connects both experiences.

**My role** was to design the mobile app experience for iOS and Android and to architect and develop the Kuwait website. My mobile contribution was limited to UI/UX design.

![Caribou Coffee Kuwait homepage with the store locator and a link to order in the app](https://github.com/user-attachments/assets/7da37a9b-9172-41d3-adac-18942ec4336b)

## Website architecture and development

I organized the website around two paths from the homepage. A visitor can find a branch directly on the web or follow the ordering link to the app.

| Visitor’s question | Website path | What a useful outcome looks like |
| --- | --- | --- |
| Where can I get coffee nearby? | Store locator → location search or category filter → branch details | The visitor can check the hours and open directions. |
| Can I order ahead? | Order on the app → mobile app or store listing | The visitor can reach the ordering experience from the homepage. |

The [store locator](https://www.cariboucoffee.com.kw/#store-locator) pairs a map with a list. The map helps someone recognize a neighborhood. The list makes opening hours, addresses and directions easier to compare without opening every marker.

![Kuwait store finder showing location search, category filters, branch details and map markers](https://github.com/user-attachments/assets/57abb2fa-9f43-4271-a18f-f00bb927b6f4)

## Mobile UI/UX design

### First visit and pickup

The opening screen offers guest access alongside sign-in. The menu puts the selected coffeehouse above search and categories. On the order summary, preparation status and expected pickup time appear above the item details. That hierarchy lets a customer glance at the screen and decide when to leave.

#### iPhone · [App Store screenshots](https://apps.apple.com/in/app/caribou-coffee-kuwait/id6474421059)

<p align="center">
<img width="19%" src="app-store-1.webp" alt="iPhone · Sign in or continue as a guest">
<img width="19%" src="app-store-2.webp" alt="iPhone · Browse categories and featured drinks at the selected branch">
<img width="19%" src="app-store-3.webp" alt="iPhone · Check points and membership benefits">
<img width="19%" src="app-store-4.webp" alt="iPhone · Review wallet balance and top up">
<img width="19%" src="app-store-5.webp" alt="iPhone · Track preparation and pickup time">
</p>

### Returning customers

Rewards and wallet balances answer different questions. The rewards screen shows points, membership benefits and expiry dates. The wallet shows spendable money in Kuwaiti dinars, top-up options and transactions. Keeping those units visible helps a customer distinguish a benefit they can redeem from money they can spend.

#### Android · [Google Play screenshots](https://play.google.com/store/apps/details?id=com.alsayer.cariboucoffee)

<p align="center">
<img width="19%" src="google-play-1.png" alt="Android · Sign in or continue as a guest">
<img width="19%" src="google-play-2.png" alt="Android · Browse categories and featured drinks at the selected branch">
<img width="19%" src="google-play-3.png" alt="Android · Check points and membership benefits">
<img width="19%" src="google-play-4.png" alt="Android · Review wallet balance and top up">
<img width="19%" src="google-play-5.png" alt="Android · Track preparation and pickup time">
</p>

## One branch, two customer journeys

A nearby coffeehouse can be the right destination for a walk-in customer and the wrong one for someone collecting an order. I would use proximity to suggest a branch during discovery, then keep the chosen pickup branch visible through checkout and tracking. If the customer moves, I would ask before changing that choice.

A useful design review would start with two branches on the same street. Ask a guest to select one, switch away from the app and return. Can they identify the pickup branch without restarting the order?

[See a proposed launch checklist for this journey](https://github.com/whoisrituraj/product-management-playbook#7-launch-and-distribution)

## How I’d evaluate the experience

I’d test whether a customer can find the right branch, then recognize that same branch before placing a pickup order. A fast checkout still fails the customer if the coffee is waiting across town.

| Task | Measure I’d start with | What I’d check alongside it |
| --- | --- | --- |
| Locate a branch | Share of locator searches that lead to directions | Searches with no results and repeated searches in the same area |
| Explore as a guest | Share of guest sessions that reach a product detail | Where customers leave when asked to sign in |
| Collect an order | Share of pickup orders collected at the intended branch | Wrong-branch cancellations and requests for help with order status |

These are proposed measures. No internal analytics or sales results are presented here.

---

Website captures come from the [live Kuwait site](https://www.cariboucoffee.com.kw/). Mobile artwork comes from the official [App Store](https://apps.apple.com/in/app/caribou-coffee-kuwait/id6474421059) and [Google Play](https://play.google.com/store/apps/details?id=com.alsayer.cariboucoffee) listings. The screenshots document the public experience and may reflect updates made after my work. Brand assets belong to their respective owners.

[Back to my portfolio](https://github.com/whoisrituraj)
