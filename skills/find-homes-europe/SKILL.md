---
name: find-homes-europe
description: Find homes, apartments, land and commercial property for sale or long-term rent in Portugal, Spain, France, Italy, Germany, Austria, Switzerland, Belgium, the Netherlands, Luxembourg, Denmark, Sweden, Norway, Finland, Iceland, Estonia, Latvia, Lithuania, Poland, Czechia, Slovakia, Hungary, Slovenia, Croatia, Greece, Malta, Cyprus, Monaco, Andorra, San Marino and Vatican City. Filters by city or region, price, bedrooms, size and property type, and searches the listing photos for what the user wants to see, such as a garden, a sea view, exposed beams or a pool. Shows the results as cards with photos and a link to each listing, and gives a listing's full details and price history. Use for house hunting, apartments to rent, homes under a budget or a property search in any of these countries, even when the user names only a city or does not name a tool. Not for holiday rentals, valuations, or the UK, Ireland or the US.
---

# Find homes in Europe with One Place

Use the One Place tools for this request: `search_listings`, then `show_listings`, then
`get_listing` for follow-up questions. They search current listings from agencies and portals in
the countries above, so do not scrape listing sites for a place that One Place covers.

## 1. Search with every criterion the user gave

Call `search_listings` once with all the criteria that the user stated. Do not add criteria that
the user did not state.

- `location`: the place as precise as the user gave it, with the country when you know it.
  Examples: "Lyon 3e, France", "Lisbon", "Costa Brava, Spain". Omit it only when the user named no
  place.
- `location_kind`: set it when you know what kind of place it is (city, district, region, street,
  natural feature).
- `radius_km`: set it only when the user gave a distance ("within 10 km of Annecy").
- `nearby`: true when the user says "near", "around" or "area" without a distance, so the search
  also covers the towns around the place.
- `ad_type`: `sell` to buy, `rent` to rent long-term. The default is `sell`.
- `housing_types`: the default is apartment and house. Set it when the user asks for something
  else, for example land or commercial property.
- `min_price` and `max_price`: for a rental, these are monthly rents. Set `currency` when the user
  gives a price in a currency other than euros.
- `min_bedrooms`, `min_rooms`, `min_surface_m2`, `max_surface_m2`: use them for numbers the user
  gave.
- `sort`: `relevance` unless the user asks for the cheapest (`price_asc`), the most expensive
  (`price_desc`) or the newest (`newest`) listings.
- `page`: ask for the next page only when the user wants more results and `has_more` is true.

Use `keywords` for facts that the listing text states, such as "renovated" or "near the metro".
Do not put the place or the price in `keywords`.

Use `visual_features` for anything the user wants to see in the home or its photos: a garden, a
pool, a sea view, exposed wooden beams, patterned cement tile floors, the style of the kitchen. An
image model compares them with the photos of each listing, so they find homes whose text does not
mention them. Put the most important one first. Do not repeat a visual feature in `keywords`.

## 2. Handle a status that is not `ok`

When `status` is not `ok`, no search ran. Read `message` and act on it.

- `location_ambiguous`: show the names in `location_candidates` and ask the user which one they
  mean. Do not choose for the user. Search again with the name the user chooses.
- `location_outside_coverage`: tell the user that One Place has no listings there, and name the
  countries in `covered_countries`. Do not invent listings.
- `location_not_found`: ask the user for a town, a district or a region.

When `status` is `ok` but `listings` is empty, tell the user that nothing matches. Suggest one or
two criteria to relax, for example a higher price or a larger area.

## 3. Show the best matches as cards

Choose the listings that answer the user best. Call `show_listings` with their ids (1 to 12 ids).
When the search had `visual_features`, pass the same `visual_features`, so each card shows the
photo that best matches the first one.

Under the cards, write a short summary: how many listings matched (use `total_count` when it is
not null), the price range, and what stands out. Do not repeat every card.

When you used `visual_features`, read `visual_features_applied`. When it is `false`, photo
matching did not run: say that the listings match the other criteria only.

## 4. Answer follow-up questions with `get_listing`

When the user asks about one listing, call `get_listing` with its id. Answer only from the
result. A fact that is absent is unknown, not false: say "the listing does not say". `location`
is approximate when `is_exact` is false. Give the listing's one-place.com `url` in the answer.

## Rules

- Prices are the asking prices that the listings state. They are not valuations. Do not say that
  a price is fair or a good deal.
- Do not give financial, mortgage, tax or legal advice.
- One Place cannot contact sellers, book visits or make offers. Give the listing's one-place.com
  link, where the user sees all the photos and contacts the seller.
- One Place does not list holiday or short-term rentals. Say so, and offer a long-term rental
  search instead.
