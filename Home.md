   其实对于脚手架这个东东，刚开始感觉这个东西挺高级的，轻轻松松一个npm的指令构建一个项目基础骨架，简直不要太爽。像现在市场有很多的功能丰富的脚手架。比如，青睐react的：官网的[create-react-app](https://www.html.cn/create-react-app/docs/getting-started/)，阿里系的[dva-cli](https://dvajs.com/guide/getting-started.html#%E5%AE%89%E8%A3%85-dva-cli),以及[umi](https://umijs.org/docs)；喜欢vue的：[vue-cli](https://cli.vuejs.org/zh/guide/)等都是比较好玩的是脚手架；当然这些都是别人大牛的作品，我们一个在路上的小菜鸟，也需要奋发图强，跟上大牛的脚步。所以就比葫芦画瓢有小的东西my-cli，纯碎只是一时心血来潮。废话不多说，下面进入主题：

   在码代码之前，还是要先熟悉脚手架做了什么，以及怎么做的，不然也无法下嘴。一个做了什么：说白了就是下载了一个用户指定的项目模版，那是不是要有一个模版项目提供下载（本文暂不提供，旨在搞懂脚手架），一般项目模版放在git服务器上，至于是内网还是公网看各位大佬心情；另一个就是怎么做：这就要设计具体的实现问题，第一点解析用户输入的命令，第二点提示用户输入配置信息以及进度，第三点存在模版信息以及下载模版；接着就是实现了。
   1. 初始化项目
      通过npm初始化项目，得到package.json，然后根目录新建入口文件，index.js文件。接着开始安装一些需要的插件，在当前简易脚手架中，使用的有，commander：接受用户输入的命令，具体信息移步[commander](https://www.npmjs.com/package/commander)；chalk：改变输出信息的颜色，一般用于执行进度提示；详细移步[chalk](https://www.npmjs.com/package/chalk)；child_process：创建子进程，执行一些shell的命令任务；详细移步[child_process](http://nodejs.cn/api/child_process.html)；co：处理异步操作，详细移步[co](https://www.npmjs.com/package/co)；co-prompt：异步处理用户输入的信息，详细移步[co-prompt](https://www.npmjs.com/package/co-prompt)；ora：友好提示初始化进度信息，详细移步[ora](https://www.npmjs.com/package/ora)。npm install commander chalk child_process co co-prompt ora --save即可安装;
   2. 构思代码
      这个时候就要想怎么码代码了，首先是根据简易脚手架功能，大致有增，删，查，初始化四个指令。那就是通过commander配置四个指令，实现模版的可以增加多个，也可以单独删除指定其中一个，也可以查询所有，当然也可以初始化指定模版；所以，抽离四个小功能add，delete，init，list放到commanders文件夹下；具体代码实现移步源码；
   
基本到这里差不多结束了，不过如果你需要发布到npm的话，需要在package.json的文件中指定main的入口文件，欢迎各位大佬指正；