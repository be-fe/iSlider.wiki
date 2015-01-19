iSlider采用了固定3个`<li>`来展示内容，从而避免内容/图片过多时DOM越来越多，越来越卡的情况，但是同时使用上也要有一些额外需要注意的地方。

####需要使用事件代理绑定事件
在dom模式下，由于我们并没有将全部dom都加载到文档上，因此不能直接在dom内容上进行事件绑定
如果你使用jQuery或者Zapto，可以使用delegate或者on方法中的事件代理，用islider最外层的`wrap`或者`wrap > ul `来代理内部元素的事件，如果您不准备采用第三方库，我们提供了一个简单的bind方法来帮助您代理事件：
````
    islider = new iSlider(opts);
    islider.bind('click', '#test', function(){
        alert('success');
    })
````
其中第一个参数为事件类型，第二个参数为元素选择器，目前只支持简单的id，class和tag选择，语法和jQuery相同，第三个参数为回调函数。

####图片预加载
图片并不是一开始就全部加载的，我们会进行图片的预加载，如果发生换页，islider会自动加载下下张图片。

####销毁islider，释放内存
如果您制作的是一个单页应用，页面内容改变时可能需要销毁之前页面的内容，由于islider中进行了事件绑定，仅仅销毁页面元素无法清除islider的引用，islider提供了`destroy`方法来释放内存,例如:
````
    islider = new iSlider(opts);
    islider.destroy();
````