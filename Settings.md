在使用SD Maid前，首先要明白，清理的目的不是删除最多的文件，而是删除正确的文件，比如缓存、日志、广告分析文件等等。这里特别说下[缓存](https://github.com/d4rken/sdmaid-public/wiki/AppCleaner#why-delete-cache)，缓存并不是一件坏事。从缓存加载文件，而不是重新下载或生成它们，可以加快加载速度和节省设备资源（电量、CPU、流量）。简单地删除所有缓存显然不是个好主意，SD Maid考虑到了这点，可以只清理过期的缓存文件。

SD Maid默认的设置非常安全，但过于保守，你还需要做一些调整，按照图片设置就行。重要的设置或者wiki没提到的地方我会特别说明。如果你有疑问，别问，请查阅官方的[wiki](https://github.com/d4rken/sdmaid-public/wiki)，非常详细，本文的大部分内容都是基于官方的[wiki](https://github.com/d4rken/sdmaid-public/wiki)。
# 设置
## 1. 常规设置
![General settings](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/General%20settings.PNG)
### 高级设置
多线程设置不要乱改，保持**默认**就行。
![Advanced settings](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/Advanced%20settings.PNG)
## 2. 文件管理器
![Explorer](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/Explorer.PNG)
## 3. 应用管理
![AppControl](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/AppControl.PNG)
## 4. 卸载残留
![CorpseFinder](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/CorpseFinder.PNG)
## 5. 系统清理
SD Maid的一个特色就是系统清理的用户规则，你可以添加用户规则来弥补SD Maid对国内App覆盖不全的缺点。
### 过滤筛选管理器
Windows 垃圾文件，如果手机经常连接到Windows系统，可以勾上。

macOS 废纸篓文件，如果手机经常连接到macOS系统，可以勾上。

Linux 废件箱文件，如果手机经常连接到Linux系统，可以勾上。

LOST.DIR，如果手机使用了外置存储（tf卡等），可以勾上。
![SystemCleaner_Generic](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/SystemCleaner_Generic.PNG)
存储空间隔离用户，不用勾选/Download/leakcanary-\*和/sdcard/bugreports/\*
![SystemCleaner_Specific](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/SystemCleaner_Specific.PNG)
## 6. 应用清理
最小缓存期限的设置是SD Maid的另一个特色，你可以通过设置它来清理过期（超过最小缓存期限）的文件。
![AppCleaner](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/AppCleaner.PNG)
### 过滤筛选管理器
回收站，只对一加手机有效，会删除图库的最近删除。
![AppCleaner_Generic](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/AppCleaner_Generic.PNG)
![AppCleaner_Specific](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/AppCleaner_Specific.PNG)
## 7. 重复文件
![Duplicates](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/Duplicates.PNG)
## 8. 存储分析
![Storage analyzer](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/Storage%20analyzer.PNG)
## 9. 数据库
![Databases](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/Databases.PNG)
## 10. 计划任务
![Scheduler](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/Scheduler.PNG)
## 11. 快速开始
![QuickAccess](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/QuickAccess.PNG)