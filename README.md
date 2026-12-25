# Astroid

Astroid is a high-contrast display serif built from three pieces of mathematics:

- **Superellipse bowls.** Every round form is a Lamé curve, |x/a|^n + |y/b|^n = 1, with n = 2.3 outside and 2.13 inside.
- **Astroid brackets.** Serifs and inner corners are joined by an astroid, the curve traced by a circle of radius r/4 rolling inside a circle of radius r.
- **A 7-unit grid and 1:12 contrast.** Hairlines are one twelfth of the stem; dashes use the geometric mean of the two.

It began as a redesign of a typeface made in a second-year class at East China Normal University (ECNU), Shanghai.

![Construction poster](documentation/construction-poster.png)

## Two cuts

- **Astroid** for headlines: hairlines 6.5, contrast 1:12.
- **Astroid Text** for smaller sizes: the same skeleton and stems, hairlines 18, contrast about 1:4, slightly looser spacing.

## Status

Version 1.002. Covers the Google Fonts Latin Core character set: 319 characters, for most
languages written in the Latin alphabet across Western and Central Europe. Figures are proportional
by default; tabular figures are available through `tnum`.

## Building

Fonts are built from the UFO source with [gftools](https://github.com/googlefonts/gftools):

    pip install -r requirements.txt
    gftools builder sources/config.yaml
    gftools builder sources/config-text.yaml

## License

This Font Software is licensed under the SIL Open Font License, Version 1.1.
See [OFL.txt](OFL.txt).
