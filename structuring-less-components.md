All LESS stylesheets within any empty-coop project should follow the same format,
as shown below.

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

    /**
     * Media queries
     */
        @media @largescreen{}
        @media @standard{}
        @media @tablet{}
        @media @mobile{}

    /**
     * Modernizr hooks
     */
        .no-cssgradients{}

    /**
     * IE overrides
     */
        .lt-ie9{}
        .lt-ie8{}

