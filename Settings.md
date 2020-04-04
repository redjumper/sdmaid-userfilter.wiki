在使用SD Maid前，首先要明白[一点](https://github.com/d4rken/sdmaid-public/wiki/AppCleaner#why-delete-cache)，缓存并不是一个坏事，从缓存加载文件而不用重新下载或生成文件，能提升性能和节省资源（电量、CPU、流量）。然后就是设置，官方的[wiki](https://github.com/d4rken/sdmaid-public/wiki)非常详细，如果你不想看官方的[wiki](https://github.com/d4rken/sdmaid-public/wiki)，那么照下文设置就行。如果你有疑问，别问，问就是看[wiki](https://github.com/d4rken/sdmaid-public/wiki)。

# 设置
## 1. 常规设置
![General settings](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/General%20settings.PNG)
### 高级设置
多线程设置不要乱改，保持默认就行。
![Advanced settings](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/Advanced%20settings.PNG)
## 2. 文件管理器
![Explorer](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/Explorer.PNG)
## 3. 应用管理
![AppControl](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/AppControl.PNG)
## 4. 卸载残留
![CorpseFinder](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/CorpseFinder.PNG)
## 5. 系统清理
系统清理的用户规则是SD Maid的一大精华。
### 过滤筛选管理器
Windows 垃圾文件，如果手机经常连接到Windows系统，可以勾上。

macOS 废纸篓文件，如果手机经常连接到macOS系统，可以勾上。

Linux 废件箱文件，如果手机经常连接到Linux系统，可以勾上。

LOST.DIR，如果手机使用了外置存储（tf卡等），可以勾上。
![SystemCleaner_Generic](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/SystemCleaner_Generic.PNG)
存储空间隔离用户，不用勾选/Download/leakcanary-\*和/sdcard/bugreports/\*
![SystemCleaner_Specific](https://raw.githubusercontent.com/wiki/redjumper/sdmaid-userfilter/SystemCleaner_Specific.PNG)
## 6. 应用清理
最小缓存期限的设置是SD Maid的另一精华，建议设置最小缓存期限为0以外的值，在应用清理时，会保留置最小缓存期限内的文件。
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