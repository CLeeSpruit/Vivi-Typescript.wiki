Before we get started, I recommend starting with the [Vivi boilderplate](https://github.com/CassandraSpruit/Vivi-Boilerplate)Vivi boilerplate. Even if you're planning on adapting Vivi to an existing project or doing something custom, reverse engineering boilerplate code is one of the quickest ways to learning a new framework.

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

## [Typescript](http://www.typescriptlang.org/)
Vivi is built off of Typescript and heavily recommends using it for your project. It's probably possible to run it along normal javascript, but it's unsupported (for now).

## [rxjs](https://rxjs-dev.firebaseapp.com/)
RxJs is used for event handling in Vivi.

# Installation
To install using npm, open a terminal/console window where package.json lives and enter the following command:
```bash
npm i --save-dev @cspruit/vivi
```