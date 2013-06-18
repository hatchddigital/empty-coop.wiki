All LESS stylesheets within any empty-coop project should follow the same format,
as shown below.

    /**
    * An example component
    * What the component is for
    */

    /**
     * Universally applicable rules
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
     * Style changes, based on environment
     */

        /**
         * Media queries
         * Viewport size should always be in order of widest first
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

