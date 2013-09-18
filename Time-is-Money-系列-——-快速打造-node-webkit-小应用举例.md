## 目录
1. **前戏**
  * node-webkit 下载
  * 依赖
2. **摇身一变**
  * 召唤 Chromium 运行你的代码
  * node-webkit 窗口基础
    * 自定义窗口外观
    * 控制窗口
  * dom 的变化
  * 调用其他程序
  * 打包和发布
3. **饥渴难耐，想要更多**
  * 二进制化你的代码
  * 菜单以及托盘图标
  * 扩展阅读

## 前戏

在这个快速发展的互联网世界里，江湖上流传着这样一个传说：
> 总有一天HTML要独霸武林。

不过传说始终是传说，不要太在意细节，总之这说明江湖上正刮着这样的一股风就是了。

随着HTML5的大行其道，人们已经开始尝试用这个学习成本不高而又颇有风姿的武器迎战各种各样的需求。几大名门望族对HTML5大力支持，除开各怀心机的浏览器厂商不说，微软、Adobe等多家公司也将HTML5融入了旗下的多个产品。

Node-webkit就是这股潮流里涌起的一朵浪花。虽然用HTML5来开发桌面应用node-webkit并不是第一人，但其靠着时下同样火热的Node.js、性能强劲的chromium，提供了一个简单轻便的解决方案（虽然如果要捆绑运行时比起Adobe AIR来说要庞大，但是后者用的webkit版本效率底下得简直令人汗颜，而且还有一个相对麻烦的安全系统）。

