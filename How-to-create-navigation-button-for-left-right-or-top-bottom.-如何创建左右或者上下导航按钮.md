# Introduction

Navigation button seem to be another important plugin for sliders. Here is what we have for developers.

# Getting Started

_islider_plugin.js_ works either for dots navigation menu or for navigation button. Firstly, please include it after _islider.js_. 

Secondly, if you hope to make horizontal dots navigation button, please put code after the initialization of islider.

```
var btnOpt = {
    isLooping: false,
    isVertical: false,
    width: '3em',
    height: '3em',
    backgroundColor: '#777',
    border: '2px solid #fff'
};

islider.renderBtn(btnOpt);
```

Afterwards, please add a callback function back in option object for islider:

```
onslidechange: function(idx) {
    islider.changeIndexBtn();
}
```

If you prefer a vertical navigation buttons with looping pictures/doms, put the following code instead:
```
var btnOpt = {
    isLooping: true,
    isVertical: true,
    width: '3em',
    height: '3em',
    backgroundColor: '#777',
    border: '2px solid #fff'
};

islider.renderBtn(btnOpt);
```

# More Customization
You may not be satisfactory with above explanation since it is too simple. You hope to customize what you want. If so, you can change the option value provided below.



|Option Type      |  Name                        |   Explanation          |
|-----------------|------------------------------|------------------------|             
|@param {Object}  |  menuOpts                    |   Options              |
|@param {Boolean} |  menuOpts.isVertical         |   Veritcal/Horizontal  | 
|@param {Boolean} |  menuOpts.isLooping          |   Looping content      |  
|@param {String}  |  menuOpts.width              |   width                |
|@param {String}  |  menuOpts.height             |   height               |
|@param {String}  |  menuOpts.top                |   top position         |
|@param {String}  |  menuOpts.bottom             |   bottom position      |
|@param {String}  |  menuOpts.left               |   left position        |
|@param {String}  |  menuOpts.right              |   right position       |
|@param {String}  |  menuOpts.backgroundColor    |   background color     |
|@param {String}  |  menuOpts.border             |   style of border      |
|@param {String}  |  menuOpts.className          |   css class            |


# 介绍

有时候，你需要更多的插件或者效果以改善islider的用户体验。其中一个可能是圆点状导航按钮。请查看demo/picture/picture_with_dots.html 或者 demo/dom/slide_with_dots.html 的具体效果。

# 开始部署

_islider_plugin.js_ 是实现圆点状导航按钮的插件。首先，请将它包含在islider.js之后。

然后，如果你希望给islider创建水平的导航按钮, 请将以下代码放在islider的初始化代码之后：

```
var dotOpt = {
    top: ' ',
    width: '60%',
    diameter: '0.5em',
    borderColor: '#333',
};
islider.renderDot(menuOpt);
```

之后，请添加一个回调函数到islider的参数对象里面：

```
onslidechange: function(idx) {
    islider.changeIndexDot();
}
```

如果你更喜欢做垂直的按钮，请代之以下面的代码：
```
var dotOpt = {
    isVertical: true,
    left: ' ',
    right: '0',
    height: '20%',
    borderColor: '#777',
    diameter: '0.5em'
};

islider.renderDot(dotOpt);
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