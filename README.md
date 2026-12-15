# Daily Astronomy

A daily astronomy puzzle game, played in the browser.

**Play it at https://zachatalay89.github.io/daily-astronomy/**

## How to play

- **Guess the object.** Name today's solar system object in six guesses. There are 73 possible answers, from planets and moons to asteroids, Kuiper belt worlds and comets. Each guess shows colored tiles comparing it with the answer: type, what it orbits, size, distance from the Sun, discovery year and traits. Clues unlock after your second and fourth wrong guesses.
- **Year of discovery.** Type the year of five astronomy milestones. Points depend on how close you get, and the window for "close" is wider for older events.

Everyone gets the same puzzles on the same day. Your progress is saved in your own browser only.

## How it's built

One static `index.html` with no build step and no dependencies apart from the Inter font from Google Fonts. Open it from any static web server to run it locally:

```bash
python3 -m http.server 8000
```

## Image credits

Header: [Abell 3128, Nancy Grace Roman Space Telescope](https://science.nasa.gov/missions/roman-space-telescope/nasas-roman-reveals-cosmic-confetti-sprinkled-in-distant-galaxy-cluster/). NASA, Caltech/IPAC, STScI.

Crab Nebula (Exact year animation): [Webb NIRCam and MIRI image](https://science.nasa.gov/missions/webb/). NASA, ESA, CSA, STScI, T. Temim (Princeton University).

Object photos come from Wikimedia Commons, resized for the web. Each one is credited in the game; follow the links below for the full source and license.

| Object | Credit | License |
|---|---|---|
| Mercury | [NASA/JHUAPL/Carnegie Institution of Washington](https://commons.wikimedia.org/wiki/File:Mercury_in_true_color.jpg) | Public domain |
| Venus | [NASA/JPL-Caltech](https://commons.wikimedia.org/wiki/File:Venus_from_Mariner_10.jpg) | Public domain |
| Earth | [EUMETSAT](https://commons.wikimedia.org/wiki/File:Meteosat-12-fci-march-equinox-2025-noon.jpg) | Credit required |
| Mars | [CU/LASP EMM/EXI; processed by Kevin M. Gill](https://commons.wikimedia.org/wiki/File:Mars_-_August_30_2021_-_Flickr_-_Kevin_M._Gill.png) | CC BY 2.0 |
| Jupiter | [NASA/STSCI (S.T.A.R.S)](https://commons.wikimedia.org/wiki/File:Jupiter_OPAL_2024.png) | Public domain |
| Saturn | [NASA / JPL-Caltech / SSI / color composite by Gordan Ugarkovic](https://commons.wikimedia.org/wiki/File:Saturn_global_view_from_Cassini%2C_rings_open_Better_Colour.png) | Public domain |
| Uranus | [NASA/Voyager 2; processed by Ardenau4](https://commons.wikimedia.org/wiki/File:Uranus_Voyager2_color_calibrated.png) | CC0 |
| Neptune | [NASA / Voyager 2 / PDS / OPUS / Ardenau4](https://commons.wikimedia.org/wiki/File:Neptune_Voyager2_color_calibrated.png) | CC0 |
| The Moon | [Gregory H. Revera](https://commons.wikimedia.org/wiki/File:FullMoon2010.jpg) | CC BY-SA 3.0 |
| Phobos | [NASA / JPL-Caltech / University of Arizona](https://commons.wikimedia.org/wiki/File:Phobos_colour_2008.jpg) | Public domain |
| Deimos | [NASA/JPL/University of Arizona](https://commons.wikimedia.org/wiki/File:NASA-Deimos-MarsMoon-20090221.jpg) | Public domain |
| Metis | [NASA/JPL](https://commons.wikimedia.org/wiki/File:Metis.jpg) | Public domain |
| Amalthea | [NASA / JPL](https://commons.wikimedia.org/wiki/File:Amalthea_PIA02532.png) | Public domain |
| Thebe | [NASA/JPL](https://commons.wikimedia.org/wiki/File:Thebe.jpg) | Public domain |
| Io | [NASA/JPL/Galileo](https://commons.wikimedia.org/wiki/File:Io_highest_resolution_natural_color.png) | Public domain |
| Europa | [NASA/JPL-Caltech/SwRI/MSSS/Kevin M. Gill](https://commons.wikimedia.org/wiki/File:Europa_-_Perijove_45_%28cropped%29.png) | CC BY 2.0 |
| Ganymede | [NASA/JPL-Caltech/SwRI/MSSS/Kevin M. Gill](https://commons.wikimedia.org/wiki/File:Ganymede_-_Perijove_34_Composite.png) | CC BY 2.0 |
| Callisto | [NASA/Voyager 2; processed by zelario12](https://commons.wikimedia.org/wiki/File:Callisto_VGR2_C2060635_OGB.png) | CC BY-SA 2.0 |
| Himalia | [NASA/JPL/University of Arizona](https://commons.wikimedia.org/wiki/File:Himalia.png) | Public domain |
| Mimas | [NASA / JPL / Space Science Institute](https://commons.wikimedia.org/wiki/File:Mimas_Masked.jpg) | Public domain |
| Pan | [NASA/JPL-Caltech/Space Science Institute](https://commons.wikimedia.org/wiki/File:Pan_color_PIA21449.png) | Public domain |
| Prometheus | [NASA / JPL / Space Science Institute](https://commons.wikimedia.org/wiki/File:Prometheus_12-26-09b.jpg) | Public domain |
| Pandora | [NASA/JPL-Caltech/Space Science Institute](https://commons.wikimedia.org/wiki/File:PIA21055_-_Pandora_Up_Close.jpg) | Public domain |
| Epimetheus | [NASA/JPL/Space Science Institute](https://commons.wikimedia.org/wiki/File:PIA09813_Epimetheus_S._polar_region.jpg) | Public domain |
| Janus | [NASA / Jet Propulsion Laboratory / Space Science Institute](https://commons.wikimedia.org/wiki/File:PIA12714_Janus_crop.jpg) | Public domain |
| Enceladus | [NASA/JPL](https://commons.wikimedia.org/wiki/File:PIA17202_-_Approaching_Enceladus.jpg) | Public domain |
| Tethys | [NASA / JPL-Caltech / SSI / Gordan Ugarkovic](https://commons.wikimedia.org/wiki/File:Global_view_of_Tethys_from_Cassini.jpg) | Public domain |
| Dione | [NASA/JPL/Cassini](https://commons.wikimedia.org/wiki/File:Dione_in_natural_light.jpg) | Public domain |
| Rhea | [NASA/JPL/Space Science Institute](https://commons.wikimedia.org/wiki/File:PIA07763_Rhea_full_globe5.jpg) | Public domain |
| Titan | [NASA/JPL-Caltech/SSI/Kevin M. Gill](https://commons.wikimedia.org/wiki/File:Titan_in_true_color_by_Kevin_M._Gill.jpg) | CC BY 2.0 |
| Hyperion | [NASA / JPL / SSI / Gordan Ugarkovic](https://commons.wikimedia.org/wiki/File:Hyperion_true.jpg) | Public domain |
| Iapetus | [NASA/JPL/SSI; processed by Anonymsiy](https://commons.wikimedia.org/wiki/File:Iapetus_as_seen_by_Cassini_True_Color.png) | Public domain |
| Phoebe | [NASA/JPL/Space Science Institute](https://commons.wikimedia.org/wiki/File:Phoebe_cassini_full.jpg) | Public domain |
| Miranda | [NASA/Voyager 2; processed by zelario12](https://commons.wikimedia.org/wiki/File:Miranda_mosaic_in_color_-_Voyager_2.png) | CC BY-SA 2.0 |
| Ariel | [NASA/JPL-Caltech; processed by Kevin M. Gill](https://commons.wikimedia.org/wiki/File:Ariel_in_monochrome.jpg) | CC BY 2.0 |
| Umbriel | [NASA / Jet Propulsion Lab](https://commons.wikimedia.org/wiki/File:PIA00040_Umbrielx2.47.jpg) | Public domain |
| Titania | [NASA/Voyager 2; processed by zelario12](https://commons.wikimedia.org/wiki/File:Titania_VGR2_C2684315.png) | CC BY-SA 2.0 |
| Oberon | [NASA/JPL-Caltech; processed by Kevin M. Gill](https://commons.wikimedia.org/wiki/File:Oberon_in_true_color_by_Kevin_M._Gill.jpg) | CC BY 2.0 |
| Puck | [NASA/Voyager 2](https://commons.wikimedia.org/wiki/File:Puck%2C_moon_of_Uranus_%281986%29.png) | Public domain |
| Sycorax | [JJ Kavelaars (CFHT/CADC); processed by Nrco0e](https://commons.wikimedia.org/wiki/File:Sycorax_CFHT_2001-08-24_crop.gif) | CC BY 4.0 |
| Despina | [NASA/Voyager 2; Calvin J. Hamilton](https://commons.wikimedia.org/wiki/File:Despina.jpg) | Public domain |
| Galatea | [NASA/Voyager 2](https://commons.wikimedia.org/wiki/File:Galatea_moon.jpg) | Public domain |
| Proteus | [NASA/Voyager 2](https://commons.wikimedia.org/wiki/File:Proteus_%28Voyager_2%29.jpg) | Public domain |
| Triton | [Michael T. Bland, U.S. Geological Survey (USGS)](https://commons.wikimedia.org/wiki/File:Triton-usgs23-with-frame.jpg) | CC BY 4.0 |
| Nereid | [NASA/JPL](https://commons.wikimedia.org/wiki/File:Nereid-Voyager2.jpg) | Public domain |
| Charon | [NASA/JHUAPL/SwRI/Alex Parker](https://commons.wikimedia.org/wiki/File:Charon_in_True_Color_-_High-Res.png) | Public domain |
| Styx | [NASA/JHUAPL/SwRI](https://commons.wikimedia.org/wiki/File:Styx_%28moon%29.jpg) | Public domain |
| Nix | [NASA/JHU-APL/SwRI/Roman Tkachenko](https://commons.wikimedia.org/wiki/File:Nix_best_view.jpg) | Public domain |
| Kerberos | [NASA/JHUAPL/SwRI](https://commons.wikimedia.org/wiki/File:Kerberos_%28moon%29.jpg) | Public domain |
| Hydra | [NASA/JHU-APL/SwRI/Roman Tkachenko](https://commons.wikimedia.org/wiki/File:Hydra_reprocessed.png) | Public domain |
| Ceres | [NASA/JPL/Dawn; processed by Justin Cowart](https://commons.wikimedia.org/wiki/File:Ceres_-_RC3_-_Haulani_Crater_%2822381131691%29_%28cropped%29.jpg) | Public domain |
| Pallas | [ESO/Vernazza et al.](https://commons.wikimedia.org/wiki/File:Potw1749a_Pallas_crop.png) | CC BY 4.0 |
| Vesta | [NASA / JPL / MPS / DLR / IDA / Björn Jónsson](https://commons.wikimedia.org/wiki/File:Vesta_in_natural_color.jpg) | Public domain |
| Psyche | [ESO/Vernazza et al./MISTRAL algorithm (ONERA/CNRS)](https://commons.wikimedia.org/wiki/File:Psyche_VLT.png) | CC BY 4.0 |
| Bennu | [NASA/Goddard/University of Arizona](https://commons.wikimedia.org/wiki/File:Bennu_mosaic_OSIRIS-REx_%28square%29.png) | Public domain |
| Ryugu | [JAXA/ISAS; processed by Anonymsiy and Nrco0e](https://commons.wikimedia.org/wiki/File:162173_Ryugu_brightened.png) | CC BY 4.0 |
| Apophis | [NASA/JPL-Caltech and NSF/AUI/GBO](https://commons.wikimedia.org/wiki/File:PIA24168-Asteroid-99942Apophis-RadarImages-20210326.jpg) | Public domain |
| Didymos | [ESA/Hera](https://commons.wikimedia.org/wiki/File:Didymos_Hera_1.png) | CC BY 4.0 |
| Dimorphos | [NASA/Johns Hopkins APL](https://commons.wikimedia.org/wiki/File:Dimorphos_high_res_image.jpg) | Public domain |
| Chariklo | [Hubble/Bruno Sicardy](https://commons.wikimedia.org/wiki/File:10199_Chariklo_Hubble.jpg) | Public domain |
| Pluto | [NASA/JHUAPL/SwRI/Alex Parker](https://commons.wikimedia.org/wiki/File:Pluto_in_True_Color_-_High-Res.png) | Public domain |
| Orcus | [Hubble/Michael E. Brown; processed by Nrco0e](https://commons.wikimedia.org/wiki/File:Orcus-Vanth_discovery_brightened.png) | Public domain |
| Haumea | [Hubble Space Telescope; processed by Renerpho](https://commons.wikimedia.org/wiki/File:Haumea_Hubble.png) | Public domain |
| Quaoar | [NASA/ESA/CSA JWST; processed by JosephTheDalmatian](https://commons.wikimedia.org/wiki/File:Quaoar_as_taken_by_NIRCam.png) | CC0 |
| Arrokoth | [NASA/JHUAPL/SwRI/Roman Tkachenko](https://commons.wikimedia.org/wiki/File:Reworked_composite_image_of_Arrokoth.png) | Public domain |
| Makemake | [NASA, ESA, and A. Parker and M. Buie (Southwest Research Institute)](https://commons.wikimedia.org/wiki/File:Makemake_and_its_moon.jpg) | CC BY 4.0 |
| Gonggong | [NASA, ESA, C. Kiss (Konkoly Observatory), and J. Stansberry (STScI)](https://commons.wikimedia.org/wiki/File:Xiangliu_orbiting_225088_Gonggong_%282010%2C_cropped%29.jpg) | Public domain |
| Eris | [NASA/ESA/CSA JWST; A. C. de Souza Feliciano et al., M. Thévenot](https://commons.wikimedia.org/wiki/File:Eris_and_moon_Dysnomia_JWST_NIRCam.jpg) | CC BY-SA 4.0 |
| Sedna | [NASA/Hubble](https://commons.wikimedia.org/wiki/File:Sedna_PRC2004-14d.jpg) | Public domain |
| Comet 67P | [ESA/Rosetta/MPS for OSIRIS Team](https://commons.wikimedia.org/wiki/File:Comet_67P_True_color.jpg) | CC BY-SA 4.0 |
| Halley’s Comet | [NASA/W. Liller](https://commons.wikimedia.org/wiki/File:Lspn_comet_halley.jpg) | Public domain |
| Hale-Bopp | [E. Kolmhofer, H. Raab; Johannes Kepler Observatory](https://commons.wikimedia.org/wiki/File:Comet_Hale-Bopp_1995O1.jpg) | CC BY-SA 3.0 |
| Comet NEOWISE | [SimgDe](https://commons.wikimedia.org/wiki/File:Comet_2020_F3_%28NEOWISE%29_on_Jul_14_2020_aligned_to_stars.jpg) | CC BY-SA 4.0 |
