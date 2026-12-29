# MCU map

An interactive map of 97 Marvel movies and series. Pick what you want to watch and it shows what to watch before it: **Must**, **Optional** or **Fuck no**. No spoilers.

- Drag or scroll to move, pinch or Ctrl/Cmd + scroll to zoom.
- Picking a title opens a small chart of only what matters for it. "Show on full map" shows it among everything else.
- "List order" sorts a title's watch list by release or by when the story takes place. The map itself is always in release order.
- "Mark as seen" is saved in your browser only.
- On a phone, tap or swipe up the bar at the bottom for details.
- Add `#fps` to the address to see how smoothly it runs on your device.

It is one static page. Open `index.html` or serve the folder; there is nothing to build.

## Changing the levels

Edit the `LV` table in `index.html`. One line per title: `title|musts|optionals|skips`.

## The map

Rows are in release order; sequels in one row sit side by side, left to right. `E` in `index.html` holds the story lines (`from>to`), `MAP` holds where each title sits. `MAP` comes from a script that looks for an order where lines do not cross (one does), so a new title needs a new `MAP`.

`STORY` holds the story order for the lists; a new title goes in there too.

## Credits

Posters load from Wikipedia and belong to Marvel, Disney, Sony and Fox. Files in `logos/` come from Wikimedia Commons; licences are listed under "About" on the page. Ratings: information courtesy of IMDb (https://www.imdb.com). Used with permission. This is a fan project, not connected to any of them.
