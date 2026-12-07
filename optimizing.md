# 卡顿及闪退修复
## 安装DXVK
DXVK将DirectX 9指令动态地转换成Vulkan指令，提高渲染效率并降低崩溃几率  
需要安装Microsoft Visual C++运行库作为前置，可以在[图吧工具箱](https://www.tbtool.cn/)的DirectX修复工具中安装  
[DVXK仓库地址](https://github.com/doitsujin/dxvk)  
获取最新的release压缩包文件，解压后把`x32`文件夹中的`d3d9.dll`重命名为`dxvk_d3d9.dll`，替换游戏根目录下`bin`文件夹中的同名文件，并复制`dxgi.dll`到游戏根目录  
至此DXVK安装完成（需要额外设置启动项才能生效）
## 安装并配置L4N
L4N优化程序的内存使用策略，降低崩溃几率  
订阅[NekoShaders & L4N](https://steamcommunity.com/sharedfiles/filedetails/?id=3558049615)，启动游戏并下载  
提取`3558049615.vpk`并改后缀为`zip`，解压并覆盖该文件夹内所有文件到游戏根目录  
至此L4N安装完成，下面配置L4N  
用编辑器打开`left4dead2\neko\config_template.vdf`文件，修改`index_buffer_size`字段为`65535`或`131072`  
将此文件名由`config_template.vdf`改为`config.vdf`  
## 启动项
属性→启动选项中输入如下启动参数：  
```
-heapsize 2097152 -processheap -high -tickrate 60 -novid -vulkan
```