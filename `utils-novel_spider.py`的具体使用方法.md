因为本项目的小说内容均从番茄小说网获取，所以你需要先用浏览器打开番茄小说网并登录，然后按F12打开检查，然后按下图所示操作复制自己的`cookie`和`User-Agent`信息，然后粘贴到`utils/novel_spider.py`中的`headers`变量中
![](https://github.com/LUORANCHENG/novel2video/assets/80999506/1bbeedb8-a9ef-4b4c-a2d2-16a8da9c226a)

然后接下来获取你想爬取小说的ID：在番茄网中打开你想要爬取的小说的目录页，把网址栏里面的小说ID复制下来
![](https://github.com/LUORANCHENG/novel2video/assets/80999506/a044c128-ff7d-4e4b-8a38-f5df80e44f7e)

接下来运行`utils/novel_spider.py`，填入你想要爬取小说的ID，起始章节，结束章节就可以正常爬取内容，爬取到的内容保存在`素材/小说原文`中