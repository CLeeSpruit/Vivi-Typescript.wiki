Before we get started, I recommend starting with the [Vivi boilerplate](https://github.com/CassandraSpruit/Vivi-Boilerplate). Even if you're planning on adapting Vivi to an existing project or doing something custom, reverse engineering boilerplate code is one of the quickest ways to learning a new framework.

# Requirements
## [webpack](https://webpack.js.org/)
Vivi uses the alias feature in webpack's module resolution to run the magic behind automatic template and style loading. 

The following code **must** be included in the webpack config:
```javascript
    module.exports = [{
        resolve: {
            alias: {
                vivi_application: path.resolve(__dirname, 'path/to/application')
            }
        }
    }];
```

## [rxjs](https://rxjs-dev.firebaseapp.com/)
RxJs is used for event handling in Vivi.

# Installation
To install using npm, open a terminal/console window where package.json lives and enter the following command:
```bash
npm i --save-dev @cspruit/vivi
```