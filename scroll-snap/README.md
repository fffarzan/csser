- https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Scroll_snap

controls the panning and scrolling behavior by defining snap positions. Content can be snapped into position as the user scrolls overflowing content within a scroll container, providing paging and scroll positioning.

This module includes the scroll container scroll-padding properties to adjust the optimal viewing region of paging during scroll-into-view operations. It also includes scroll-margin and scroll-alignment, set on the scroll container's children, to adjust the children's visual area when that child is scrolled into view, as well as a property to force scrolling to stop on individual children.

- https://developer.mozilla.org/en-US/docs/Glossary/Scroll_container

A scroll container is an element box in which content can be scrolled, whether or not scroll bars are present.

A scroll container includes a scrollport and scroll bars.

The scrollport is the visible part of a scroll container and coincides with the padding box of the scroll container.

- https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Scroll_snap/Basic_concepts

The scroll snap feature lets you define the snap positions where a scroll container's scrollport may end or "snap to" after a scrolling operation has completed.

define scroll snapping:

- scroll-snap-type
- scroll-snap-align
- scroll-snap-stop
- scroll-margin
- scroll-padding

Using scroll-snap-type:

The mandatory keyword tells the browser whether the content has to snap to a certain point, no matter where the scroll is. The proximity keyword means that the content may snap to the point, but does not have to.

Using mandatory can cause problems if the content is larger than you expect.

Using scroll-snap-align:

The valid values for the scroll-snap-align property include start, end, center, and none.

If scroll-snap-type is mandatory and scroll-snap-align on a child is either set to none or not set (in which case, it defaults to none), the user will be unable to scroll that element into view.

Using scroll-padding:
