# IPTV internet speed and data calculator

A one-page calculator: the steady internet speed a home needs for IPTV, and the data it uses an hour and a month.

Try it: https://screenmbps.github.io/iptv-speed-calculator/

## What it does

You choose:

- screens playing at the same time (1 to 5)
- how many of them show 4K
- hours of TV a day

It gives the steady speed to look for, the data used an hour, and the data used over a 30-day month.

## The rules

- An HD stream counts as about 10 Mbps, a 4K stream as about 25 Mbps.
- The speed is what every screen uses at once, never below 25 Mbps for an HD home or 50 Mbps for a home with 4K, rounded up to the next 5 Mbps.
- 1 Mbps for an hour is 0.45 GB (3,600 seconds, 8 bits a byte, 1,000 MB a GB).

These are planning figures, not measurements.

## Use it

It is a single `index.html` with no build step and no dependencies. Open the file, or copy the `speedFor` function into your own page.

## Who made it

We run [iptvplan.ca](https://iptvplan.ca), an IPTV subscription service in Canada. The same calculator is on our site.

## Licence

MIT. See `LICENSE`.
