The `config.json` file needs to be configured to your project needs. This is the basic `config.json` file:

```json
{
    "javascriptConcat": {
        "enabled": true,
        "finalName": "app"
    },
    "cssConcat": {
        "enabled": true,
        "finalName": "app"
    },
    "sass": {
        "enabled": false
    },
    "browsersync": {
        "enabled": false,
        "port": 3000,
        "notify": true,
        "apexURL": "",
        "multipleDevices": false
    }
}
```

### Javascript Concatenation

`javascriptConcatenation.enabled` : `boolean`, default `true`
> Turns on and off the javascript concatenation feature.

`javascriptConcatenation.finalName` : `string`, default `app`
> Represents the name of the final file, after concatenation. Only applies if `javascriptConcatenation.enabled` is true. Will become `app.js` and `app.min.js`