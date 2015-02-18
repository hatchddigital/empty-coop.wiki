We have a mixin to handle media queries. It accepts values from a map, or one-off values that can be keyed straight in as an argument.

We should write media queries mobile-first (ie: min-width queries, that are called smallest to largest). Optionally, media queries can fallback for browsers that don't support them. In this case, the media query block will be removed and the styles will be set on the page. If multiple media queries are set this way, the css cascade will sort out which one takes precedence.

## Using the map

The map is called `$breakpoints`. It can be found in `sass/config/settings.scss`



```
$breakpoints:(
    enhanced:(
        min-width: 768px,
        media: handheld,
        nomq: true
    ),
    retina:(
        min-device-pixel-ratio: 2,
        media: screen
    ),
    -webkit-retina:(
        -webkit-min-device-pixel-ratio: 2,
        media: screen
    )
);

$mqsupport: true;

$retina: retina OR -webkit-retina;
p{

  @include breakpoint( $retina ){
    color: red;
  }
  @include breakpoint((max-width: 600px, min-width: 300px, nomq: true,media: print)){
    color: blue;
  }
}
```