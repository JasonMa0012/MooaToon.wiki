# 安装MooaToon

目前需要手动安装, 之后会开发一个自动安装工具.

根据你的网速和CPU, 整个安装过程可能需要5~10个小时, 请稍安勿躁, 如果过程中有无法解决的问题可以提交[Issues](https://github.com/JasonMa0012/MooaToon/issues/new).

## - 普通用户

### 关联账号

在开始之前, 你需要一个**[Epic账号](https://www.unrealengine.com/)**和**[Github账号](https://github.com/)**, 如果没有请前往注册.

然后前往该[链接](https://www.unrealengine.com/zh-CN/blog/updated-authentication-process-for-connecting-epic-github-accounts), 按照文中指示将Github账号关联到Epic账号.

返回Github, 前往Your Organizations, 接受Epic的邀请加入组织.

![image-20221212004135659](Home.assets/image-20221212004135659.png)![image-20221212004144195](Home.assets/image-20221212004144195.png)

### 下载MooaToon引导仓库

[下载](https://github.com/JasonMa0012/MooaToon)此仓库的Zip, 解压到你认为合适的位置, 强烈建议至少保留100~200GB的SSD硬盘空间.

然后可以开始安装过程.

### 使用工具自动安装

依次执行:

- `_1_1_Install_Git.bat`以默认设置安装Git
- `_1_2_Install_VisualStudio.bat`以默认设置安装VS2022
- 保存你的工作内容
- `_1_3_Restart_Computer.bat`重启电脑
- `_2_0_Install_And_Run_MooaToon.bat`按照提示输入Github账号密码, 等待下载和编译完成, 这可能需要5到10小时
- 完成后, 工程将自动给打开

#### 可能遇到的问题



### 检查项目

启动项目后, 请耐心等待Shader编译完成, 随后你应该看到类似以下界面:

![image-20221212014623216](Home.assets/image-20221212014623216.png)

在`Content\MooaToon\Maps`目录可以找到所有示例关卡:

![image-20221212015220026](Home.assets/image-20221212015220026.png)

## - 开发者用户

如何从源码编译引擎: https://docs.unrealengine.com/5.1/zh-CN/building-unreal-engine-from-source/

前往: https://github.com/Jason-Ma-0012/MooaToon-Engine

拉取`5.1`分支以编译引擎, 拉取`5.1_MooaToonProject`分支以启动项目, Enjoy it.

## (可选)安装Ultra Dynamic Sky

类似`L_TimeOfDay_Require_UltraDynamicSky`的关卡需要您自行购买并安装`Ultra Dynamic Sky`插件:

- 购买:https://www.unrealengine.com/marketplace/zh-CN/product/ultra-dynamic-sky
- 在Epic启动器的保管库中, 将`Ultra Dynamic Sky`安装到`MooaToon-Project`![image-20221212015537921](Home.assets/image-20221212015537921.png)
- 重启UE5
- 再次打开`L_TimeOfDay_Require_UltraDynamicSky`, 你应该能够看到:![image-20221212015845771](Home.assets/image-20221212015845771.png)
- 你可以Play以查看动态天气效果:![image-20221212020046200](Home.assets/image-20221212020046200.png)
- 你可以使用快捷键`G`预览Play显示设置
- 有关`Ultra Dynamic Sky`的用法可以在其购买页面找到

## Tips

- 官方 5.1 BUG: 有时角色RT阴影消失, Play或隐藏/显示角色后OK

- 官方 5.1 BUG: TSR和`Ultra Dynamic Sky`同时开会crash

- 官方 5.1 BUG: RT阴影获得的ShadingModelID永远是DefaultLit, 这意味着如Subsurface Transmission之类的效果不生效

- 官方 5.1 BUG: 材质预览场景地板在开启RT Skylight时是黑的

- 官方 5.1 BUG: OIT会导致半透明Add混合失效

- 官方BUG: 调整Layer材质相当容易Crash, 使用时记得经常保存

- 请复制而不是更改MooaToon资源, 否则可能会因为更新而丢失改动

  
