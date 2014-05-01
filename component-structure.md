Best practice to structure all components and static page elements

## SASS

    /**
    * An example component
    * What the component is for
    */

    .post{
        // Base styles
    	&-heading{
    	}
    	&-meta{
    	}
    	&-img{
    	}
        // Modernizr hooks for base styles
        .no-cssgradients &{}
        // Media queries
        // (Include modernizr hooks here, per query)
        @include breakpoint(mobile){}
        @include breakpoint(tablet){}
        @include breakpoint(desktop){}
        // IE overrides
        .lt-ie9{}
        .lt-ie8{}
    }

## Rendered output

    /**
    * An example component
    * What the component is for
    */
   
    .post{

    }
        .post-heading{

        }
        .post-meta{

        }
        .post-img{

        }
    .no-cssgradients .post{

    }
    @media screen and (max-width:400px){

    }
    @media screen and (max-width:800px){
        
    }
    @media screen and (max-width:1200px){
        
    }
    .lt-ie9 .post{

    }
    .lt-ie8 .post{

    }






