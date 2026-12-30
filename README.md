# Biz Basics

A web page that teaches cost, profit and breakeven using your own business idea. Breakeven is the point where your sales cover all your costs.

**Use it:** https://biz-basics.vercel.app

## Who it's for

New and small business owners who haven't studied finance. Every term is explained in plain language.

## What people do

1. **Your Biz:** name the business and one thing it sells.
2. **Costs:** enter monthly fixed costs, such as rent, and the cost of making or delivering one unit.
3. **Pricing:** set a price and see what each sale leaves after its own costs.
4. **Results:** see how many units it takes to break even each month.
5. **Explore:** move sliders to see what a different price, monthly fixed cost or number of sales would do.
6. **Glossary:** look up any term, with an example.

## The math

- What each sale contributes = price − variable cost per unit
- Breakeven units = monthly fixed costs ÷ what each sale contributes, rounded up
- Monthly profit = (price × units) − (variable cost × units) − fixed costs

If the price doesn't cover the variable cost, the page says so and shows no breakeven number.

## Where the numbers go

Nowhere. The calculations happen in the person's browser. The page doesn't save or send what they enter, so refreshing it clears everything.

## Change it

Everything is in `index.html`. There's nothing to install.

- **Wording and glossary:** edit the text in the page.
- **Calculations:** edit `recalcTotals` and `calculate` in the script.
- **Colors:** it uses the 3cslab brand.

To preview, open `index.html` in a browser.

To publish, push to `main`. Vercel updates the live page. GitHub Pages also publishes a copy at https://yingzhounyc.github.io/biz-basics/. Share the Vercel link, so everyone uses the same one.

## What it depends on

- **Chart.js**, loaded from jsDelivr, draws the charts.
- **Google Fonts** supplies the typefaces.

The page needs an internet connection for both.

## Known limits

- It covers one product at a time.
- It's a learning tool, not accounting or tax advice.
- Results can't be saved. People can take a screenshot or print the page.
