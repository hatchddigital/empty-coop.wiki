Within a style declaration, properties should be ordered a by type.
This ensures consistency and easy maintinance.

## Order is:

1. Positioning
2. Box sizing / display
3. Box model
4. Colour
5. Text style
6. Misc
7. Transforms
8. Transitions / animation

## An example

    .post{

        position:relative;
        top:0;
        left:0;

        display:block;
        box-sizing:border-box;

        width:100%:
        height:auto;
        margin:auto;
        padding:20px;
        border:1px solid #ccc;
        outline:solid 3px #fff;

        background:#fff linear-gradient(top,#ccc,#fff) repeat-x top left;
        background-size:auto;
        color:#333;

        font:normal normal 1em/1.5em sans-serif;
        text-transform:capitalize;

        cursor:pointer;

        transform-origin:top left;
        transform-style:preserve-3d;
        transform:scale(1.5,1.5),rotate(45deg);

        transform:1s ease-in-out;
        animation:post 2s infinite linear;

    }
