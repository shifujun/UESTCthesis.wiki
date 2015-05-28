模板的Wiki已基本完成。通常使用LaTeX编写论文不可能拿来就立即使用。模板的Wiki内容并不是非常多，强烈建议用户至少读完全部的必读内容再使用模板。如果有哪些内容是看不懂的，可以新建issue说明。

Wiki的编辑权限已开放。我非常欢迎大家帮我编辑Wiki，包括改动我写的Wiki，帮我修改一些描述不清或者啰嗦的地方。如果我将您的编辑改动回来了，也希望您能谅解，我一定是想强调什么内容才会这样做的。

如果您新建了Wiki，请将其添加到下方的目录。

模板还需要面向留学生同学编写英文的Wiki。如果您英语比较好，欢迎联系我。

===============================================================
**非常重要，紧急公告：**
有关Miktex无法更新上一次群公告已经说明，属于大陆网络环境问题，与模板无关。

最近几天又发现了一个问题，那就是中文TeX非常、非常重要的一个宏包ctex，在5月25日更新了，不知道这玩意儿更新了什么鬼，总之结果是模板目前与最新版的ctex宏包不兼容。具体现象是编译的时候提示不认识以下命令：\CTEX@fs@sfour

如果没有更新ctex宏包的，请不要手贱更新。但如果你更新了，或者新安装的用户，请看以下解决办法：

所以如果你Miktex不能下载所需宏包，或者手贱升级了ctex，考虑到现在大家都在忙论文，还是给出一个暴力而直接的解决办法。步骤如下：

1、完全卸载当前本机安装的CTEX或者Miktex。

2、下载TexLive 2014，以下是主要镜像地址

http://mirrors.stuhome.net/CTAN/systems/texlive/Images/texlive2014.iso

http://mirrors.ustc.edu.cn/CTAN/systems/texlive/Images/texlive2014.iso

http://fs.fudan.edu.cn/mirror/CTAN/systems/texlive/Images/texlive2014.iso

3、安装TexLive2014，高能预警，这玩意儿很大3.5GB左右，包括所有可能的宏包。

4、compile.bat需要修改一下，记事本打开这个文件，搜索并替换，把 .\ 替换成 (空格)，TexLive里的latex有点傲娇，不认识 .\ 。

5 、然后就可以啦~
========================================================================


