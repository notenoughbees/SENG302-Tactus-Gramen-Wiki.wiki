## Themeing?
Can we change the base bootstrap colours to match the theme of our application?

## Bootstrap SASS
While researching how to theme our Bootstrap application, I discovered that Bootstrap uses Sass to compile scss (Sassy CSS) files into the CSS files we use to style our app. To compile our bootstrap files, we have a main.scss file under /resources/scss that imports the necessary bootstrap classes for compilation. In this file, we can directly override the base bootstrap light and dark theme variables and apply them to their respective themes. As shown in the commit below.

[Link to commit showing primary colour override](https://eng-git.canterbury.ac.nz/seng302-2023/team-600/-/commit/fa26502b95f4019fb9f688b83b937b57f6aeb8b4)

To find specific sass variables to override (forms for example), each page on the bootstrap documentation has a section that lists all the sass variables. [Form control sass variables](https://getbootstrap.com/docs/5.3/forms/form-control/#sass-variables). These can be added in the light and dark theme overrides (shown above) or in your own custom theme.

Time spent: 3 hours