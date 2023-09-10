[[_TOC_]]

## Problem
When creating a graph with time on the x-axis using [chartjs](/Technical-Documentation/Spikes/Chart.js-Research-Spike), I found that [I required a date library and a corresponding adapte](https://www.chartjs.org/docs/latest/axes/cartesian/time.html#date-adapters) in order to create the time scale. Chartjs provides [a list](https://github.com/chartjs/awesome#adapters) of date libraries and adapters to pick from. From this list, I ended up choosing the date time library [Luxon](https://github.com/moment/luxon) and the adapter library [chartjs-adapter-luxon](https://github.com/chartjs/chartjs-adapter-luxon).

## Alternatives to using Luxon and Chartjs-adapter-luxon
- [dayjs](https://github.com/iamkun/dayjs) and [chartjs-adapter-dayjs-4](https://github.com/bolstycjw/chartjs-adapter-dayjs-4)
  - Could not find chartjs-adapter-dayjs-x.y.z on webjars (But can deploy it on webjars via the npm package)
- [date-fns](https://github.com/date-fns/date-fns) and [chartjs-adapter-date-fns](https://github.com/chartjs/chartjs-adapter-date-fns)
- [moment.js](https://github.com/moment/moment) and [chartjs-adapter-moment](https://github.com/chartjs/chartjs-adapter-moment)
  - moment.js is marked as legacy code now and it is advised to use another library
- [spacetime](https://github.com/spencermountain/spacetime) and [chartjs-adapter-spacetime](https://github.com/nfinished/chartjs-adapter-spacetime)
  - Parts of the chartjs-adapter-spacetime library is based on Chartjs-adapter-luxon
  - Could not find spacetime or chartjs-adapter-spacetime on webjars

So really, the only alternative possible was moment.js (which Luxon is based on) and date-fns.
However, when it comes to using the libraries with chart.js, there is virtually no difference as the features are all handed in the background via chart.js. No matter which library chosen, it is simply changing the scale type to 'time' in the Chart.

```javascript
options: {
    scales: {
        x: {
            type: 'time',
        }
    }
}
```

## Ups and Downs
Pros:
- Extremely easy to add the plugin to chart.js
- "Just works" and no other configuration is needed

Cons:
- Needed to figure out which JavaScript file to import from Luxon and Chartjs-adapter-luxon from the webjar

Finding the date time library and Adapter library only took a few minutes due to the list of recommended libraries provided by Chart.js. Finding the webjar imports was also really simple as it was just a quick search on the official Webjar site. The hardest part of the whole process, including creating the Chartjs graphs using the extention was finding the path to the correct file to import from each library. In the end, I found out that I needed to import `/luxon/3.4.3/build/global/luxon.min.js` and `/chartjs-adapter-luxon/1.3.1/dist/chartjs-adapter-luxon.umd.js`.

## Implementation
### Webjars
Luxon and Chartjs-adapter-luxon are imported into the application using Gradle and Webjars. The versions of the librarys can be managed by checking the official [webjars](https://www.webjars.org/) website at the start of each sprint for a new (minor) release of the library and upgrading to it in our build.gradle file.

### JavaScript Imports
To simply the import of Chartjs, Luxon, and Chartjs-adapter-luxon, I created a thymeleaf fragment which can be inserted into the header of any page(s) which require chartjs to be imported. This way, the extensions for chartjs are consistent on all the pages which require chartjs. This fragment can be put into the header fragment (which is imported on all pages) if for some reason we wanted chartjs on all the pages of the application. 

## Licencing
Both Luxon and Chartjs-adapter-luxon are licenced under a MIT licence, meaning we are free to use and distribute the software.
