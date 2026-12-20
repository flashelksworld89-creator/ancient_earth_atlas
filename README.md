# Ancient Earth Atlas

An interactive, standalone research atlas beginning at 25,599 BC. Open `index.html` directly in a modern browser; no server, API key, or build process is required.

- All thirteen age entries include modeled north and south celestial pole diagrams and nearby bright stars. Ancient Pisces and Aquarius retain their ten pada-boundary samples, equinox/solstice views, orbital diagrams, insolation graphs, and global glacial context.
- The succeeding ages show beginning, midpoint, and end pole diagrams and their seasonal cross; recent Pisces also includes a 2026 sample. Their detailed climate profiles and orbital timelines are not yet authored.
- Planetary alignment research, experimental planetary longitude tables, research export, and the methodology section are intentionally absent from the interface.

## Interpretation and provenance

Age dates are approximate mean equinox boundaries in the equal 30° Lahiri sidereal framework, not IAU constellation ages. Celestial-pole directions use Vondrák, Capitaine & Wallace (2011), Appendix A.2 / Table 2, including the published corrections. The north pole vector is evaluated in mean J2000 coordinates and the south pole is its antipode. Bright-star candidates are chosen by minimum angular distance among Yale Bright Star Catalog entries with V magnitude ≤5.5 (2,887 entries); approximate stellar proper motion is propagated linearly, with radial-motion correction where catalog parallax and radial velocity are supplied. Over 25,000 years these are model estimates, particularly for high-proper-motion stars. Constellations are modern IAU sky regions determined using the Roman 1987 boundaries, with approximate J2000-to-1875 precession. The plotted guide segments are customary constellation patterns from d3-celestial, with matched bright-star endpoints propagated where possible; unmatched guide vertices remain at J2000. Apparent magnitudes are catalog values, not reconstructed ancient brightness. The charts distinguish the nearest bright catalog star from the actual geometric pole, which need not coincide with any star. Precession is not a geographic pole shift. No astrological causal claim about ice ages is made.

References (kept here rather than on the website):
- Vondrák et al., [New precession expressions, valid for long time intervals](https://doi.org/10.1051/0004-6361/201117274).
- [Yale Bright Star Catalog V/50](https://vizier.cds.unistra.fr/viz-bin/VizieR?-source=V/50); [JSON catalog mirror](https://github.com/brettonw/YaleBrightStarCatalog).
- Roman (1987), [Identification of a constellation from a position](https://doi.org/10.1086/132034); [Astropy constellation boundary data](https://github.com/astropy/astropy/tree/main/astropy/coordinates/data).
- [d3-celestial constellation line data](https://github.com/ofrohn/d3-celestial).
- [Swiss Ephemeris](https://www.astro.com/swisseph/) for the original Lahiri age boundaries.
- Berger & Loutre (1991), [NOAA orbital and insolation dataset](https://www.ncei.noaa.gov/access/paleo-search/study/5776).
- Clark et al. (2009), [Last Glacial Maximum](https://pubs.usgs.gov/publication/70036965).
- [NASA: Milankovitch orbital cycles](https://science.nasa.gov/science-research/earth-science/climate-science/milankovitch-orbital-cycles-and-their-role-in-earths-climate/).

Validation: 2000 AD model nearest bright north pole star = Polaris, ~0.74° away. The 2026 sample = Polaris, ~0.62° away. The website's JavaScript was tested across all age and pole selections with simulated DOM and canvas interfaces. A browser-rendered visual QA pass is still needed.

## Celestial motion visual update

The north-pole cycle overview uses a J2000 ecliptic-pole-centered projection and shows the complete calendar path (slightly more than a single cycle). The selected age is highlighted. The two detailed age maps instead use a fixed 15° azimuthal equidistant frame centered at the age's middle sample: the reference star field and constellation guide geometry stay fixed while the selected pole moves along its modeled chronological trajectory. The gold star marker is transformed from the epoch-specific catalog result into the same fixed frame; the star background is illustrative at the middle epoch, not a simulation of every individual star's motion. The Earth diagram is a schematic; numerical tilt is shown only where established orbital data exist. The track calculation uses the Vondrák et al. coefficients as documented in the [ERFA long-term equator pole reference](https://github.com/liberfa/erfa/blob/master/src/ltpequ.c); chart label locations approximate the modern constellation figures.

Runtime checks cover all 54 age epochs, both hemispheres, angular-distance preservation and the J2000 north pole. The detailed data and existing climate sections remain unchanged.
