# Introduction

Sometimes, you will need some additional effects to help improve user experience of iSlider. One of them can be dots navigation menu. Please checkout demo/picture/picture_with_dots.html or http://localhost/MSlider/demo/dom/slide_with_dots.html to see the effects.

# Getting Started

_islider_index.js_ is a plugin for doing this. Firstly, please include after _islider.js_. 

Secondly, if you hope to make horizontal dots navigation menu for picture, please put code after the initialization of islider.

```var menuOpt = {
    top: ' ',
    width: '60%',
    diameter: '0.5em',
    borderColor: '#333',
};
islider.renderIndex(menuOpt);
```