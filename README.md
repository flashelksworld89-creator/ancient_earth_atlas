# Ancient Earth Atlas

An interactive, standalone research atlas beginning at 25,599 BC. Open `index.html` directly in a modern browser; no server, API key, or build process is required.

- All thirteen age entries include modeled north and south celestial pole diagrams and nearby bright stars. Ancient Pisces and Aquarius retain their ten pada-boundary samples, equinox/solstice views, orbital diagrams, insolation graphs, and global glacial context.
- The succeeding ages show beginning, midpoint, and end pole diagrams and their seasonal cross; recent Pisces also includes a 2026 sample. All now include climate profiles; detailed orbital timelines remain to be developed.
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

Runtime checks cover all 54 age epochs, both hemispheres, angular-distance preservation and the J2000 north pole. The astronomical charts remain intact; climate profiles are now expanded below.

## Climate history data

The climate section is available for **all 13 age entries**, with independent chronology, six geographic summaries per age, and 32 dated transitions. The age and full-calendar graphs share the astronomical sample selector. The age definitions are a calendar framework, not proposed causal climate boundaries.

### Numerical series

All ancient dates are in calendar years before 1950 (BP). The selected age-year values are linearly interpolated within the respective archived time series, not measured in the exact historical year. Displayed values are rounded; no extrapolation is allowed beyond the source data. The recent Pisces age extends to 2439 AD, but no historical measurements are invented for future epochs.