现在键人就以前段时间开发的一个小工具为例，用5分钟的时间教会大家如何用 node-webkit 打造一个应用。这个小工具的源代码可以在[这里](https://github.com/7nights/Puzzle)查看。接下来我们会稍微用到一点。

#### node-webkit 下载
首先，我们需要获得node-webkit。什么是node-webkit呢？你可以简单地理解为一个被Node.js强势插入的浏览器。获得了Node.js的能力，我们就能突破传统的HTML5安全壁垒，开始大搞破坏了（大雾）。

把node-webkit当作一个浏览器，我们写好了代码，让他运行就是了。唯一的区别就是这个浏览器具备了Node.js的功能以及我们可以把浏览器的窗口给干掉，让用户不再强烈地感受到他们处在一个浏览器里。这样我们就有了类似于原生应用一般的体验。

那么现在就开始我们的下载吧，猛士们请通过猛戳以下链接得到她：

*Prebuilt binaries (v0.7.4 - Sep 18, 2013):*
* Linux: [32bit](https://s3.amazonaws.com/node-webkit/v0.7.4/node-webkit-v0.7.4-linux-ia32.tar.gz) / [64bit](https://s3.amazonaws.com/node-webkit/v0.7.4/node-webkit-v0.7.4-linux-x64.tar.gz)
* Windows: [win32](https://s3.amazonaws.com/node-webkit/v0.7.4/node-webkit-v0.7.4-win-ia32.zip)
* Mac: [32bit, 10.7+](https://s3.amazonaws.com/node-webkit/v0.7.4/node-webkit-v0.7.4-osx-ia32.zip)
[其他版本](https://github.com/rogerwang/node-webkit/wiki/Downloads-of-old-versions)

得到她以后让我们现在就开始动手吧~

#### 依赖
在开始之前，最后让我讲点东西，觉得无聊的话直接跳过吧。如果你使用过 Node.js ，那么你一定很清楚 Node.js 的依赖管理。事实上，我们在各种地方都会使用到依赖管理。同样的，我们当然可以在node-webkit里引入各种各样的第三方库。所有的 Node.js 内建库使用没有任何差别，例如直接使用 `var fs = require('fs');` 。第三方 Node.js 库我们可以使用 npm 进行安装。但是要注意，需要把第三方库安装到我们的应用程序目录下。例如：

```
./index.html
./package.json
./node_modules
./node_modules/...
```
不要因为使用Node.js的时候习惯了把第三方库装到全局空间里，然后在这里依然习惯性地这么做。

## 摇身一变
现在，你的html文件要摇身一变成本地应用。
#### 召唤 Chromium 运行你的程序
第一个激动人心的时刻到来了，我们现在就要在 node-webkit 这个“浏览器”里运行我们的代码了。你可以先创建一个文件夹，然后创建一个简单的index.html。大家都知道，在普通浏览器里我们只需要把 html 文件直接拖入浏览器就行，那么 node-webkit 有什么不同呢？每一个 node-webkit 的应用程序，都有一个配置文件。

于是，再在这个文件夹里新建一个文件。

喜闻乐见的这个配置文件的名字就是我们熟悉的 `package.json` 。我们的配置文件看起来像这样：
```
{
  "main": "index.html",
  "name": "Puzzle",
  "version": "0.1",
  "window": {
    "title": "Puzzle",
    "toolbar": false,
    "frame": false,
    "width": 450,
    "height": 332,
    "position": "center",
    "resizable": false,
    "icon": "img/puzzle.png",
    "show": false
  },
  "chromium-args": "--enable-threaded-compositing"
}
```
现在我们来解读一下，首先映入眼帘的"main"属性指定了我们的应用程序的起始页，也就是说当你把这个应用程序打包之后丢给“浏览器”的时候，浏览器要运行的那个页面。接下来的"name"是我们的应用程序名字，"version"是版本号。

`"window"`是关于这个应用程序执行的时候以怎样的窗口形态展示的参数。在默认的情况下，你将看到一个相对完整的浏览器窗口。顾名思义"title"就是窗口的标题；"toolbar"指定了是否显示工具栏；`"frame"`指定了是否显示浏览器窗口，我们这里要使用自定义的窗口外观，因此此项为false，我们就看不到浏览器窗口了；"show"指定了是否在一开始就显示浏览器窗口。大家知道浏览器加载页面是需要一定时间的，即使是文件全都在本地的页面。因此为了让用户获得较好的体验，我们可能让窗口在还没有加载完成的时候处于不可见的状态，当窗口加载完毕之后再显示出窗口。因此这里"show"设置为了false。

[完整的配置文件选项](https://github.com/rogerwang/node-webkit/wiki/Manifest-format)

接下来，`"chromium-args"`属性提供了在执行 Chromium 的时候的一些可选参数。

在这里我们开启了多线程合成。这是因为在我们这个应用里，他会执行一些耗时的工作：从磁盘中读取文件，绘制图片，压缩图片，以及转码图片。由于JavaScript在单线程中运行，当我们的复杂任务占用CPU阻塞UI更新的时候，会给用户带来很不好的体验。用户甚至会认为程序已经卡死，需要重启这个程序。当然我们有 WebWorker 可以把一些复杂的计算放到另一个线程里，但他并不是万能的（例如它不能进行canvas绘制），并且会加重代码编写的一些负担。为何不用另一个简单有效的方法呢？这个方法就是CSS3动画。开启了多线程的硬件合成之后，CSS3的硬件加速动画变能在另一个线程里很好的工作，不再会被主线程里的JavaScript代码阻塞了。当我们进行复杂计算的时候，通过一个CSS3动画来告知用户我们还没有死，依然再拼命地工作……

[完整的 Chromium 运行参数](http://src.chromium.org/svn/trunk/src/content/public/common/content_switches.cc)

配置文件一旦写好，我们就可以运行我们的程序了：将整个文件夹拖到 node-webkit 的可执行文件（例如windows平台下的 nw.exe）上，我们的程序就执行啦。

#### node-webkit 窗口基础
###### 自定义窗口外观
当我们把`frame`设置为false之后，浏览器窗口不见了，只留下了内容区域。现在我们需要让这个内容区域变成我们自己的窗口，所以首先我们要为它增加一个窗口应该具有的基本功能（看看你的窗口左上角或者右上角）：最小化，最大化以及关闭。既然没有了标准的窗口，我们就得用JS来实现这些功能了。先写好html代码，在`index.html`的第20行，可以看到我们写了一个button按钮实现关闭窗口的功能。
###### 控制窗口
那么如何操作窗口呢？node-webkit为我们提供了一系列窗口API。要使用他们很简单，我们首先要得到当前窗口，代码如下：
```javascript
var gui = require('nw.gui');
var win = gui.Window.get();

// 显示窗口
win.show();
// 最大化窗口
Window.maximize();
// 最小化窗口
win.minimize();
// 关闭窗口
win.close();
```
[完整的窗口API参考](https://github.com/rogerwang/node-webkit/wiki/Window#reference)。

令人有些许不解的是，node-webkit 的窗口控制并没有提供开始移动窗口的命令。要实现用鼠标可以拖动我们的窗口，只能通过给一个元素添加一条css样式：`-webkit-app-region: drag`。这个样式会让这个元素占据的这个区域获得一个特殊的能力：鼠标点击的时候可以移动这个窗口。
**你需要注意的是，这个不是类似于元素的点击事件，而是这个元素所占据的区域大小会获得这个能力。就算这个元素被其他元素覆盖，用户点击不到这个元素，但实际上用户点击这块区域的时候依然能拖动窗口，而这个区域内的所有元素都是不会被触发点击事件的。你可以简单地想象为：创建了一个浮在所有元素之上的遮罩，这个遮罩的大小等同于拥有这条样式的元素的大小。**
要将一个区域从可触发移动窗口的区域中移除，你需要使用`-webkit-app-region: no-drag`样式。

#### dom的变化
Node-webkit 提供了一些方便的改动。这些改动大多数是因为安全的考量而不存在于HTML里的。显然一个本地应用应该具有这些功能。如果你想有一个打开文件的对话框，给 input 元素添加 `nwdirectory` 属性；想要保存文件的对话框，给 input 元素添加 `nwsaveas` 属性，你还可以为付给他一个默认的文件名例如 `nwsaveasv="filename.txt"`。如果想要更好的用户体验，`nwworkingdir`属性可以赋予你控制文件对话框初始所在目录的能力。

另外一个能力是，你可以用 JavaScript 操纵一个 input 元素的 files 属性。例如：
```javascript
var f = new File('/path/to/file', 'name');
var files = new FileList();
files.append(f);
document.getElementById('input0').files = files;
```

#### 调用其他程序
既然我们获得了更强大的功能，我们就可以做更多的事情。

Puzzle这个小程序需要实现这样一个功能：除了拼接图片以外，它还需要把这些新生成的图片转化成png8的格式。这个时候我们需要借助到其他的工具。在经过一番慵懒地Google之后，我决定使用
**pngquant**
这个工具。他有跨平台的版本，支持命令行调用。于是我们可以使用Node.js的能力，通过命令行简单地调用他。

在 `app/js/controllers.js` 的161行，我们调用了它。并监听了它的标准错误流，以及进程结束事件，以便对整个 pngquant 的运行过程进行掌控。

#### 打包和发布
现在，我们终于可以发布我们的应用程序了。

一切的一切都很简单，把你的应用程序压缩成一个zip文件（……请务必不要加密他），然后重命名把扩展名zip改成nw。
如果你的环境变量里已经有了 node-webkit 的那个可执行程序，那么在控制台里输入类似下面的指令都是可以的:
```
nw C:\myApp
nw C:\myApp.nw
nw C:\myApp.zip
```

Mac OS X下类似于这样:
```
/Applications/node-webkit.app/Contents/MacOS/node-webkit myApp.nw
```
文件夹以及压缩后的文件都是可以的，为了方便你甚至可以直接把文件夹拖到 nw 上。

##### 把运行时捆绑到一起分发
上面的方法需要用户安装nw，甚至环境变量里还得有它。但对很多用户来说，这似乎有点太麻烦甚至困难了。
因此我们可以把我们的文件和运行时捆绑到一起，生成一个可执行文件进行发布。

##### Windows
```
copy /b nw.exe+app.nw app.exe
```
除此之外一定记住，除了生成的这个app.exe，
**你还需要一起附带一系列的插件。**

在 windows 下，nw.pak以及icudt.dll是必须的。前者提供了重要的JavaScript库，后者提供了一些重要的网络库。带上 `ffmpegsumo.dll` 用来提供对 `<video>` 和 `<audio>` 标签的支持。

`libEGL.dll` 以及 `libGLESv2.dll` 提供 WebGL 以及 GPU 加速的支持，你应该同样带上他们。带上`D3DCompiler_43.dll` 以及 `d3dx9_43.dll` 确保 WebGL 能在更多硬件上正常工作。

**如果你想修改打包出来的可执行文件图标(就像Puzzle做的那样)，可以使用例如 reshacker 这样的工具**

##### Linux
和Windows类似的指令:
```
cat /usr/bin/nw app.nw > app && chmod +x app 
```
同样`nw.pak`是必须带上的，带上`libffmpeg.so`以提供对媒体播放的支持。

##### Mac OS X
在OS X下，node-webkit.app是一个很容易更改的目录。要让 `node-webkit` 自动打开你的应用程序，你需要把它放在 `Contens/Resources` 下并且命名为 `app.nw`. 它可以不是一个zip文件，例如为了方便调试你可以直接给这个文件夹取名app.nw。接下来你需要修改:
* Contents/Resources/app.icns: 应用程序的图标
* Contents/Info.plist: 包描述文件

## 饥渴难耐，需要更多
如果你坚持看到了这里，相信你是对 node-webkit 拥有一定兴趣的。那么你一定迫切的想知道关于它的更多。

#### 二进制化你的代码
node-webkit 还提供了很多的功能，得益于V8引擎，V8 snapshot可以用来保护你的代码并提高一定的速度。

在你下载的 node-webkit 里，会主要到一个叫 nwsnapshot 的可执行文件。用它来把你的js代码转化为本地代码：
```
nwsnapshot --extra_code source.js snapshot.bin
```
(名字随意取)

除此之外，你需要在 `package.json` 里申明:
```
"snapshot" : "snapshot.bin"
```

**关于snapshot的运行**
这段被转换的代码，会在应用程序被运行的一开始就加载。可想而知，你只能把这些代码放在全局域里运行。而且它运行的时间早到连 Node 以及 DOM 都还没有被定义。因此 `window` 都是没有定义的。于是你最好只在这里面定义一些变量或者函数，然后把 window 等作为参数传递过去。

#### 菜单以及托盘图标
由于Puzzle没有涉及，因此前段过程中没有提到。node-webkit同样提供了菜单以及托盘图标的支持。
他们的使用方法都很简单，请参见：[菜单](https://github.com/rogerwang/node-webkit/wiki/Menu)

#### 扩展阅读
我们5分钟的教程（……），即将结束了。相信你如果坚持看完，就能理解大标题停留在 `饥渴难耐` 的用意。这个简短的介绍里有很多东西没有提到，如果感兴趣你一定会自己去了解更多。这里附上一些其他的有趣的扩展阅读，例如：
[Node.js C++ addon编写实战](http://deadhorse.me/nodejs/2012/10/08/c_addon_in_nodejs_node_gyp.html)

最后，希望你能对这个有趣的世界感兴趣。