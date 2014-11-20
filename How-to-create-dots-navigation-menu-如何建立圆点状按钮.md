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



|Option Type      |  Name                 |   Explanation          |
|-----------------|-----------------------|------------------------|             
|@param {Object}  |  menuOpts             |   Options              |
|@param {Boolean} |  menuOpts.isVertical  |   Veritcal/Horizontal  |   
|@param {String}  |  menuOpts.width       |   width                |
|@param {String}  |  menuOpts.height      |   height               |
|@param {String}  |  menuOpts.top         |   top position         |
|@param {String}  |  menuOpts.bottom      |   bottom position      |
|@param {String}  |  menuOpts.left        |   left position        |
|@param {String}  |  menuOpts.right       |   right position       |
|@param {String}  |  menuOpts.diameter    |   diameter of points   |
|@param {String}  |  menuOpts.borderColor |   color of border      |
|@param {String}  |  menuOpts.className   |   css class            |