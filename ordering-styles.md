Within a style declaration, properties should be ordered a by type.
This ensures consistency and easy maintinance.

## Order is:

1. SASS mixins / placeholder selectors
2. Positioning
3. Box sizing / display
4. Box model
5. Colour
6. Text style
7. Misc
8. Transforms
9. Transitions / animation

## An example

    .post{
        /* Mixins / placeholder selectors */
        @include setsize(400px);
        @extend %clearfix;

        /* Positioning */
        position:relative;
        top:0;
        left:0;

        /* Box sizing / display */
        display:block;
        box-sizing:border-box;
        overflow:visible;

        /* Box model */
        width:100%:
        height:auto;
        margin:auto;
        padding:20px;
        border:1px solid #ccc;
        outline:solid 3px #fff;

        /* Colour */
        background:#fff linear-gradient(top,#ccc,#fff) repeat-x top left;
        background-size:auto;
        color:#333;

        /* Text style */
        font:normal normal 1em/1.5em sans-serif;
        text-transform:capitalize;

        /* Misc. */
        cursor:pointer;

        /* Transforms */
        transform-origin:top left;
        transform-style:preserve-3d;
        transform:scale(1.5,1.5),rotate(45deg);

        /* Transitions / animation */
        transition:1s ease-in-out;
        animation:post 2s infinite linear;

    }