# 必读内容
1. [TeX环境安装](https://github.com/shifujun/UESTCthesis/wiki/TeX%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85)
2. [模板使用入门](https://github.com/shifujun/UESTCthesis/wiki/%E6%A8%A1%E6%9D%BF%E4%BD%BF%E7%94%A8%E5%85%A5%E9%97%A8)
3. [插入图片](https://github.com/shifujun/UESTCthesis/wiki/%E6%8F%92%E5%85%A5%E5%9B%BE%E7%89%87)
4. [插入表格](https://github.com/shifujun/UESTCthesis/wiki/%E6%8F%92%E5%85%A5%E8%A1%A8%E6%A0%BC)
5. [插入数学式](https://github.com/shifujun/UESTCthesis/wiki/%E6%8F%92%E5%85%A5%E6%95%B0%E5%AD%A6%E5%BC%8F)
6. [插入符号](https://github.com/shifujun/UESTCthesis/wiki/%E6%8F%92%E5%85%A5%E7%AC%A6%E5%8F%B7)
7.  [使用枚举环境](https://github.com/shifujun/UESTCthesis/wiki/%E4%BD%BF%E7%94%A8%E6%9E%9A%E4%B8%BE%E7%8E%AF%E5%A2%83)
8. [插入脚注](https://github.com/shifujun/UESTCthesis/wiki/%E6%8F%92%E5%85%A5%E8%84%9A%E6%B3%A8)
9. [录入参考文献和研究成果](https://github.com/shifujun/UESTCthesis/wiki/%E5%BD%95%E5%85%A5%E5%8F%82%E8%80%83%E6%96%87%E7%8C%AE%E5%92%8C%E7%A0%94%E7%A9%B6%E6%88%90%E6%9E%9C)
10. [编辑摘要、致谢、附录和外文资料](https://github.com/shifujun/UESTCthesis/wiki/%E7%BC%96%E8%BE%91%E6%91%98%E8%A6%81%E3%80%81%E8%87%B4%E8%B0%A2%E3%80%81%E9%99%84%E5%BD%95%E5%92%8C%E5%A4%96%E6%96%87%E8%B5%84%E6%96%99)
11. [添加封面并准备提交电子档](https://github.com/shifujun/UESTCthesis/wiki/%E6%B7%BB%E5%8A%A0%E5%B0%81%E9%9D%A2%E5%B9%B6%E5%87%86%E5%A4%87%E6%8F%90%E4%BA%A4%E7%94%B5%E5%AD%90%E6%A1%A3)

# 可选功能
1. [图表目录](https://github.com/shifujun/UESTCthesis/wiki/%E5%9B%BE%E8%A1%A8%E7%9B%AE%E5%BD%95)
2. [加入个人简历](https://github.com/shifujun/UESTCthesis/wiki/%E5%8A%A0%E5%85%A5%E4%B8%AA%E4%BA%BA%E7%AE%80%E5%8E%86)
3. [使用主要符号表和缩略词表](https://github.com/shifujun/UESTCthesis/wiki/%E4%BD%BF%E7%94%A8%E4%B8%BB%E8%A6%81%E7%AC%A6%E5%8F%B7%E8%A1%A8%E5%92%8C%E7%BC%A9%E7%95%A5%E8%AF%8D%E8%A1%A8)
4. [使用定理环境等](https://github.com/shifujun/UESTCthesis/wiki/%E4%BD%BF%E7%94%A8%E5%AE%9A%E7%90%86%E7%8E%AF%E5%A2%83%E7%AD%89)
5. [排版源代码](https://github.com/shifujun/UESTCthesis/wiki/%E6%8E%92%E7%89%88%E6%BA%90%E4%BB%A3%E7%A0%81)
6. [english option for international students](https://github.com/shifujun/UESTCthesis/wiki/english-option-for-international-students)

# 常见问题
* [为什么用记事本编辑cls文件后无法编译？](https://github.com/shifujun/UESTCthesis/wiki/%E4%B8%BA%E4%BB%80%E4%B9%88%E7%94%A8%E8%AE%B0%E4%BA%8B%E6%9C%AC%E7%BC%96%E8%BE%91cls%E6%96%87%E4%BB%B6%E5%90%8E%E6%97%A0%E6%B3%95%E7%BC%96%E8%AF%91%EF%BC%9F)
* [为什么有些章最后多出一个空白页？](https://github.com/shifujun/UESTCthesis/wiki/%E4%B8%BA%E4%BB%80%E4%B9%88%E6%9C%89%E4%BA%9B%E7%AB%A0%E6%9C%80%E5%90%8E%E5%A4%9A%E5%87%BA%E4%B8%80%E4%B8%AA%E7%A9%BA%E7%99%BD%E9%A1%B5%EF%BC%9F)
* [为什么正文之前存在空白页，页码不连续？](https://github.com/shifujun/UESTCthesis/wiki/%E4%B8%BA%E4%BB%80%E4%B9%88%E6%AD%A3%E6%96%87%E4%B9%8B%E5%89%8D%E5%AD%98%E5%9C%A8%E7%A9%BA%E7%99%BD%E9%A1%B5%EF%BC%8C%E9%A1%B5%E7%A0%81%E4%B8%8D%E8%BF%9E%E7%BB%AD%EF%BC%9F)
* [为什么有些行超出其他行右边很多才换行？](https://github.com/shifujun/UESTCthesis/wiki/%E4%B8%BA%E4%BB%80%E4%B9%88%E6%9C%89%E4%BA%9B%E8%A1%8C%E8%B6%85%E5%87%BA%E5%85%B6%E4%BB%96%E8%A1%8C%E5%8F%B3%E8%BE%B9%E5%BE%88%E5%A4%9A%E6%89%8D%E6%8D%A2%E8%A1%8C%EF%BC%9F)
* [如何缩减较大的空白？](https://github.com/shifujun/UESTCthesis/wiki/%E5%A6%82%E4%BD%95%E7%BC%A9%E5%87%8F%E8%BE%83%E5%A4%A7%E7%9A%84%E7%A9%BA%E7%99%BD%EF%BC%9F)
* [想要使用无衬线大写粗斜体怎么办？](https://github.com/shifujun/UESTCthesis/wiki/%E6%83%B3%E8%A6%81%E4%BD%BF%E7%94%A8%E6%97%A0%E8%A1%AC%E7%BA%BF%E5%A4%A7%E5%86%99%E7%B2%97%E6%96%9C%E4%BD%93%E6%80%8E%E4%B9%88%E5%8A%9E%EF%BC%9F)