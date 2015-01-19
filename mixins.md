Empty-coop contains some basic mixins to make common style rules easier to write.

- Mixins are located in `static/stylesheets/sass/mixins/`. 
- All simple mixins are in a file called `predefined-mixins.scss`. 
- More complex mixins have their own, dedicated file, like `font.scss` for example.
- Custom mixins can be defined within `static/stylesheets/sass/mixins/custom-mixins`.

## Usage guide

### Set width/height of an element

Accepts a space-seperated list with 1-2 arguments. 
Accepts all unit types (%,px,em,rem etc...). Units can be mixed.

`@include setsize($args);`

- If 1 argument is supplied, width and height will be set to this value.
  
  `@include setsize(10px);`

- If 2 arguments are supplied, width uses the first value, and height uses the second.

  `@include setsize(100% 10em);`

### Evenly distribute items

Sets an item to be a percentage. Accepts a number from 1 upwards.

`@include dist($item-number);`

### CSS triangles

Make pure CSS triangles. Useful for tooltips etc. Designed to be used with a preudo element (eg: before/after).

`@include triangle($direction,$color[optional], $size[optional] );`

- $direction: a list of 1-2 arguments eg: top / top right
- $color: 1 argument, any format eg: color(black) / #ccc
- $size: 1 argument, any unit eg: 10px

#### Demo

```
p:after{
  @include triangle(top left,color(default),20px);
}
```

### Positioning

A basic shorthand mixin to set css positioning.

`@include pos($value,$coordinates[optional]);`

#### Arguments

##### $value 
string, containing valid css position value eg: [relative|absolute|fixed|sticky]

##### $coordinates (space-seperated list, with direction followed by unit. Percentage units must be quoted [r10px 't20%'])

#### Demo
````
// Input
p{
  @include pos(absolute,t20px,'r50%');
}
// Output
p{
  position: absolute;
  top: 20px;
  right: 50%;
}
````