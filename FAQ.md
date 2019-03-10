# FAQ

## Q1：GitHub如何提交项目？

结合在培训会上的提交经历，我们项目提交的方式就和当晚提交组队信息是一样的。在大家进行了“fork”的操作之后，整个项目存储的位置分成了三部分：科协的云端项目仓库、大家自己账户下的云端项目仓库、自己电脑上的项目仓库，每个项目仓库都在相互独立的做版本管理。
在电脑上更改了项目之后，提交项目的步骤如下：
  1. 打开GitHub Descktop把新的更改提交到本机上的项目仓库（ **commit** ）。注意提交的项目名称是 **你的GitHub账户名/Unified-Registration-System** ，分支（ **branch** ）默认为master，也可小组商量提交到需要的分支上。 
  2. 提交完成后，需要上传到自己的云端项目仓库（ **push** ），等待上传完成。
  3. 打开网页版GitHub，登陆自己的账户查看新的更改是否上传到自己的云端仓库，再次提醒你自己账户名下的云端仓库名是 **你的GitHub账户名/Unified-Registration-System** 
  4. 如果整个小程序已经全部完成，那么需要向科协的主项目仓库发起一个提交请求（ **pull request简称PR** ）。请求提交后我们会审核你的代码并与其他小组完成的代码比对，择取写的好的部分加入最终项目。
![GitHub提交指令示意](http://assets.processon.com/chart_image/5c84ffece4b0ed6b42fb0fa6.png?_=1552221024538)

## Q2：微信小程序的JSON是什么文件？

微信小程序的JSON是配置文件，里面不是逻辑代码。每个页面的JSON文件和app.json文件都是用于标明配置一些东西，比如说使用一个组件（ **component** ）需要在对应页面的json文件中声明。具体信息请参考[微信小程序代码构成](https://developers.weixin.qq.com/miniprogram/dev/quickstart/basic/file.html)

## Q3：数据传输的接口和格式是什么？怎么用？

- 数据传输使用JSON格式传输数据，本项目中的接口说明见[可供使用的后端接口](https://github.com/TuringCup-11th/Unified-Registration-System/wiki#%E5%8F%AF%E4%BE%9B%E4%BD%BF%E7%94%A8%E7%9A%84%E5%90%8E%E7%AB%AF%E6%8E%A5%E5%8F%A3)。
- Q2当中JSON文件的内容就是JSON。JSON比较突出的优点是使用键值对来表示每一项数据，在传输时是一个字符串，保证了传输可靠又调用方便。JSON的数据结构主要是数组（array）、对象（object）、键值对（子类型包括string、number、boolean等）,数据结构可以嵌套。参考教程[JSON-菜鸟教程](http://www.runoob.com/json/json-tutorial.html)
- 接口调用需要发起HTTP网络请求，使用**wx.request**即可，请参考官方文档[网络-小程序](https://developers.weixin.qq.com/miniprogram/dev/api/wx.request.html)和视频教程[发起请求API-学做小程序](https://v.qq.com/x/cover/65ldm4gfhy64im0/h06210az5vm.html?)

## Q4：有多少个活动？

活动数目是动态的，数目由发起了多少个活动决定。如果有多个活动，你获取到的数据将是一个有多个元素的数组，每个元素是一个活动对象。请仔细阅读接口说明，见[可供使用的后端接口](https://github.com/TuringCup-11th/Unified-Registration-System/wiki#%E5%8F%AF%E4%BE%9B%E4%BD%BF%E7%94%A8%E7%9A%84%E5%90%8E%E7%AB%AF%E6%8E%A5%E5%8F%A3)

## Q5：如何根据不同的活动个数动态生成UI？

动态生成表单需要一个嵌套的wxml组件结构，控制数目可以使用**wx:for**来实现。参考一下视频教程实现根据不同活动数目生成列表信息：
- [数据绑定-学做小程序](https://v.qq.com/x/cover/65ldm4gfhy64im0/y0621a76wzx.html?)
- [列表渲染-学做小程序](https://v.qq.com/x/cover/65ldm4gfhy64im0/w0621vemfva.html?)