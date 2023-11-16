# 常见问题解答 - FAQ

### 🙋 1. windows怎么ctrl+c无法终止程序
> windows请使用ctel+break终止程序，当然还是建议在类unix平台安装使用
### 🙋 2. 怎么安装python？怎么安装pip？ 
> 自行百度，找一个靠谱的且不要那么久远的教程开始你的环境安装
### 🙋 3. 能不能提供环境测试一下？
> 如果只是想漏洞复现，推荐使用[vulhub](https://github.com/vulhub/vulhub) 
### 🙋 4. 我可以增加poc吗，怎么做？
> 可以！
> 1. 在SBSCAN/scanners/cve_scanners/ 目录下增加你的poc, 实现check函数，函数接收两个参数url, proxy
> 2. 在SBSCAN/config/cve.json文件中按照格式增加cve配置
> 你增加的脚本会在以后的扫描中生效，不管新增脚本检测的漏洞是属于spring还是其他产品都会生效；最终你甚至可以定制出一个你的漏洞扫描器；
### 🙋 5. 我想增加我发现的一些敏感路径进行扫描
> 可以！
> 1. 如果敏感路径是通用的你可以提交PR
> 2. 如果你想临时为一个项目增加一些扫描路径，在SBSCAN/config/path.json按照格式增加即可 ("path":"页面关键词" ，页面关键词可以为空，则只要检测到路径存在即返回)