# Definition

CSS styles are either global in scope or scoped to a shadow tree. Selectors and their associated style definitions don't bleed between scopes.

Each custom element has its own shadow tree, which contains all the components that make up the custom element.

Sometimes it's useful to be able to style a host from inside the shadow tree context. The CSS scoping module makes this possible.

Despite the name, the :scope pseudo-class, which represents elements that are a reference point (or scope) for selectors to match against, is defined in the Selectors module.

# Refs

- [Scoping](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Scoping)
- [scope](https://css.oddbird.net/scope/)
