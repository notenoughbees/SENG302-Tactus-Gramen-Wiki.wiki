## Should we use a CSS framework to simplify, streamline, and improve both the implementation of styling and visual quality of our application? (3 hours)

### Proposed third party library/package: **[Bootstrap](https://getbootstrap.com/)**

Over 2 hours and 45 minutes, I added the CSS library Bootstrap into the project on a separate branch off of the dev branch. Including the functionality of Bootstrap was quite easy as it only required a CDN link to the CSS file to be put into our header fragment and another JavaScript CDN link added at the top of every body tag in our program (this can be changed in the future to only be injected once). After the CDN links are added, to include the styling in our web pages, Bootstrap defined class names are added to any elements we want to style.

#### Pros
- Enables consistent styling throughout the whole application as each component is limited to the styling which bootstrap provides
- Bootstrap provides a multitude of detailed and easy to read [guides](https://getbootstrap.com/docs/5.3/getting-started/introduction/) on how to style components which makes it very easy to pick up and use
- Styling new components is much faster as we don't have to write any new CSS
- Bootstrap natively changes the size and layout of content based on the size of the screen so our application seamlessly transitions between mobile and desktop browsers
- The styling which Bootstrap provides looks much better than the styling which we can produce on our own

#### Cons
- All currently styled content needs to have class names added/modified to fit Bootstrap's notation and class names
- Some layouts of nested elements need to be refactored
