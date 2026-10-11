The Globe

The home page has an interactive dotted globe, drawn on a plain <canvas> with no libraries. The code is in js/globe.js.

What it does
Draggable, with gentle inertia, and a slow spin when idle
Two markers: Brazil and San Antonio, TX
Hover or tap a marker to see its label
"Fly to" buttons rotate the globe to a place
An arc connects the two places
Colors follow the current theme and accent
How it works
Land data: a list of latitude/longitude points sampled from Natural Earth 110m land data (public domain) and embedded in the script, so there are no network requests.
Projection: each point is rotated and projected onto a circle (orthographic projection). Points on the far side are hidden.
Arc: the line between the places follows the shortest path across the sphere.
Performance: drawing pauses when the globe is off-screen.
Accessibility

With reduced motion on, the globe doesn't spin on its own. It stays draggable and the buttons still work.

Changing the places

Edit the PLACES list near the top of globe.js with a name, latitude and longitude.