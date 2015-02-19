We have a mixin to handle media queries. It accepts values from a map, or one-off values that can be keyed straight in as an argument.

We should write media queries mobile-first (ie: min-width queries, that are called smallest to largest). Optionally, media queries can fallback for browsers that don't support them. In this case, the media query block will be removed and the styles will be set on the page. If multiple media queries are set this way, the css cascade will sort out which one takes precedence.

## Using the map

The map is called `$breakpoints`. It can be found in `sass/config/settings.scss`.

We have opted for a simple, declarative approach. Choose a memorable, device-agnostic name for your query. 

Multiple values can be added to a single query, as can media types and whether or not it should be used in the fallback for non-media query browsers.

### Some simple query examples

#### SASS

```
$breakpoints:(
    small:(
        min-width: 400px,
        media: screen,
        nomq: true
    ),
    medium:(
        min-width: 700px,
        max-width: 1000px
    )
);

p{
 // small
 @include breakpoint(small){
   color: red;  
 }
 @include breakpoint(medium){
   color: blue;  
 }
}
```

#### Rendered CSS

```
/* Small */
@media screen and(min-width: 400px){
  p{
    color: red
  }
}
@media (min-width: 700px) and(max-width: 1000px){
  p{
    color: blue;
  }
}

```

### Combining queries

You can combine media queries together using `AND` or `OR` keywords

```
p{
  @include breakpoint(small AND medium){
    color: red;
  }
}

@media screen and(min-width: 400px) and(min-width: 700px) and(max-width: 1000px){...}
```