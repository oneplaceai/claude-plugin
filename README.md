# One Place

Search homes for sale and for long-term rent across Europe from a conversation with Claude.
One Place collects current listings from agencies and property portals in 31 European countries.
You can filter by place, price, bedrooms, size and property type, and you can describe what you
want to see, such as exposed beams, a sea view or a pool. One Place compares that description
with the photos of each listing.

## What the plugin contains

- **The One Place connector** at `https://api.one-place.com/mcp`. It has three read-only tools:
  `search_listings`, `get_listing` and `show_listings`. It needs no account and no sign-in.
- **The `find-homes-europe` skill.** It tells Claude when to use One Place and how: search with
  every criterion you gave, show the best matches as cards with photos, and answer follow-up
  questions about one listing.

## Install

Add One Place from the plugin directory in Claude. In Claude Code (version 2.1.275 or later), run:

```text
/plugin install one-place --marketplace oneplaceai/claude-plugin
```

## Use it

Ask for a home in your own words. For example:

- "Find a 3-bedroom house for sale near Lisbon under €500k with a garden"
- "Stone house with a pool in Croatia under €400k"
- "Apartments to rent in Valencia with a terrace"

Claude shows the listings as cards. Each card links to the listing on one-place.com, where you see
all the photos and contact the seller.

Countries: Portugal, Spain, France, Italy, Germany, Austria, Switzerland, Belgium, the Netherlands,
Luxembourg, Denmark, Sweden, Norway, Finland, Iceland, Estonia, Latvia, Lithuania, Poland,
Czechia, Slovakia, Hungary, Slovenia, Croatia, Greece, Malta, Cyprus, Monaco, Andorra, San Marino
and Vatican City.

One Place shows asking prices, not valuations. It has no holiday rentals, and it cannot contact
sellers or book visits.

## Data

The plugin sends only the search criteria that Claude passes to the tools (place, price, size,
property type, keywords and the features to look for in photos) and listing ids to
`api.one-place.com`. It sends no name, email address or account data, and the plugin itself stores
nothing. The privacy policy says what One Place keeps:
<https://one-place.com/en/privacy#ai-assistants>.

## Support

Help page: <https://one-place.com/en/claude>. Contact: <https://one-place.com/en/contact> or
support@one-place.com.
