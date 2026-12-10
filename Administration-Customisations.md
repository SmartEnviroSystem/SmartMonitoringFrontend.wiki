# Customisations

Customisations are adaptations of SmartMonitoring for a specific use case (for example, for a rooftop installation or air-quality measurements). They are separate from the core SmartMonitoring code and are stored in the `/customisations` folder so they can be backed up separately and reapplied independently during an update.

The following table provides an overview of the available customisations:

| File | Explanation |
| --- | --- |
| `global.css` | Changes to the appearance / setting the labels for units |
| `data/collect.js` | Settings for the data collection page |
| `data/datadesc.js` | Settings for the colouring of values on all pages and in charts |
| `data/survey.js` | Definition of questions for survey-based data collection |
| `data/sync.js` | Settings for data synchronisation |
| `object/dashboard.js` | Settings for the dashboard |
| `object/scheme.js` | Settings for the schematic view |

## global.css

## data/collect.js

## data/datadesc.js

## data/survey.js

Example of defining a single question. The answer options are displayed as graphics.

```javascript
window['custom_questiondef'] = [{
    id: 1,
    attr: "feeling",
    question: 'How do you feel about the room climate right now?',
    type: "icon",
    multiples: "false",
    required: "true",
    options: [
        {
            value: 1,
            title: "Bad",
            image: '../../customisations/data/survey-smiley-bad.svg'
        },
        {
            value: 2,
            title: "So-so",
            image: '../../customisations/data/survey-smiley-neutral.svg'
        },
        {
            value: 3,
            title: "Good",
            image: '../../customisations/data/survey-smiley-good.svg'
        }
    ]
}];
```

Further options for configuring the survey are described in the SWAC documentation for the Question component.

## data/sync.js

## object/dashboard.js

## object/scheme.js

