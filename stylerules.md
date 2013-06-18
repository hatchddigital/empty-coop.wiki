# Style rules of the roost

Empty-coop doesn't force the author to adjust to a specific way of writing; it
is a starting point not a boilerplate. This said however, when using empty-coop
at Hatchd (or when building any web-based project), there are some guidelines
we must adhere to as a team, to ensure we can all pick up each other's work.

## Avoid overqualifying selectors, and using unneccesary descendence

A CSS rule should only be made as specific as it needs to be, in order to work
on the element it is targeting. For example, let's say we're targeting the *h1*
within this header element:

    <header role="banner" id="page-header">
        <hgroup>
            <h1>Title</h1>
            <h2>Subtitle</h2>
        </hgroup>
    </header>

You could target it with the following rule:

    header[role="banner"]#page-header hgroup h1{ ... }

But it would be better to write:

    #page-header h1{ ... }

The top rule has a large amount of specifity (1+100+1+1), which is unneccesary.
The user agent has to work harder to apply the rule, and the more specifity a
rule has, the harder it is to override with another rule. The rule below is just
specific enough to ensure only the *h1* within the *page header* gets styled a
certain way, rather than all *h1's* on the site.

## Order properties in a meaningful way

When adding properties to a CSS declaration, they should be put in a meaningful
order. This makes it easier for somebody new to farmiliarise themselves with
your project. At Hatchd, we group properties by type.
[See our guide here.](wiki/ordering-styles)

## Name elements based on their function, not their visual appearance

We don't work on a fixed canvas, so our rules shouldn't point to a specific
location on the design, nor should they be named by their appearence.
Some examples:

 - An orange button reserved for the main call to action on a page should
 *not* be called: **btn-orange**; it should be called something
 like: **btn-maincta.**
 - The side column of a blog page should *not* be called:
 **page-sidebar**; it should be called something like: **page-complimentry.**

## When creating a modular component, it should be styled element-agnostic

Self-contained modules can be used in many different situations,
and so should be as flexible as possible; tying styles to elements is not as
flexible as tying them to unique class names.
Let's take a simple blog post as an example:

    <article class="post">
        <h1>Post title</h1>
        <figure>
            <img src="featured-image" />
        </figure>
        <p>Post content</p>
    </article>

    .post{
        ...
        h1{
            ...
        }
        figure{
            ...
        }
        img{
            ...
        }
    }

The problem with this is, if a different element is used, or a h2 swapped out
for an h1, then the styles will no longer work.

### A better way to style:

    <article class="post">
        <h1 class="post-title">Post title</h1>
        <figure class="post-featuredimg">
            ...
        </figure>
        <p>Post content</p>
    </article>

    .post{
        ...
    }
        .post-title{
            ...
        }
        .post-featuredimg{
            ...
        }

In this example, applicable child elements have been given their own classes,
all prefixed with the component's class name. This ensures easy readibility of
the styles, and means that the child element styles don't need to be nested
within the parent, which would overqualify them.

## When using Javascript libraries, don't use their classes as style hooks

If using one of the *hatchling* Javascript modules, or something similar,
don't use a class specific to that module for styling, in case the classes that
module use change. Instead, create your own classes, relevent to the
site you're building.
