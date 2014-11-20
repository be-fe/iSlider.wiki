# Introduction

Sometimes, you will need some additional effects to help improve user experience of iSlider. One of them can be dots navigation menu. Please checkout demo/picture/picture_with_dots.html or http://localhost/MSlider/demo/dom/slide_with_dots.html to see the effects.

# Getting Started

_islider_index.js_ is a plugin for doing this. Firstly, please include after _islider.js_. 

Secondly, if you hope to make horizontal dots navigation menu for picture, please put code after the initialization of islider.

```
var menuOpt = {
    top: ' ',
    width: '60%',
    diameter: '0.5em',
    borderColor: '#333',
};
islider.renderIndex(menuOpt);
```
If you prefer a vertical dots navigation menu, put the following code instead:
```
var menuOpt = {
    isVertical: true,
    left: ' ',
    right: '0',
    height: '20%',
    borderColor: '#777',
    diameter: '0.5em'
};

islider.renderIndex(menuOpt);
```

# More Customization
You may not be satisfactory with above explanation since it is too simple. You hope to customize what you want. If so, you can change the option value provided below.

@param {Object}      menuOpts                参数集         Options
@param {Boolean}     menuOpts.isVertical     垂直/居中      Veritcal/Horizontal     
@param {String}      menuOpts.width          宽度           width
@param {String}      menuOpts.height         高度           height
@param {String}      menuOpts.top            距高           top position
@param {String}      menuOpts.bottom         距底           bottom position
@param {String}      menuOpts.left           距左           left position
@param {String}      menuOpts.right          距右           right position
@param {String}      menuOpts.diameter       直径           diameter of points
@param {String}      menuOpts.borderColor    边框颜色        color of border
@param {String}      menuOpts.className      CSS类          css class