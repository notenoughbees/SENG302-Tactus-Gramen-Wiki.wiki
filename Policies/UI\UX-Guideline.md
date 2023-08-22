The purpose of the UI/UX guideline is to provide a strict guide for anyone styling the application in order to keep a consistent theme throughout the entire product.

# Bootstrap
Bootstrap is the CSS framework we are using to style the application. Bootstrap provides simple yet in depth [guides](https://getbootstrap.com/docs/5.2/getting-started/introduction/) on how to style html components.

## Guideline
- When implementing an existing (html) component, refer to the documentation in the UI/UX guideline (see [Bootstrap styled components](#bootstrap-styled-components)) on how to style the component and/or the styling within the code itself.
- When implementing a new (html) component which has not been implemented on the website before.
- If/When using custom styling, a general idea of what is happening must be documented on this page see [Custom styling](#custom-styling).
- Avoid using inline styling/css

---

### Bootstrap styled components
#### General styling
In general, all body content (excluding the navbar) needs to be wrapped in a `<div class="container"><div>` this is to ensure that bootstrap can dynamically scale and resize the content on the page based on certain screen widths to provide a screen-size responsive experience across mobile and desktop browsers.

#### Navigation bar
The navigation bar uses Bootstrap's [Navbar](https://getbootstrap.com/docs/5.2/components/navbar/) styling guide in combination with [sticky-top](https://getbootstrap.com/docs/5.2/helpers/position/#sticky-top) to keep the navbar at the top of the page and custom css class `nav-color` to set the background colour of the nav bar to `--bs-teal`, a predefined colour from Bootstrap.\
Individual links on the nav bar are wrapped as unordered list elements with the styling class `nav-item`.

#### Forms
Form inputs themselves require the `form-control` class for styling. Labels for form inputs require the `form-label` class. There is no requirement for the `<form>` element itself to have a styling class. For an example, refer to the teamForm.html fragment.
Form validation messages/implementation can be found [here](https://getbootstrap.com/docs/5.2/forms/validation/). The most notable information from this resource, is that forms need a `novalidate` attribute added to the `<form>` tags to disable default client side html form validation (e.g. from `required` attributes). When a form is validated on the server side, if it is invalid then `.is-invalid` classes are added to the inputs which are invalid and `.is-valid` classes are added to to valid inputs using Thymeleaf.

#### Tables
Tables should use the styling outlined in [Bootstrap tables](https://getbootstrap.com/docs/5.2/content/tables/). Tables should be [borderless](https://getbootstrap.com/docs/5.2/content/tables/#tables-without-borders), [hoverable](https://getbootstrap.com/docs/5.2/content/tables/#hoverable-rows), and [striped](https://getbootstrap.com/docs/5.2/content/tables/#striped-rows).

---

### Custom styling
#### Profile images
Profile images have three custom classes for styling based on whether the image is in the navbar, on a profile page, or in a list. (`profile-list-image`, `profile-page-image`, `profile-image-navbar`)

#### Form inputs with type `number`
By default, HTML inputs with type `number` include spinners (arrows for incrementing and decrementing the number value) on the right side of the box. Custom CSS is used site wide to override this property and disable it outright. If the spinner feature is ever required in an element, override `input::--webkit-outer-spin-button` and `input::--webkit-outer-spin-button`'s `-webkit-apperance` using `!important`.

## Bootstrap themeing
#### Colours
Bootstrap comes with a colour pallet that is applied across our application. The main colour options are:
- primary
- secondary
- tertiary
- success
- info
- warning
- danger
- light
- dark


To access these colours in your custom CSS please use `var(--bs-primary)`

#### Sass
Bootstrap uses scss files (Sassy CSS) to compile the bootstrap files we use in our application. as outlined in [this spike](https://eng-git.canterbury.ac.nz/seng302-2023/team-600/-/wikis/Bootstrap-themes-spike)

#### Light and Dark mode
By default, bootstrap comes with light and dark themes. The base colours and styling for these themes can be overwritten in our /resources/scss/main.scss file and uses the scss language.

Example light and dark theme overrides
![image](uploads/0fb349477a82b31a975f7fc11756f20d/image.png)

To find sass variables for specific Bootstrap elements, visit the documentation and scroll down to the Sass variables section. [Example](https://getbootstrap.com/docs/5.3/components/card/#sass-variables)
