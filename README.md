# vibeglobe-earth

The two images of the whole Earth that [VibeGlobe](https://github.com/SimoneRecchia/VibeGlobe) downloads by default,
served by GitHub Pages at `https://simonerecchia.github.io/vibeglobe-earth/`:

| File         | What                                                                                                   | Used by                            |
| ------------ | ------------------------------------------------------------------------------------------------------ | ---------------------------------- |
| `day.webp`   | The world by day: NASA Blue Marble with shaded relief and bathymetry, equirectangular, 4096 × 2048 px | `dayImageUrl()`, the base image    |
| `night.webp` | City lights by night: NASA Black Marble 2016 (VIIRS), Web Mercator, 2048 × 2048 px                    | `nightImageUrl()`, `nightLights()` |

An application can host its own copies and pass their folder as `earthImages`, or turn them off with
`earthImages: false`.

## Replacing an image

Keep the file name, the projection and the size ratio (`day.webp` equirectangular 2:1, `night.webp` Web Mercator 1:1),
then upload it over the old one, from GitHub's web page (Add file → Upload files) or with git:

```sh
cp ~/new/day.webp day.webp && git commit -am "New day image" && git push
```

Pages publishes it in about a minute; browsers keep the old copy for up to 10 minutes.

## Credits

Both images are NASA data, public domain:

- Imagery: NASA Blue Marble, from NASA's Global Imagery Browse Services (GIBS), part of NASA's ESDIS,
  https://www.earthdata.nasa.gov/gibs
- Night lights: NASA Black Marble, https://earthobservatory.nasa.gov/features/NightLights