- **Global mean temperature anomaly:** Osman et al. (2021), [Globally resolved surface temperatures since the Last Glacial Maximum](https://doi.org/10.1038/s41586-021-03984-4), 200-year LGMR data with 5th–95th percentile range. The earliest calendar dates precede LGMR coverage, so the graph separately shows Snyder (2016), [Evolution of global temperature over the past two million years](https://doi.org/10.1038/nature19798), a coarse 1,000-year proxy estimate. These different estimates are not spliced into one continuous reconstruction. Both, and the AR6 four-dataset instrumental compilation (1850–2020), are obtained from Kaufman & McKay (2022), [Past and future warming – direct comparison on multi-century timescales](https://doi.org/10.5194/cp-18-911-2022), repository [TemperatureData.xlsx](https://github.com/nickmckay/past-and-future-warming-comparison-figure/blob/main/data/TemperatureData.xlsx), Fig 1 data. All use the authors' adjustments to the 1850–1900 baseline. The [WMO State of the Global Climate 2025](https://wmo.int/sites/default/files/2026-03/State%20of%20the%20Climate%202025_1%20pager_final.pdf) adds a separate 2025 annual estimate, +1.43 ± 0.13°C, not connected by extrapolation.
- **Global sea level:** Lambeck et al. (2014), [Sea level and global ice volumes from the Last Glacial Maximum to the Holocene](https://doi.org/10.1073/pnas.1411762111). We use the rounded 1,000-year tabulation in the open [tabs R package, lambeck dataset](https://github.com/cran/tabs/blob/master/data/lambeck.rda), referenced to modern sea level in that dataset. The curve is an approximate ice-volume-equivalent sea level; it is not a local coastline/shoreline reconstruction and it cannot resolve abrupt centennial meltwater pulses. The tabulation provides no uncertainty column, so its values should not be interpreted at metre-scale precision. The separate [IPCC AR6 WGI Summary for Policymakers](https://www.ipcc.ch/report/ar6/wg1/chapter/summary-for-policymakers/) reports observed 1901–2018 global mean rise of 0.20 m (0.15–0.25 m); it is not appended to the prehistoric curve because its time and reference differ.
- **Atmospheric CO₂:** Bereiter et al. (2015), [Antarctic ice-core composite, NOAA/NCEI study 17975](https://www.ncei.noaa.gov/access/paleo-search/study/17975), [raw data](https://www.ncei.noaa.gov/pub/data/paleo/icecore/antarctica/antarctica2015co2composite.txt), 680 rows covering approximately 27.7 ka BP–2001 AD (including a bracketing older observation). Modern direct measurement uses Lan, X., Tans, P. and Thoning, K.W., [NOAA Global Monitoring Laboratory global annual mean CO₂](https://gml.noaa.gov/ccgg/trends/global.html), [annual data](https://gml.noaa.gov/webdata/ccgg/trends/co2/co2_annmean_gl.txt), 1979–2025, file dated 16 December 2026. Historic and modern sources are shown separately in the graph; 2025 is the latest complete year provided. Values are rounded to ppm. Ice-core sampling and dating uncertainty limit sub-century interpretation.

### Regional chronology

Regional cards are short, age-wide summaries from paleoclimate research; geographic and seasonal responses vary and events do not always begin at the date of an age boundary. Main references:

- Clark et al. (2009), [The Last Glacial Maximum](https://pubs.usgs.gov/publication/70036965): global ice-sheet extents, 26.5–19/20 ka BP.
- Lambeck et al. (2014), linked above: glacial low sea level, deglaciation and Meltwater Pulse 1A.
- [Ice core evidence for the last deglaciation, Climate of the Past](https://doi.org/10.5194/cp-14-1405-2018): Heinrich Stadial 1, Bølling–Allerød and Younger Dryas chronology.
- deMenocal et al. (2000), [African Humid Period](https://doi.org/10.1016/S0277-3791(99)00081-5); Shanahan et al. (2015), [time-transgressive termination](https://www.nature.com/articles/ngeo2329).
- Wang et al. (2001), [Hulu Cave late-Pleistocene monsoon record](https://pubmed.ncbi.nlm.nih.gov/11743199/); [East Asian summer monsoon transition](https://doi.org/10.1016/j.gloplacha.2025.105010).
- [Global Synthesis of Regional Holocene Hydroclimate Variability](https://doi.org/10.1029/2022PA004597): regional Northern/Southern Hemisphere monsoon differences.
- [Southernmost Patagonia glacial cycle review](https://www.sciencedirect.com/science/article/pii/S0277379124004736); Muir et al. (2023), [Patagonian and New Zealand Antarctic Cold Reversal comparisons](https://doi.org/10.1016/j.quascirev.2023.108035); [Peruvian Andes proglacial lake records](https://www.sciencedirect.com/science/article/pii/S0277379113000991); Kanner et al. (2013), [South American monsoon variability](https://doi.org/10.1016/j.quascirev.2013.05.008).
- Jakobsson et al. (2017), [Bering land bridge flooding](https://cp.copernicus.org/articles/13/991/2017/); Ullman et al. (2016), [final Laurentide retreat](https://pubs.usgs.gov/publication/70179581).
- [8.2 ka event, NOAA paleoclimatology](https://www.ncei.noaa.gov/sites/default/files/2021-11/4%20Post-Glacial%20Cooling%208%2C200%20Years%20Ago%20-%20Final-OCT%202021.pdf); Parker & Harrison (2022), [global speleothems](https://www.nature.com/articles/s41598-022-14684-y).
- McKay et al. (2024), [4.2 ka event is not remarkable in context of Holocene variability](https://doi.org/10.1038/s41467-024-50886-w): regional effects, no coherent worldwide collapse.
- [IPCC AR6 WGI, Chapter 2](https://www.ipcc.ch/report/ar6/wg1/chapter/chapter-2/): Holocene temperature ranges and regional variability; [Chapter 9](https://www.ipcc.ch/report/ar6/wg1/chapter/chapter-9/): oceans, cryosphere and sea level; PAGES 2k Consortium (2013), [continental-scale Common Era temperature variability](https://www.nature.com/articles/ngeo1797); [Late Antique volcanic cooling and debate about duration](https://www.nature.com/articles/ngeo2652), [response](https://www.nature.com/articles/ngeo2926).

Validation: all 54 astronomical selections and both chart scopes tested with a simulated DOM and canvas; 13 profiles and 78 region entries verified; historical future dates show no data. Numerical interpolation tests for each ancient sample and finite drawing coordinates pass.
