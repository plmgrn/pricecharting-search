# Things to do

## Bug fixes

Identified bugs

- [ ] Fix `cheap`/`budget` and `newest`/`recent`/`latest` filters silently falling back to popularity sorting
    - Verify the supported PriceCharting sort values, align validation, and test the final search URL
- [ ] Fix hotbar search functioning 
    - [x] Fix bug with filters being used as the query (should never happen)
    - [x] Fix console aliases list with consoleuid (vita marked as G43 when it is G101 tms.)
    - [ ] Ensure this works with long term monitoring
- [ ] Logic behind regions and searches should be revised
    - [ ] Add option to disable region specifying when searching highlighted text

## Performance

These thing should improve the performance, both in terms of running and UX


### Try not to get caught by antibot cloudflare checks
- [ ] Add cooldowns and debounce between searches
- [ ] Add option to reuse existing pricecharting tab
- [ ] Recheck URL construction to not flag any URL formatting checks pricecharting-side


## Improvement

- [ ] Add a default setting for the addon popup view search button to route to pricecharting user home (or other?) with empty search input
    - This can be allowed to be changed in advanced settings, for users who want their collection to open, or some other specific page
- [ ] Add a reminder for search query syntax (e.g. how the 'keyword : query' structure works)
    - [ ] An 'i' button or equiv in the search box
    - [ ] Alternatively make default placeholder text in the box remind of the query syntax
        - [ ] Setting to disable this
- [ ] Add an optional advanced search popup view
  - This could have the user set the console from a dropdown along with region etc.


## Future Roadmap
- [ ] A search option for your own collection could be added
  - Needs definition of how the user ID is determined or do you need to input it or store it etc.
    - Intention being that even in the future no data is collected from users
