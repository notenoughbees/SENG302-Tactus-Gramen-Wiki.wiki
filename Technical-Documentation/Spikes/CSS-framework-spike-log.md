We require a CSS framework to deliver the non-functional requirements **keeping a consistent look and feel** and assisting in making the user interface **user-friendly and fool-proof**.
The use of a CSS framework would help the team keep a consistent across the whole application and would provide a means to easily style new and old components using robust and well tested styling.

## Question I am seeking to answer with the spike: Should we use a CSS framework to simplify, streamline, and improve both the implementation of styling and visual quality of our application?
*(Spike duration 3 hours)*

### Proposed third party library/package: **[Bootstrap v5.2.3](https://getbootstrap.com/)**

Bootstrap is licenced under a MIT licence meaning that everyone is free to use and modify their software as long as their MIT licence text is included in the program. Because their files are imported using a CDN link and we are not modifying their code, the Bootstrap licence text is automatically included with their files and we do not have to specifically place the licencing within out code.

#### [Research Spike](https://eng-git.canterbury.ac.nz/seng302-2023/team-600/-/tree/U14-T18-CSS-framework-spike)
Over 2 hours and 45 minutes, I added the CSS library Bootstrap throughout the whole project on a separate branch off of the dev branch. The library was not limited to just the edit teams profile page in order to show the ease of use, quick implementation, and consistent styling which Bootstrap provides. Also, most of our pages have the same content injected into them so the styling is carried over e.g. the nav bar.\
Including the functionality of Bootstrap was quite easy as it only required a CDN link to the CSS file to be put into our header fragment and another JavaScript CDN link added at the top of every body tag in our program (this can be changed in the future to only be injected once). After the CDN links are added, to include the styling in our web pages, Bootstrap defined class names are added to any elements we want to style.

Edit: Instead of including a CDN link on every page of the website, we can instead use Gradle in combination of [webjars](https://www.webjars.org/) to manage our Bootstrap dependency. Gradle manages the dependency on the server by downloading the latest (or as specified) version of Bootstrap and we just need to include the dependency in our html files using Spring. This way, the client does not grab the Bootstrap files directly from Bootstrap's CDN but instead, our server saves the files from the CDN and distributes them directly to the client when they request our page(s).

#### Pros
- Enables consistent styling throughout the whole application as each component is limited to the styling which bootstrap provides
- Bootstrap provides a multitude of detailed and easy to read [guides](https://getbootstrap.com/docs/5.3/getting-started/introduction/) on how to style components which makes it very easy to pick up and use
- Styling new components is much faster as we don't have to write any new CSS
- Bootstrap natively changes the size and layout of content based on the size of the screen so our application seamlessly transitions between mobile and desktop browsers
- The styling which Bootstrap provides looks much better than the styling which we can produce on our own

#### Cons
- All currently styled content needs to have class names added/modified to fit Bootstrap's notation and class names
- Some layouts of nested elements need to be refactored
