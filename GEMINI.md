# exNiche

exNiche finds products for sale at big retailers and well-known brand stores (deepest in Australia, also US fashion,
footwear and tools) and remembers what each listing cost before today.

- For a shopping request, call `search_products` with the product in `query` (2 to 4 words, brand first) and budget,
  country, size and colour in their own fields.
- Before calling something a deal, check `price_memory` on the result or call `price_history` on its url.
- For deals or gift ideas, call `price_drops`: listings whose recorded price really fell this week.
- Prices are in each listing's own currency, exclude shipping and tax, and are as last recorded. Before quoting a
  price, call `check_product_link` on the url, or tell the user to confirm on the retailer page.
- `watch_price` and `leave_standing_order` need the user's consent and their own email address.
- No match is not proof a product does not exist.
