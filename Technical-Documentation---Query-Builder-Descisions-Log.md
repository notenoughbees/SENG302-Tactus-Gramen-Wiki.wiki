How could we create a query system where where can pass in options and it creates a dynamic query based on those options.
![Design diagram of the workflow](uploads/633cb00b32ea271b30fa0f3eb2b1334d/image.png)
Design diagram of the workflow and how the query builder should function. This takes in a search object parameter where all potential filters are assigned inside of the object.

This will then create a native SQL query extensions that can be passed into the repositories to be added onto the base extension. The decision to only create the extension was so that we would not need to worry about doing the select from statement in the query builder.