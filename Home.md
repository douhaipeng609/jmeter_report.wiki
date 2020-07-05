**可将jmeter生成的html报告，通过FastAPI 的生成接口服务访问**
1. 通过__init__方法中html_structure ，完成copy到指定文件目录，通过改写BeautifulSoup库改写 html中的静态文件链接
2.运行main文件打开接口服务
3.访问接口地址即可访问jmeter报告
