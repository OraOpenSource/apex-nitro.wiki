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

**`javascriptConcatenation.enabled`** : `boolean`, default `true`
> Turns on and off the javascript concatenation feature.

**`javascriptConcatenation.finalName`** : `string`, default `app`
> Represents the name of the final file, after concatenation.  
> Only applies if `javascriptConcatenation.enabled` is `true`.  
> Will become `app.js` and `app.min.js`

### CSS Concatenation

**`cssConcatenation.enabled`** : `boolean`, default `true`
> Turns on and off the css concatenation feature.

**`cssConcatenation.finalName`** : `string`, default `app`
> Represents the name of the final file, after concatenation.  
> Only applies if `cssConcatenation.enabled` is `true`.  
> Will become `app.css` and `app.min.css`

### Sass

**`sass.enabled`** : `boolean`, default `false`
> Turns on and off the sass parsing feature.

*If sass enabled, css concatenation will be disabled. It's up to you to properly concatenate files in sass (using imports)*

### Browsersync

**`browsersync.enabled`** : `boolean`, default `false`
> Turns on and off the browsersync feature.

**`browsersync.port`** : `int`, default `3000`
> This is the port that browsersync will use to serve your static files.

**`browsersync.notify`** : `boolean`, default `true`
> This option makes browsersync alert you when a file is dynamically injected to you browser.  
> Useful for Javascript & CSS development, as you won't have to manually refresh your browser. 

**`browsersync.apexURL`** : `string`
> This is the complete URL to your APEX application. You need to include `AppId` and `PageId`.
> Example: `https://apex.oracle.com/pls/apex/f?p=AppId:PageId`

**`browsersync.multipleDevices`** : `boolean`, default `true`
> Turn this on if you want to use multiple devices with browsersync. Your local network IP address will be used instead of `localhost`.
> Useful for responsive design and cross-browser testing development.