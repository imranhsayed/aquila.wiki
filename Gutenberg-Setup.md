- Install the following packages
```shell
npm i @wordpress/base-styles @wordpress/block-editor @wordpress/blocks @wordpress/components @wordpress/compose @wordpress/data @wordpress/element @wordpress/hooks @wordpress/i18n @wordpress/icons @wordpress/dependency-extraction-webpack-plugin -D
```

- Add in your webpack config
```javascript
const DependencyExtractionWebpackPlugin = require( '@wordpress/dependency-extraction-webpack-plugin' );
```
* Add in your webpack config plugins.
```javascript
  new DependencyExtractionWebpackPlugin( {
    injectPolyfill: true,
    combineAssets: true,
  } )
```