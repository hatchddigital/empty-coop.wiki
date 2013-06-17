When writing a component or a layout view, media queries, browser overrides and modernizr hooks should be kept within the component so it is self-contained.

@media variables can be set within settings.less

It should always be done in the following format:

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
            @media @largescreen{
            }
            @media @standard{
            }
            @media @tablet{
            }
            @media @mobile{
            }

        /**
         * Modernizr hooks
         */
            .no-cssgradients{
            }

        /**
         * IE overrides
         */
            .lt-ie8{
            }

