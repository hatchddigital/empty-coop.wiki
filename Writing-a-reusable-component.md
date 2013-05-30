When writing a component or a layout view, media queries, browser overrides and modernizr hooks should be kept within the component so it is self-contained.

@media variables can be set within settings.less

It should always be done in the following format:

    /**
    *An example component
    *(Add what the component does here)
    *
    *
    *If the component has a singular name (like "post") subclasses should be prefixed with the whole name.
    *If it has a multi-word name, subclasses shoudl be prefixed with an abbreviation of that name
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
         */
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

