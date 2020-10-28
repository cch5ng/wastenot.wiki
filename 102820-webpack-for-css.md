* typescript import doesn't appear to work with .scss files

   * currently using: https://github.com/seek-oss/css-modules-typescript-loader#readme

todo

* https://github.com/gajus/babel-plugin-react-css-modules

------

X-typescript import css module issue

* https://stackoverflow.com/questions/40382842/cant-import-css-scss-modules-typescript-says-cannot-find-module

   * try the 44 vote solution




evaluating currently

* https://medium.com/@sapegin/css-modules-with-typescript-and-webpack-6b221ebe5f10

* https://github.com/Jimdo/typings-for-css-modules-loader

   * unclear if this is really necessary

* due to error from .tsx file like:

` Cannot find module './Alerts.css' or its corresponding type declarations`

---

https://github.com/gajus/babel-plugin-react-css-modules

   * in sum, webpack should now be supporting sass files and postcss/autoprefixer plugin

   * think I would like to add on some support for css modules, looking at

      * https://github.com/gajus/babel-plugin-react-css-modules

https://hackernoon.com/a-tale-of-webpack-4-and-how-to-finally-configure-it-in-the-right-way-4e94c8e7e5c1

https://webpack.js.org/loaders/postcss-loader/

https://webpack.js.org/loaders/sass-loader/