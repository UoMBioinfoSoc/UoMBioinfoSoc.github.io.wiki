Welcome to the UoMBioinfoSoc.github.io wiki!

Usage guide:

* [index.HTML](https://github.com/UoMBioinfoSoc/UoMBioinfoSoc.github.io/blob/master/index.html) contains Ruby commands interpreted by the packages specified in the [Gemfile](https://github.com/UoMBioinfoSoc/UoMBioinfoSoc.github.io/blob/master/Gemfile) ... (?) and Jekyll gets these executed to produce HTML (the results can be seen in `_site/index.html` - the `_site` directory is listed in the [`.gitignore`](https://github.com/UoMBioinfoSoc/UoMBioinfoSoc.github.io/blob/master/.gitignore) thus never deposited in this repo)
* CSS is generated in `_site/css` from SASS files in the `css` directory. To add custom styles, edit [`main.sass`](https://github.com/UoMBioinfoSoc/UoMBioinfoSoc.github.io/blob/master/css/main.sass), following SASS's 2-space-nesting layout ([explained here](http://blog.teamtreehouse.com/the-absolute-beginners-guide-to-sass)).