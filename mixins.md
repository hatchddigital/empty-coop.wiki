Empty-coop contains some basic mixins to make common style rules easier to write.

- Mixins are located in `static/stylesheets/sass/mixins/`. 
- All simple mixins are in a file called `predefined-mixins.scss`. 
- More complex mixins have their own, dedicated file, like `font.scss` for example.
- Custom mixins can be defined within `static/stylesheets/sass/mixins/custom-mixins`.

## Usage guide

### Set width/height of an element

`@include setsize($args);`

Accepts a space-seperated list with 1-2 arguments. 

- If 1 argument is supplied, width and height will be set to this value. 
- If 2 arguments are supplied, width uses the first value, and height uses the second.
- Accepts all unit types (%,px,em,rem etc...)

