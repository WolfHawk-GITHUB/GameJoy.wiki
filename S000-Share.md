### Markdown 教程

```
Markdown 是一种轻量级标记语言，它允许人们使用易读易写的纯文本格式编写文档。
Markdown 语言在 2004 由约翰·格鲁伯（英语：John Gruber）创建。
Markdown 编写的文档可以导出 HTML 、Word、图像、PDF、Epub 等多种格式的文档。
Markdown 编写的文档后缀为 .md, .markdown。
```



### Markdown 应用

```
Markdown 能被使用来撰写电子书，如：Gitbook。
当前许多网站都广泛使用 Markdown 来撰写帮助文档或是用于论坛上发表消息。例如：GitHub、简书、reddit、Diaspora、Stack Exchange、OpenStreetMap 、SourceForge等。
```



### 使用 Markdown 的优点

```
专注你的文字内容而不是排版样式。
轻松的导出 HTML、PDF 和本身的 .md 文件。
纯文本内容，兼容所有的文本编辑器与文字处理软件。
可读，直观。是个适合所有人的写作语言。
```

### 编辑器

```
本教程将使用 Typora 编辑器来讲解 Markdown 的语法，Typora 支持 MacOS 、Windows、Linux 平台，且包含多种主题，编辑后直接渲染出效果。
支持导出HTML、PDF、Word、图片等多种类型文件。
Typora 官网：https://typora.io/

在 Mac OS X 上，建议你用Mou 。 Mou ：是款免费且十分好用的 Markdown 编辑器，它支持实时预览，既左边是你编辑的 Markdown ，右边会实时的生成预览效果。
在Windows上，建议你用MarkdownPad。MarkdownPad：的效果和Mou 一样甚至比它更强大，但是是收费的。
PS.如果你不追求实时预览效果的话，其实用记事本编写MarkDown也是一个不错的选择，另外在各大编译器中也有对应的MarkDwon编辑插件，如用在IntelliJ IDEA中MultiMarkDwon插件。
```

### 有用的书籍

```
《了不起的Markdown》
https://www.runoob.com/markdown/md-block.html
```

[TOC]

# 标题1

## 标题2

# 标题1

## 标题2

> 一层区块
>
> > 二层区块
> >
> > > 三层区块

这句话很**粗体**
这句话很_斜体_
不同的客户端支持的`render`不同，支持的`语法`也些不同

## 无序列表

* 列表1
  * 列表1.1
    * 列表1.2
      * 列表1.2.3
* 列表2

## 有序列表 回车后可自动增加

1. 有序列表1
2. 有序列表2
3. 有序列表3

### 代码区域

```
public void static void main(String...args)
{
    System.out.println("Hello,Git!");
}
var i = 3;
printf(i);
```

------

## 链接

* [Google](https://www.google.com.hk/)

## 图片

* ![](C:\Users\USER\iCloudDrive\优盘工作\999.个人知识体系\技术管理思考\提升认知图\达克效应图.png)
* 免费图床
  * [imgur](https://imgur.com/) 免费上传 自动生成图片地址

### 扩展语法 可能需要额外支持等

------

## 删除线

这是~~删除线~~

## 表格

| 名字   | 工种 | 特征   |
| ------ | ---- | ------ |
| landon | 后端 | 80后   |
| tracy  | 前端 | 老司机 |

## 任务列表

*  未完成任务
*  已完成任务

## 其他

\转义
HTML换行
下一行 Lazy回车换行(2space)

## 编辑器

* MarkdownPad 2(win)
* MacDown(mac)
* Typora(通用 所见即所得)

## 其他复杂的包括公式等暂不讲解
