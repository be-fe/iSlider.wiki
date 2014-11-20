[[ http://serverimg.qiniudn.com/isliderdom_dots.png | height = 450px ]]
[[ http://serverimg.qiniudn.com/isliderpic_dots.png | height = 450px ]]

# Introduction

Sometimes, you will need some additional effects to help improve user experience of iSlider. One of them can be dots navigation menu. Please checkout demo/picture/picture_with_dots.html or demo/dom/slide_with_dots.html to see the effects.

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

Afterwards, please add a callback function back in option object for islider:

```
onslidechange: function(idx) {
                   islider.changeIndex();
}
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


# 介绍

有时候，你需要更多的插件或者效果以改善islider的用户体验。其中一个可能是圆点状导航按钮。请查看demo/picture/picture_with_dots.html 或者 demo/dom/slide_with_dots.html 的具体效果。

# 开始部署

_islider_index.js_ 是实现圆点状导航按钮的插件。首先，请将它包含在islider.js之后。

然后，如果你希望给islider创建水平的导航按钮, 请将以下代码放在islider的初始化代码之后：

```
var menuOpt = {
    top: ' ',
    width: '60%',
    diameter: '0.5em',
    borderColor: '#333',
};
islider.renderIndex(menuOpt);
```

之后，请添加一个回调函数到islider的参数对象里面：

```
onslidechange: function(idx) {
                   islider.changeIndex();
}
```

如果你更喜欢做垂直的按钮，请代之以下面的代码：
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

# 自定义
你可能还不满足于上面的例子。不用担心，我们提供了一系列的参数供你设置，你可以一直设置达致你最喜欢的效果为止。

|参数类型          |  名称                 |   解释                 |
|-----------------|-----------------------|------------------------|             
|@param {Object}  |  menuOpts             |   参数              |
|@param {Boolean} |  menuOpts.isVertical  |   垂直/水平  |   
|@param {String}  |  menuOpts.width       |   宽度                |
|@param {String}  |  menuOpts.height      |   高度               |
|@param {String}  |  menuOpts.top         |   距高         |
|@param {String}  |  menuOpts.bottom      |   距底      |
|@param {String}  |  menuOpts.left        |   距左        |
|@param {String}  |  menuOpts.right       |   距右       |
|@param {String}  |  menuOpts.diameter    |   直径   |
|@param {String}  |  menuOpts.borderColor |   边框颜色      |
|@param {String}  |  menuOpts.className   |   css类            |