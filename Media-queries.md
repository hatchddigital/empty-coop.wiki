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