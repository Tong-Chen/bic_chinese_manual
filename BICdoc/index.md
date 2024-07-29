--- 
title: "BIC: Bioinformatics intelligent cloud-platform"
author: 
- "Chen Tong"
- "New address: https://www.bic.ac.cn/BIC/"
- "New address (ImageGP): https://www.bic.ac.cn/ImageGP/"
- "Old address (ImageGP): http://www.ehbio.com/ImageGP/"
- "chent@nrc.ac.cn"
date: "2024-07-29"
documentclass: article
site: bookdown::bookdown_site
---





# Overview of BIC {-}

Data visualization plays crucial roles in illustrating results and sharing knowledge among researchers. Though many types of visualization tools are widely used, most of which require enough coding experiences or designed for specialized usages. Here, we present ImageGP, a generalized visualization platform which has been running for nearly 4 years and serving 222,643 visits from all over the world. ImageGP supports generalized plots like lines, bars, scatters, boxes, sets, heatmaps and histograms with up to 40 parameters to meet versatile requirements. ImageGP also contains specialized plots like volcano plot, functional enrichment plot, ChIP-binding profiles and single-cell marker-genes plot for more quickly usages. Each tool of ImageGP contains 1 to 6 demos showing input data formats and parameter combinations. ImageGP is specially optimized for commonly used data matrix formats as inputs and could generate publish-ready plots in multiple formats like PDF, PPTX by just two-clicks. 

Input data would be first format checked and required information would be filled in drop-down menu for selection to avoid typo errors. Pasting data tables larger than 1 Mb to text-area of web pages normally would freeze the web browsers. Then the file uploading and management module is developed and uploaded files could be selected and part of contents could be previewed when plotting. The R codes used to generate each plot could be downloaded for reproducible research. Professional users could also tailor the codes for in-depth customization. ImageGP supports data visualization for wet-lab experiment results as well as various types of omics results like scRNA-seq, metagenome, RNA-seq, metabolome with a broad range of users. 

ImageGP is freely accessible at https://www.bic.ac.cn/ImageGP/ or <https://www.bic.ac.cn/BIC/#/>. R package with all codes, documentations and demo files are also available in the GitHub repository (https://github.com/Tong-Chen/ImageGP).

**How to cite?**

ImagGP has served 406,076 individual visits since year 2017 (https://www.revolvermaps.com/livestats/5nn5d3nw217/ ). Searching  www.ehbio.com/ImageGP (old version web sites) in Google Scholar shows that ImageGP has been cited by 160 academic articles in biology fields, including 108 citations since 2020.

<img src="image/BIC_access.png" width="100%" style="display: block; margin: auto;" />

[ImageGP: An easy-to-use data visualization web server for scientific researchers. iMeta 1: e5.](https://doi.org/10.1002/imt2.5)

Download citation in [RIS](http://www.ehbio.com/ImageGP/ImageGP.ris) format. 

<div class="figure" style="text-align: center">
<img src="image/imageGP_iMETA.png" alt="Published in iMETA." width="100%" />
<p class="caption">(\#fig:unnamed-chunk-2)Published in iMETA.</p>
</div>




(ref:heatmaptuiwen) 点击理解图形解读 1. [这个热图上面的树是根据系统发育关系画的吗？](https://mp.weixin.qq.com/s/jDpw7LAJILHi73AwPpBxOQ) 2. [图形解读系列 | 给你5个示例，你能看懂常用热图使用吗？](https://mp.weixin.qq.com/s/ykp1q7CiyTL2PCK5PuNyzw)

(ref:pcatuiwen) 点击理解图形解读 1. [一文读懂PCA分析 （原理、算法、解释和可视化）](https://mp.weixin.qq.com/s/hDj8_72dBHGRhjZfD9H6Ww) 2. [一文学会PCA/PCoA相关统计检验(PERMANOVA)和可视化](一文学会PCA/PCoA相关统计检验(PERMANOVA)和可视化)





<!--chapter:end:index.Rmd-->

# BIC (Bioinfo Intelligent Cloud) (also known as ImageGP) {#BIC_intro}

在线平台BIC 是 [ImageGP](http://www.ehbio.com/ImageGP)的重构升级版，重构于2020年初。该平台采用配置文件快速部署工具、生成结果或结果报告。其绘图和分析基于 R 语言(ImageGP 包, 在早期ImageGP脚本的基础上重新进行了封装， [GitHub](https://github.com/Tong-Chen/ImageGP), [Gitee](https://gitee.com/ct5869/ImageGP))、Python 语言。

左侧导航目前包括：1. Professional plots in seconds; 2. Data transform and extraction; 3. Bioinformatics analysis; 4. Phylogenetic tree view; 5. Text and Video tutorial; 6. Bioinformatics resource

<img src="image/left_navagation.png" width="100%" style="display: block; margin: auto;" />

## 功能部分 {#functionList}

### Professional plots in seconds

目前支持 16 种基本图形，包括热图、箱线图、富集分析泡泡图、柱状图、火山图、PcOA 分析、Venn 图、直方图、线图等。每种图根据复杂度不同，有数目不一的可调节参数，可组合出很多复合图形。

<img src="image/professional_plots_in_seconds.png" width="100%" style="display: block; margin: auto;" />

### Data transform and extraction

常见数据格式转换，如宽矩阵转长矩阵、长矩阵转宽矩阵、合并矩阵、矩阵膨胀等功能。

<img src="image/Data_transform_and_extraction.png" width="100%" style="display: block; margin: auto;" />


### Bioinformatics analysis

生物信息分析部分包括常见的分析工具如 WGCNA共表达网络分析、LEfSe 特征物种鉴定、Limma 差异基因/物种分析、多序列比对、FASTA 处理、RNA 翻译、正则匹配和空间关系等工具，更多工具也在不断完善中。

<img src="image/bioinformatics_tools.png" width="100%" style="display: block; margin: auto;" />



### Phylogenetic tree view

这是最近尝试的基于 D3.js 的交互式图系列，目前只有进化树展示和多序列比对展示，后面会陆续更新更多交互式图。

<img src="image/phylogenetics_tree.png" width="100%" style="display: block; margin: auto;" />


### Text and Video tutorial

这里包括网站使用帮助、视频教程等内容，正在陆续更新中。

### Bioinformatics resource

这里包括常用教程、经典书籍、网址导航等内容，正在陆续更新中。


## 每个工具基本介绍

以热图为例，介绍下各个工具页面的组成部分。

第一部分是轮播图，展现每个工具能产生的代表性图、示例数据和参数；给定符合格式的数据、设置指定的参数，即可获得右侧的可视化结果。

第二部分是引用信息。`BIC` 目前还是 `Beta` 版，尚未发表，其前身 ImageGP 已发表到 iMeta (<https://doi.org/10.1002/imt2.5>) 杂志，使用后请引用，支持工具的进一步发展。

第三部分是 Demo 按钮。通常 Demo 按钮的数目和顺序是跟轮播图一致的，点击 Demo 按钮后，会填入相应的数据、选择相应的参数，直接点击提交就可以获得可视化结果。

<img src="image/lunbo_citation_demo.png" width="100%" style="display: block; margin: auto;" />


第四部分是 Input data参数。支持直接粘贴矩阵到对应的文本框 （不需要注册）或先注册后上传文件再选择已上传的文件 （适合数据比较大，直接粘贴进来会把浏览器卡住的情形；或者多个工具都会用到的数据，上传一次多次使用）。


<img src="image/Paste_input_data.png" width="46%" style="display: block; margin: auto;" /><img src="image/use_already_uploaded_file.png" width="46%" style="display: block; margin: auto;" />


第五部分是 更多参数如 Cluster parameters, Data preprocess, Layout等。每个手风琴里面有更多参数可以设置，如果该手风琴里面有必选参数，通常是打开的；如果没有必选参数，默认是收起的。工具为了灵活性供更多人使用，参数比较多，但不是每次分析都会用到这么多参数，常用的只有少部分。




第六部分是 Submit，提交。等待出结果。

第七部分是结果显示，PNG 图，PDF 图，绘图脚本，其它辅助数据。单纯可视化的工具显示简单，分析的工具显示复杂。

<img src="image/heatmap_demo_result.png" width="100%" style="display: block; margin: auto;" />


## 参数的控制

1. 参数前面如果有一个红色的星号 (*)表示是必选或必填参数。如果必选或必填参数为空，则不能提交；或提交时也会弹出信息，不允许提交。

2. 参数后面都有一个符号 (i)，鼠标放上去后会悬浮显示这个参数的解释。这是了解这个参数的关键信息。

3. 凡是有改动的参数，都会添加黄色背景以示区别。比如点击 Demo后，会看的一些参数飘黄了，不要害怕，只是提示你 Demo 对这些参数做了修改。


<img src="image/parameter_required_tooltips.png" width="100%" style="display: block; margin: auto;" />

4. 参数的智能控制：
   1. 点击`Check data`之前，所有下方参数都不可用。需要先确保数据格式无误、`Check data` 通过后，才可以选择更多参数。
   2. 点击`Check data`后，也会存在部分参数不可用的情况。这是因为参数之间存在着级联控制。如热图聚类，如果没有选要做聚类、则聚类方法、距离计算方法不可选，选了也没用。看到一个参数不可用，如果不知道是做啥的或用不到，就可以大胆的忽略。如果想用，却发现用不了，就要找下其相关参数有没有设置。
   3. 部分参数为下拉，主要是选择数据矩阵中的列名字、列的内容时会用到。这样一来可以避免输入错误，二来也给了一个提示这个参数应该提供什么信息。
   4. 颜色参数之间存在互斥。选择颜色集合和自定义取色两个只有一个处于可选状态，清空一个选项，另一个选项即可用。
   
## 关于智能参数

1. 颜色参数互斥

颜色设置时有2种方式，完全自主设定颜色和选择预设的参考集合。如果选择了一个，另一个就处于禁止状态，除非情况选择。反之亦然。

<img src="image/color_set_mutate.png" width="100%" style="display: block; margin: auto;" />

2. 参数依赖

以聚类为例，如果不对热图进行聚类，那么聚类算法、聚类距离计算方法都是不可选的，因为选了也没用。如果做聚类，则聚类算法和相应的距离计算方法则可选。碰到这样的情况，如果看到一个参数不可选，向上追溯，其是否依赖于上面某个参数的控制。

<img src="image/cluster_parameter_mutate.png" width="100%" style="display: block; margin: auto;" />

3. 宽矩阵部分参数禁用

部分工具支持宽矩阵输入，在输入了宽矩阵后，系统会自动转为长矩阵，生成新的列名字，所以这里就不需要用户自己选择列名字的用途了，如`X-axis variable`, `Color variable`就变成不可选的了。这时你就不用管，不可选岂不更省事，直接提交先看看结果，如有需要，再做其它美化。

<img src="image/wide_parameter_mutate.png" width="100%" style="display: block; margin: auto;" />

## 如何设置颜色

一般在`Layout and colors`里面会有颜色设置。颜色设置时有2种方式，完全自主设定颜色和选择预设的参考集合。**如果选择了一个，另一个就处于禁止状态，除非清空选择。反之亦然。**

下图展示了如何清空颜色：

<img src="image/clear_color.png" width="100%" style="display: block; margin: auto;" />

颜色集合增加了 ggsci 里面的配色，也包括传统配色。鼠标放在每个颜色块上会显示颜色的 16 进制代码，也可以复制这个代码，组合自定义颜色集合。

<img src="image/color_set.png" width="100%" style="display: block; margin: auto;" />

完整颜色集合见下面 2 张图。

<img src="image/ggsci1_colorset.png" width="100%" style="display: block; margin: auto;" />

<img src="image/ggsci2_colorset.png" width="100%" style="display: block; margin: auto;" />


完全自主设定颜色时可以从颜色盘自主选择，也可以输入16进制颜色代码，也可以输入 RGB 颜色编码，同时支持设置透明度。

<img src="image/colorpickler.png" width="100%" style="display: block; margin: auto;" />

颜色的个数可以不与映射变量的数目一致，系统会自动计算出合适数目的颜色。

### 存储自定义颜色

用户可以把自己选择的颜色集合存储在自己浏览器本地(鼠标滑过颜色名字可以显示具体代表哪些颜色和色号, 点击一下就可以填入)，供同一个工具的多套数据使用或者在不同工具之间共享颜色集合的使用，统一多张图一致的配色。

<img src="image/save_self_defined_color.png" width="100%" style="display: block; margin: auto;" />

拾色器可以用 QQ 截图工具，具体见[如何保证文章中同一组样品在不同子图颜色一致？](https://mp.weixin.qq.com/s/76fodQ0Wg3xLm403wcghUw)。


## 关于参数里面的各种Variable

绘图工具中的必选参数大部分都是各种`variable`，它们对应数据到图形的映射，如

* `X-axis` variable 表示用哪一列的数据做横轴。
* `Y-axis variable`表示用哪一列数据做纵轴。 
* `Color variable`表示用哪一列数据做颜色映射。
* `Point size variable`表示用哪一列数据做点的大小映射。
* `Point shape variable`表示用哪一列数据做点的形状映射。

`variable order`则是用来调整顺序的，顺带还能做数据筛选，具体见视频演示。


   
## 数据格式效验

数据格式效验主要包括几个内容：

1. 数据矩阵的列分割符是否为单个`TAB`键。
2. 数据矩阵的每一行列数是否相等。这也是常见问题。
3. 矩阵的列名字是否有特殊字符。
3. 两个数据矩阵的信息是否匹配。
4. 宽矩阵是否第一列有无重复值、除了第一行和第一列其它元素是否都为数字。

<img src="image/error_info1.png" width="100%" style="display: block; margin: auto;" />

检测不通过的都会给出提示，弹出提示不要惊慌。请仔细阅读提示信息，改正数据后再提交。如果描述不清楚，请到群里提问。

> Error: The column delimiter of XXXX should be one <em>TAB</em>. <br/><br/>错误：XXXX中的数据列分隔符应该是<em>TAB</em>。

> XXXX 代表某个输入框

如果文件的列分隔符不是TAB键，则会弹出这个提示。

> Error: <em>No</em> duplicate names are allowed in the <em>first</em> column of the data in <em>XXXX</em>. <br/><br/>错误：<em>XXXX</em>中的数据第一列不允许有重复值。'

数据的第一列不允许有重复值。对于宽矩阵会有这个限制。

> Error: For data in <em>XXXX/em>, column names should not contain characters other than <em>Numbers</em>, <em>Letters</em>, or <em>Underscores</em> (_), Numbers should not present as the first character of column names, and column name not be repeated' <br/><br/>错误：<em> XXXX </em>中的数据列名不能有数字，字母或下划线以外的字符，不能以数字开头，且不能重复。

这是一个常见问题，列名字通常用来索引列的信息。为了避免后面程序出错，这里要求严格了一些。

> Error: All value in <em>XXXX</em> should be <em>numbers</em> except for the first row and the first column when <em>Matrix format</em> is <em>Wide</em>. Column <em>{self.column_name}</em> contains non-numerical values. <br/><br/>错误：类型错误，当<em>Matrix format</em>是 <em>Wide</em>时，<em>XXXX</em>中的数据除第一行第一列外都是数值
类型，列<em>{self.column_name}</em>包含非数字信息。

提前判断数据中是否有非数值信息。

> Error: Line <em>{self.line_index}</em> of your data in <em>{self.argument}</em> does not contain the same number of contents as the other lines (header line is the first line). <br/><br/>错误：<em>{self.argument}</em>中的数据的第 {self.line_index} 行的列数与其他行不同
 (标题行记为第一行)。

判断矩阵中某一行是不是有缺失的列或者列的分隔符不对。

> Error: These rows in the data matrix in {self.argument}</font></em> contain illegal characters like <em><font color="red"> {illegal_character}</font></em>: \n Please check these rows: {self.illegal_row}

> 错误: 输入框<em><font color="green">{self.argument}</font></em> 中的数据存在来自 Excel 的非法字符如 <em><font color="red"> {illegal_character}</font></em>: \n 具体存在非法字符的行是： {self.illegal_row}

判断数据中是否有 Excel 引入的非法字符如`#NAME?`等.

<img src="image/check_excel_illegal.jpg" width="100%" style="display: block; margin: auto;" />


## 微信求助

加微信 shengxinbaodian 为好友，备注 ImageGP，加入 ImageGP 讨论群，更方便解决遇到的问题。

<!--chapter:end:00.Introduction.Rmd-->

# Boxplot 箱线图 {#boxplot}

## 无代码绘制基因表达箱线图 {#geneexprboxplot}

给定一个基因表达矩阵和样本分组信息，如何绘制样品整体表达箱线图、单个或多个基因表达箱线图。

* [ehbio.simplier.DESeq2.normalized.rlog.xls]("data/ehbio.simplier.DESeq2.normalized.rlog.xls")
* [sampleFile.txt]("data/sampleFile.txt")


```
##                id untrt_N61311 untrt_N052611 untrt_N080611 untrt_N061011
## 1 ENSG00000109906          5.3           5.2           5.1           6.0
## 2 ENSG00000112936          8.6           8.5           9.7           8.4
## 3 ENSG00000152583          7.0           7.4           7.2           7.2
## 4 ENSG00000096060          8.7           8.9           9.3           8.4
## 5 ENSG00000226715          9.0           7.4           4.7           4.9
## 6 ENSG00000002933          9.8           8.7           6.2           6.9
##   trt_N61311 trt_N052611 trt_N080611 trt_N061011
## 1        9.2         8.9         8.4         9.6
## 2       12.0        10.6        11.8        10.8
## 3       10.6        10.3        10.0        10.6
## 4       11.9        12.1        11.6        11.7
## 5        9.0         7.8         4.6         4.8
## 6       10.1         8.9         5.9         7.2
```


```
##              ID conditions individual    SV1
## 1  untrt_N61311      untrt     N61311 -0.101
## 2 untrt_N052611      untrt    N052611  0.018
## 3 untrt_N080611      untrt    N080611 -0.429
## 4 untrt_N061011      untrt    N061011  0.535
## 5    trt_N61311        trt     N61311 -0.125
## 6   trt_N052611        trt    N052611  0.036
```

### 获取示例数据 {#geneexprboxplotdata}

我们从中截取前面4行作为演示例子。

<img src="image/FirstForLinerlog.png" width="100%" style="display: block; margin: auto;" />

### 利用工具Wide to Long把表达矩阵转换为长表格 {#geneexprboxplotwidetolog}

把数据表粘贴到<http://www.ehbio.com/Cloud_Platform/front/#/analysis?page=b%27OA%3D%3D%27>的文本输入处，点击`Check data`，确认数据无误，点击`Submit`获得结果，下载下来，为文件[bd3ebbe9-935d-4629-82bd-6d134c2aa386.WideToLong.txt](data/bd3ebbe9-935d-4629-82bd-6d134c2aa386.WideToLong.txt)。

<img src="image/FirstForLinerlogWidetolong.png" width="100%" style="display: block; margin: auto;" />

转换后文件内容如下：

<img src="image/FirstForLinerlogWidetolongView.png" width="100%" style="display: block; margin: auto;" />

### 利用工具Merge Matrixes合并表达信息和样本表{#geneexprboxplotmergematrix}

把上一步获得的长矩阵和最开始的`sampleFile`粘贴到<http://www.ehbio.com/Cloud_Platform/front/#/analysis?page=b%27NQ%3D%3D%27>的2个文本域（顺序没有关系），点击`Check data`，确认数据无误；选择共有的列用于合并，如矩阵1的`variable`列（这个名字是上一步默认生成的，可以修改）和矩阵2的`Samp`列。图中标黄的为我们修改过的参数。

<img src="image/mergeLongSampleFIle.png" width="100%" style="display: block; margin: auto;" />

合并后获得文件 [40e4af19-206e-4f64-b21b-d0e78936fee1.matrix_combined.txt](data/40e4af19-206e-4f64-b21b-d0e78936fee1.matrix_combined.txt)，文件内容如下：

<img src="image/mergeLongSampleFIleView.png" width="100%" style="display: block; margin: auto;" />


### 绘制样本整体表达箱线图 {#geneexprboxplottotal}

把上一步获得的文件粘贴到箱线图绘制工具<http://www.ehbio.com/Cloud_Platform/front/#/analysis?page=b%27MQ%3D%3D%27>，点击`Check data`，确认数据无误；

1. 选择`variable`列，也就是样本名字列，作为`X-axis variable`；
2. 选择`value`列, 也就是表达数据列，作为`Y-axis variable`；
3. 选择`conditions`列，也就是样本分组信息列，作为`Legend variable`，默认通过这一列上色作为图例。

点击`Submit`，就可以获得绘制的图（png，pdf）格式和对应的代码。

<img src="image/sampleExprColorByConditions.png" width="100%" style="display: block; margin: auto;" />

除了看整体，连上单个基因查看下，增加一个参数`Group variable for lining points`，设置为`id`列，也就是基因名字列。

<img src="image/sampleExprColorByConditionsLineByGenes.png" width="100%" style="display: block; margin: auto;" />

### 绘制单个/多个基因表达小提琴图 {#singleMultipleGeneBoxplot}

数据无需变动

1. 选择`id`列，也就是基因名字列，作为`X-axis variable`；
2. 选择`value`列, 也就是表达数据列，作为`Y-axis variable`；
3. 选择`conditions`列，也就是样本分组信息列，作为`Legend variable`，默认通过这一列上色作为图例。

在`Layout and colors`面板下，设置:

1. 设置`Plot type`为`Violin plot`;

<img src="image/sampleExprthreegeneseach.png" width="100%" style="display: block; margin: auto;" />

### 绘制单个基因表达小提琴图 {#singleGeneViolinPlot}

数据无需变动

1. 选择`id`列，也就是基因名字列，作为`X-axis variable`；
2. 选择`value`列, 也就是表达数据列，作为`Y-axis variable`；
3. 选择`conditions`列，也就是样本分组信息列，作为`Legend variable`，默认通过这一列上色作为图例。

设置`variable order`

1. `X-axis variable order`为`ENSG00000109906`，默认带筛选功能，只选择这一个基因绘制；
2. 设置`Legend variable order`为`untrt,trt`，对照在前，处理在后。

<img src="image/sampleExprsinglegeneorder.png" width="100%" style="display: block; margin: auto;" />

增加统计标记

<img src="image/sampleExprsinglegeneorderstatistics.png" width="100%" style="display: block; margin: auto;" />

通过预设的颜色集修改颜色

<img src="image/sampleExprsinglegeneorderstatisticschangecolorset.png" width="100%" style="display: block; margin: auto;" />

直接选择多个颜色进行上色

<img src="image/sampleExprsinglegeneorderstatisticschangecolor.png" width="100%" style="display: block; margin: auto;" />

这两种修改颜色的方法是互斥的，一次只能用一种，一次也只能用一种。

<img src="image/Colorselection.gif" width="100%" style="display: block; margin: auto;" />

### 绘制单个/多个基因表达小提琴图(分面) {#MultipleGeneViolinPlotFacet}

数据无需变动

1. 选择`conditions`列，也就是样本分组信息列，作为`X-axis variable`；
2. 选择`value`列, 也就是表达数据列，作为`Y-axis variable`；
3. 选择`conditions`列，也就是样本分组信息列，作为`Legend variable`，默认通过这一列上色作为图例。

在`Layout and colors`面板下，设置

1. 设置`Plot type`为`Violin plot`;
2. 设置`Facet variable`为`id`列，也就是基因名字列，按基因名分面显示。

<img src="image/sampleExprthreegenesfacet.png" width="100%" style="display: block; margin: auto;" />


### 横轴为数字的箱线图绘制 {#xvariablenumber}

这是用户反馈的一个报错问题，错误信息是：

```
Error in cut.default(data[[xvariable]], xvariable_cut) : invalid number of intervals Calls: sp_boxplot -> cut -> cut.default Execution halted 
```

通过用户提供的重分析链接，看到了参数`X-axis variable manual cut`设置为 `0=A 1=B 2=C 3=D 4=E`，这是引发错误的根源。

这个参数是用来做什么的，我们后面再说。从这个参数设置，我猜测用户的用意是把数字转成字母来展示。那我们先看下用户的数据，粘贴到 Excel 里面，用下数据的筛选功能 （数据已脱敏处理），看到分组列确实是 5 个组。

<img src="image/boxplot_cut_group_data_filter.png" width="100%" style="display: block; margin: auto;" />


这里比较简单的方式是把数字和组名的对应关系，写到一个 Exccel 中，如下：

```
Num   Name
0   A
1   B
2   C
3   D
4   E
```

然后把上面 excel 中的原始数据和你新写的这个数字-分组对应关系数据粘贴到[Megre matrix](https://www.bic.ac.cn/BIC/#/analysis?tool_type=tool&page=b%27NQ%3D%3D%27)功能里面。


<img src="image/boxplot_cut_merge_matrix.png" width="100%" style="display: block; margin: auto;" />


获得输出矩阵，再输入到 [Boxplot 绘图工具](https://www.bic.ac.cn/BIC/#/analysis?page=b%27MQ%3D%3D%27&tool_type=tool)中，其它参数默认，只修改图中黄色高亮的参数，如下：

<img src="image/boxplot_cut_merge_matrix_boxplot.png" width="100%" style="display: block; margin: auto;" />


提交后，获得结果

<img src="image/boxplot_cut_merge_matrix_boxplot_result.png" width="100%" style="display: block; margin: auto;" />

看上去趋势很明显，再加个统计分析，看下差异是否显著

<img src="image/boxplot_cut_merge_matrix_boxplot_staresult.png" width="100%" style="display: block; margin: auto;" />


我们看第二个方式，如果是基于 cut 怎么做？参数修改如下：

* `X-axis variable` 选择 `group`
* `X-axis variable manual cut` 输入 `5`，表示分成 5 组

<img src="image/boxplot_cut5.png" width="100%" style="display: block; margin: auto;" />

提交后，获得结果 （分割区间是前开后闭）

<img src="image/boxplot_cut5_result.png" width="100%" style="display: block; margin: auto;" />



当然 cut 也可以这样设置，参数修改如下：

* `X-axis variable` 选择 `group`
* `X-axis variable manual cut` 输入 `-0.5,0.5,1.5,2.5,3.5,4.5`，表示分成 5 组

<img src="image/boxplot_cut5setrange.png" width="100%" style="display: block; margin: auto;" />

提交后，获得结果

<img src="image/boxplot_cut5setrangeresult.png" width="100%" style="display: block; margin: auto;" />

这里缺少一个横轴名字重命名的功能，只能按照数字分割区间来展示横轴的名字了 (这个功能涉及要求用户输入的东西比较多，暂时先没有加在网站上，但可以自己下载代码本地增加这个参数使用)。

具体修改见下图：

<img src="image/boxplot_cut5setlocalscript.png" width="100%" style="display: block; margin: auto;" />



<!--chapter:end:01.Boxplot.Rmd-->

# Volcano plot 火山图 {#volcanoplot}

## 无代码绘制差异基因火山图 {#geneexprvolcano}

[Volcano plot | 别再问我这为什么是火山图 ](https://mp.weixin.qq.com/s/7ETZ7UYK7MPdIPd-ywwhmg)一文解释了火山图如何解读。不太难看懂，而一旦看懂了，图也就知道怎么绘制了。

假设我们已经有了一个差异基因鉴定后的表格文件 [590e7b6b-c279-40da-b1d2-1017464cea02.untrt._vs_.trt.results.txt](data/590e7b6b-c279-40da-b1d2-1017464cea02.untrt._vs_.trt.results.txt) (看懂这一串无规律的符号做文件名就知道这是我们平台输出的差异分析结果了)，那怎么绘制火山图呢？

### 上传文件 {#volcanoPlotUploadFile}

首先注册个账户。这里不是强制大家注册，只是火山图文件一般比较大，直接粘贴进文本框会导致浏览器卡顿，为了更好的用户体验，建议注册个账户，在个人中心上传 (支持断点续传，大文件也不怕)。

<img src="image/personalCenter1chinese.png" width="100%" style="display: block; margin: auto;" />

### 绘制火山图 {#volcanoSelectUploadFile}

进入到火山图绘制页面<http://www.ehbio.com/Cloud_Platform/front/#/analysis?page=b%27Nw%3D%3D%27>。

1. `Input way`选择`Select uploaded file`；
2. 选择上传的文件，如果没找到，则刷新下页面再重复此操作。


<img src="image/selectUploadedDegenefile.png" width="100%" style="display: block; margin: auto;" />

选择的文件会在文本域中显示预览（不可修改，但可以复制），点击`Check Data`，核对数据格式没有问题，会激活下方的必选按钮。

<img src="image/previeandcheckDEgenedata.png" width="100%" style="display: block; margin: auto;" />

选择对应的列进行绘制，绘图就是把数据的结构用几何形状表示出来，并用颜色、大小等代表特定的属性展示。

1. 从下拉框选择`log2FoldChange` 指定为 `Fold change column`；为什么选这一列，因为这个参数值跟参数名字太像了；
2. 从下拉框选择`padj` 指定为 `Statistical significance column`；为什么选这一列，因为`pval`和`padj`都是统计显著性的指示指标，为了解决[总被审稿人提起的多重假设检验校正是什么？](https://mp.weixin.qq.com/s/CNiTfMhApZgrbLOXclSMhQ)，我们选`padj`列；
3. `padj`列数值没有进行过转换，这里选择`Log10 transform significance value`。`Padj`越小转换后的值越大，越在图的上方;
4. `Gene expression change status variable`这是一个可选参数，是说文件中是否已经根据某个阈值做了差异基因标记，哪些上调了，哪些下调了，就是这里面的`level`列，我们选择上；
5. 如果之前没做过筛选，没有`level`列也没关系，`DE genes filtering threshold`参数可以设置筛选阈值，默认为`0.05,1`，第一个数字`0.05`表示统计`pvalue<0.05`或`padj<0.05` (取决于`Statistical significance column`的选择)；第二个数字`1`表示变化倍数，变化倍数取完`log2`后的绝对值大于`1`。

<img src="image/volcanoparameter1.png" width="100%" style="display: block; margin: auto;" />

点击提交，出来一个结果;颜色不对，需要调整下。

<img src="image/colorWrongVolcano1.png" width="100%" style="display: block; margin: auto;" />

先设置下`level`变量的顺序，然后按顺序设置颜色

1. `Status variable order`依次选择下拉内容为`trt up, untrt UP, NoDiff`;
2. `Customized point colors`用颜色选择器选择3个颜色

<img src="image/changeColorVolcano.png" width="100%" style="display: block; margin: auto;" />

提交后获得结果，正确了，可以下载PDF格式和相关的R代码

<img src="image/colorRightVolcano1.png" width="100%" style="display: block; margin: auto;" />


上图中的两条垂直虚线和一条水平虚线是参数`DE genes filtering threshold`控制的，如果你筛选差异基因的标准(生成`level`列中哪些上调、哪些下调的标准)不是默认标志，则需要修改这个值为你设置的阈值，从而调整线的位置。

也可以设置参数`Coordinate flip`旋转火山图。

<img src="image/horizontalVolcano.png" width="100%" style="display: block; margin: auto;" />

用的不多，但有用户提过这个需求，就加上了。

<img src="image/horizontalVolcanoresult.png" width="100%" style="display: block; margin: auto;" />


### 火山图标记基因 {#VolcanoPlotLabelGene}

如果想在火山图上标记基因，可以通过文本域`Sets of genes to be labeled in the plot`输入一堆要标记的基因 (可以是一列，也可以是多列，要有标题行)。

<img src="image/labelVolcanoInput2.png" width="100%" style="display: block; margin: auto;" />

设置参数如下，因为提供的基因只有1列，`Label column`可以不设置。

<img src="image/labelVolcanoParameter2.png" width="100%" style="display: block; margin: auto;" />

获得结果

<img src="image/labelVolcanoPreview2.png" width="100%" style="display: block; margin: auto;" />
如果想在火山图上标记基因，可以通过文本域`Sets of genes to be labeled in the plot`输入一堆要标记的基因 (可以是一列，也可以是多列，要有标题行)。我们的差异基因分析表格中基因的`ID`为`ENSEMBLE`编号，如果想用`Gene symbol`或其它编号怎么操作？那就输入多列信息。

<img src="image/labelVolcanoInput1.png" width="100%" style="display: block; margin: auto;" />

设置参数如下，注意`Label column`选择使用`Symbol`列进行标记。

<img src="image/labelVolcanoParameter1.png" width="100%" style="display: block; margin: auto;" />

获得结果

<img src="image/labelVolcanoPreview1.png" width="100%" style="display: block; margin: auto;" />

<!--chapter:end:02.Volcano.Rmd-->

# Heatmap 热图  {#heatmap}

热图是很常见的图形展示方式，在[◾图形解读系列 | 给你5个示例，你能看懂常用热图使用吗？](https://mp.weixin.qq.com/s/ykp1q7CiyTL2PCK5PuNyzw)有详细描述。

热图基本原则是用颜色代表数字，让数据呈现更直观、对比更明显。常用来表示不同样品组代表性基因的表达差异、不同样品组代表性化合物的含量差异、不同样品之间的两两相似性。实际上，任何一个表格数据都可以转换为热图展示。

热图通过将数据矩阵中的各个值按一定规律映射为颜色展示，利用颜色变化来可视化比较数据。当应用于数值矩阵时，热图中每个单元格的颜色展示的是行变量和列变量交叉处的数据值的大小；若行为基因，列为样品，则是对应基因在对应样品的表达值；若行和列都为样品，展示的可能是对应的两个样品之间的相关性。

**注意**：正因为热图应用如此之广，又可以表示很多种不同类型数据。解读热图时不要先入为主，直接就给其定性为表达热图、相关性热图；而是要想看图例、横轴、纵轴，结合图形标题一起解读。


## 基因表达热图绘制 {#geneexprheatmap}

使用的绘图数据是`DESeq2`标准化后的表达矩阵 [ehbio.simplier.DESeq2.normalized.rlog.xls](data/ehbio.simplier.DESeq2.normalized.rlog.xls)。


```
##                id untrt_N61311 untrt_N052611 untrt_N080611 untrt_N061011
## 1 ENSG00000109906          5.3           5.2           5.1           6.0
## 2 ENSG00000112936          8.6           8.5           9.7           8.4
## 3 ENSG00000152583          7.0           7.4           7.2           7.2
## 4 ENSG00000096060          8.7           8.9           9.3           8.4
## 5 ENSG00000226715          9.0           7.4           4.7           4.9
## 6 ENSG00000002933          9.8           8.7           6.2           6.9
##   trt_N61311 trt_N052611 trt_N080611 trt_N061011
## 1        9.2         8.9         8.4         9.6
## 2       12.0        10.6        11.8        10.8
## 3       10.6        10.3        10.0        10.6
## 4       11.9        12.1        11.6        11.7
## 5        9.0         7.8         4.6         4.8
## 6       10.1         8.9         5.9         7.2
```
截取前15行粘贴进入热图 (http://www.ehbio.com/Cloud_Platform/front/#/analysis?page=b%27Ng%3D%3D%27)绘制的文本域：

每一行是一个基因，每一列是一个样品。

<img src="image/heatmapInputExpr15.png" width="100%" style="display: block; margin: auto;" />


点击`Check data`确认数据无误，点击`Submit`就可以出图了。

<img src="image/heatmapPreview1.png" width="100%" style="display: block; margin: auto;" />

普普通通一张热图，横坐标重叠一起了，需要调整下，`Layout`面板下的`X-axis ticks rotation angle`设置为`45`度；


<img src="image/heatmapangle45.png" width="100%" style="display: block; margin: auto;" />

再次出图

<img src="image/heatmapangle45Preview1.png" width="100%" style="display: block; margin: auto;" />

最左边的样本名字没有显示完整，调整下图形的宽和高

<img src="image/heatmapwidthheight.png" width="100%" style="display: block; margin: auto;" />

提交后获得结果

<img src="image/heatmapangle45Preview2.png" width="100%" style="display: block; margin: auto;" />

### 基因表达聚类热图绘制 {#geneexprclusterheatmap}

聚个类，可能模式更清晰一些。聚类参数有很多，如下图：按行聚类、按列聚类、行列聚类，聚类方法是什么，距离矩阵算法选哪个，我们提供了`21`种聚类算法，有通用的，有特异用于菌群数据的。

在我们打开聚类之前，这些参数都是禁用状态。这是一个特有设计。在ImageGP中很多依赖性参数都是这么设置的，主要用途就是避免选错、减少选择的慌乱性。参数很多，如果不可选，说明你用不上，也就忽略就好。

<img src="image/heatmapClusterParameterLocked.png" width="100%" style="display: block; margin: auto;" />

我们选择层级聚类`Hierachical cluster`行列聚类`Column & Row`，其它都默认.（选择聚类后，参数不再是灰色蒙版，而是可调了）

<img src="image/heatmapClusterParameterRowcolumn.png" width="100%" style="display: block; margin: auto;" />

提交后获得结果

<img src="image/heatmapClusterPearson.png" width="100%" style="display: block; margin: auto;" />

换一种距离计算算法，默认是`Pearson`，换成`Spearman`

<img src="image/spearmanHeatmapParameter.png" width="100%" style="display: block; margin: auto;" />

提交后获得结果 (完全一样，这么一个距离方式，聚类无影响)

<img src="image/heatmapClusterPearson.png" width="100%" style="display: block; margin: auto;" /><img src="image/heatmapClusterSpearman.png" width="100%" style="display: block; margin: auto;" /><img src="image/heatmapClusterEuclidan.png" width="100%" style="display: block; margin: auto;" />

### 增加列注释(也可同时或单独增加行注释) {#rowcolanno}

数据格式和内容如下。

```
ID	conditions	individual	sizeFactor	SV1	SV2	SV3
untrt_N61311	untrt	N61311	1.021132476	-0.101	-0.494	-0.316
untrt_N052611	untrt	N052611	1.180398615	0.018	-0.170	0.588
untrt_N080611	untrt	N080611	1.179608275	-0.429	0.376	-0.089
untrt_N061011	untrt	N061011	0.923264178	0.535	0.241	-0.176
trt_N61311	trt	N61311	0.893927524	-0.125	-0.496	-0.366
trt_N052611	trt	N052611	0.670922884	0.036	-0.151	0.591
trt_N080611	trt	N080611	1.396766501	-0.467	0.441	-0.070
trt_N061011	trt	N061011	0.946230699	0.533	0.253	-0.162
```

既然是列注释，那么这个文件就得根表达矩阵的列名字有关系，不然怎么匹配起来呢？

先看一个错误的例子，我们把这个数据粘贴到行注释处 `Paste row annotation matrix`，看看有什么问题？

<img src="image/colAnnoAsRowAnnoWrongTips.png" width="100%" style="display: block; margin: auto;" />

给我们弹出了一个提示`
错误：Paste main heatmap data to text area的第一列不等于Paste row annotation matrix (first column must match first column of data matrix)的第一列`。 是说数据不匹配。如果您以后也遇到同样问题，就要好好看下是不是粘贴错位置了。

<img src="image/colAnnoInputHeatmap.png" width="100%" style="display: block; margin: auto;" />

没问题了，点击提交去看看结果

<img src="image/colAnnoClusterHeatmap.png" width="100%" style="display: block; margin: auto;" />


结果出来了，列注释加上了。不过图例没显示全，目前的策略只能是加大图片高度或下载`PDF`格式用`Adobe Illustrator`等软件修改。后续我们修复下，看是否可以多列显示图例。


### 修改热图和注释颜色 {#heatmapcolor136}

<img src="image/heatmapColor.png" width="100%" style="display: block; margin: auto;" />

<img src="image/previewWhiteBlueHeatmap.png" width="100%" style="display: block; margin: auto;" />



五一假期了，来一点趣味性的。热图就是把数字转成颜色，我们去网上拿一张五一的图片，转成矩阵，存储到`wuyi.txt`文件。然后就可以用我们的热图工具或其它工具进行定制自己的“五一快乐了”。

<img src="image/wuyiData.png" width="100%" style="display: block; margin: auto;" />

隐去横轴和纵轴的标记，图例按说也应该隐去的，不过热图通常用不到这个功能，这里就不去改代码了，直接用起来。颜色自己随意设置。

<img src="image/wuyiParameter1.png" width="100%" style="display: block; margin: auto;" />

结果出来了。多个颜色的版本。那么以后自己拿到某个图觉得分辨率低或颜色配色不喜欢，也可以拿来自己配色了。

<img src="image/wuyiPreview1.png" width="32%" style="display: block; margin: auto;" /><img src="image/wuyiPink.png" width="32%" style="display: block; margin: auto;" /><img src="image/wuyiRedGreen.png" width="32%" style="display: block; margin: auto;" /><img src="image/wuyiSpectral.png" width="32%" style="display: block; margin: auto;" />

### 调整聚类分支的顺序 {#heatmapclusterorder}

聚类热图根据不同的聚类算法和距离计算方式，获得的热图分支结构会有一些不同。有时，我们也希望能在不改变分支结构的基础上，对热图分支的顺序进行一些调整，这就是推文[聚类热图怎么按自己的意愿调整分支的顺序？](https://mp.weixin.qq.com/s/otGujyM1J3HPwtBTLdba-g)的出发点。

现在这个功能也搬到了BIC平台，具体怎么做呢？

采用之前的绘图数据

<img src="image/heatmapcluster1.png" width="100%" style="display: block; margin: auto;" />

采用默认的绘图参数

<img src="image/heatmapcluster1Defaultparameter.png" width="100%" style="display: block; margin: auto;" />

出来一个热图，看着还不错

<img src="image/heatmapcluster1Preview.png" width="100%" style="display: block; margin: auto;" />

现在我们想调整下列的顺序，习惯上对照组在前，处理组在后，我们加一列权重信息，在不影响层级聚类结构的基础上 （层级聚类中，哪两个/两组样品在同一分支下是不可以改变的，但同一分支下的两个/两组样品谁在左、谁在右是没关系的），权重大的列排在左侧，权重小的列排在右侧。

在`colWright`列下，加了权重信息。

```
ID	conditions	individual	SV1	ColWeight
untrt_N61311	untrt	N61311	-0.101	80
untrt_N052611	untrt	N052611	0.018	100
untrt_N080611	untrt	N080611	-0.429	70
untrt_N061011	untrt	N061011	0.535	90
trt_N61311	trt	N61311	-0.125	40
trt_N052611	trt	N052611	0.036	60
trt_N080611	trt	N080611	-0.467	70
trt_N061011	trt	N061011	0.533	50
```

我们希望排序顺序为:

```
untrt_N052611
untrt_N061011
untrt_N61311
untrt_N080611
trt_N080611
trt_N052611
trt_N061011
trt_N61311
```

拷贝数据、设置参数，主要是

1. Column used for reorder row cluster branches: 选择哪一列作为行聚类排序的权重列
2. Column used for reorder column cluster branches：选择哪一列作为列聚类排序的权重列
3. Exclude order variable from row annotation：这一列有时是自己编的值，只是拿来美化图，而不希望展示，可以通过该参数隐去
4. Exclude order variable from column annotation：这一列有时是自己编的值，只是拿来美化图，而不希望展示，可以通过该参数隐去

<img src="image/heatmapColOrderRowOrder.png" width="100%" style="display: block; margin: auto;" />


提交后获得结果，顺序如我们期望。

<img src="image/heatmapColOrderRowOrderPreview.png" width="100%" style="display: block; margin: auto;" />

调整时如果未达到预期效果，首先看下是不是你想要的顺序改变了分支结构；如果没有改变结构但却依然无效果，则可以尝试加大不同样品权重的差距，获得预期的排序效果。


这是其中一种调整分支顺序的方式，在文章[聚类热图怎么按自己的意愿调整分支的顺序？](https://mp.weixin.qq.com/s/otGujyM1J3HPwtBTLdba-g)还提供了很多种其它排序方式可供参考和使用。

### 提取聚类后的基因集

有时在聚类热图中，看到某一个簇的基因有意思，想拿出具体的基因列表。

1. 如果基因不是太多，可以增加出图的长度，让图变得很长，显示出每个基因的名字。
2. 如果基因名字太多，图已经做到很长了，名字还是重叠在一起，怎么办呢？

这里我们提供 2 个方案，供参考。

#### 对层级聚类树进行模块分割，定位基因在哪个模块中

拷贝数据([data/ehbio.simpler.DESeq2.untrt._vs_.trt.results.xls.top20DEgenes.exprmat.txt](data/ehbio.simpler.DESeq2.untrt._vs_.trt.results.xls.top20DEgenes.exprmat.txt))，设置参数.



核心参数：

1. Cut tree (rows): 把行聚类结果切成几个类
2. Cut tree (columns): 把列聚类结果切成几个类
3. Row clustering cutree results as row annotations: 把行聚类的结果作为行注释标记在图上，这是为了后面更好的对应每个类
4. Column clustering cutree results as column annotations: 把列聚类的结果作为列注释标记在图上，这是为了后面更好的对应每个类


<img src="image/heatmapCutReeClusterAsRowAnno.png" width="100%" style="display: block; margin: auto;" />

输出的结果除了图，还有几个表格，解释如下

<img src="image/heatmapCutReeClusterAsRowAnnoAllResult.png" width="100%" style="display: block; margin: auto;" />

打开`row-cluster`的表格，与图大体对齐，如下,想看哪一部分基因，看着更清楚了：

<img src="image/heatmapCutReeClusterAsRowAnnoDuiqi.png" width="100%" style="display: block; margin: auto;" />

手动定位，拷贝出这一部分基因。

如果模块或基因太多，还是不好定位怎么办？

设置参数:

1. `Row labels only display row cluster boundary items`: 只标记每个行聚类的第一个基因。
2. `Column labels only display column cluster boundary items`: 只标记每个列聚类的第一个样品。

<img src="image/heatmapLabelBoundary.png" width="100%" style="display: block; margin: auto;" />

结果如下，每个类的边界基因就定了，再去`row-cluster`的表格中去寻找基因就可以了。

<img src="image/heatmapLabelBoundary.result.png" width="100%" style="display: block; margin: auto;" />

如果不想聚类，或想标记更多基因，也可以使用下面这个功能，每隔多少位标记 1 个基因。

1. `Label every n row items (n>1)`: 每 n 个基因标记一个，标记第 1 个，n+1个，2n+1个，。。。
2. `Label every n column items (n>1)`: 同上

<img src="image/heatmapLabelEveryN.png" width="100%" style="display: block; margin: auto;" />

结果如下，定位基因就标记上了。

<img src="image/heatmapLabelEveryN.result.png" width="100%" style="display: block; margin: auto;" />

<!--chapter:end:03.heatmap.Rmd-->

# Enrichment bubble plot 富集分析泡泡图  {#enrichment_bubbleplot}

富集分析是生物信息分析中快速了解目标基因或目标区域功能倾向性的最重要方法之一。其中代表性的计算方式有两种：

一是基于筛选的差异基因，采用超几何检验判断上调或下调基因在哪些GO或KEGG或其它定义的通路富集。假设背景基因数目为`t`，背景基因中某一通路pathway中注释的基因有`m`个；上调基因有`k`个，上调基因中落于通路pathway的数目为`q`。简单来讲就是比较`q/k`是否显著高于`m/t`，即上调基因中落在通路pathway的比例是否高于背景基因在这一通路的比例。(实际计算时，是算的`odds ratio`的差异，`q/(k-q) vs (m-q)/(t-k-m+q))`。这就是常说的GO富集分析或KEGG富集分析，可以做的工具很多，[GOEAST](https://mp.weixin.qq.com/s?__biz=MzI5MTcwNjA4NQ==&mid=2247484456&idx=1&sn=bbcd0b5d10ba9312d92b7baae777ccde&scene=21#wechat_redirect)是其中一个最好用的在线功能富集分析工具，数据库更新实时，操作简单，并且可以直接用之前介绍的方法绘制[DotPlot](http://mp.weixin.qq.com/s?__biz=MzI5MTcwNjA4NQ==&mid=2247484063&idx=1&sn=f4e93d428e4910b4abbee9c0430cd170&scene=21#wechat_redirect)。

另一种方式是不硬筛选差异基因，而是对其根据表达量或与表型的相关度排序，然后判断对应的基因集是否倾向于落在有序列表的顶部或底部，从而判断基因集合对表型差异的影响和筛选有影响的基因子集。这叫`GSEA`富集分析，注释信息可以是GO，KEGG，也可以是其它任何符合格式的信息。[GSEA富集分析 - 界面操作](https://mp.weixin.qq.com/s/5ZEuII6ccJZZFdCsj6f3kA)详细讲述了GSEA分析的原理、可视化操作和结果解读。

具体原理解释见我们在B站的免费视频：[易生信转录组高级课程系列节选](https://www.bilibili.com/video/BV1rD4y1272a)

## GOEAST结果绘制富集分析泡泡图 {#goeastenrichment}

### 单个基因集富集结果展示 {#goeastsinglegeneset}

在[去东方，最好用的在线GO富集分析工具](https://mp.weixin.qq.com/s/l6j2encDfEQkt2UeNCMFhg)一文中介绍了一款高引用、操作简单、数据库每周同步更新的在线富集工具GOEAST，很受好评。美中不足的是，这个工具不能输出泡泡图。下面我们展示下如何用GOEAST输出的富集结果表格自行筛选条目绘制富集分析泡泡图。

GOEAST输出的表格内容如下 (`geneIDs`	`symbols` 列内容较长，此处没用到，故未展示)：

```
GOID	Ontology	Term	Level	q	m	t	k	log_odds_ratio	p
GO:0006730	biological_process	one-carbon metabolic process	4	34	57	45240	13378	1.012309306	0.001481151
GO:0007154	biological_process	cell communication	2	2169	6843	45240	13378	0.100137585	0.007326261
GO:0007165	biological_process	signal transduction	5	1955	6136	45240	13378	0.107606604	0.006325629
GO:0023052	biological_process	signaling	1	2100	6613	45240	13378	0.102820905	0.006590727
GO:0044700	biological_process	single organism signaling	2	2100	6613	45240	13378	0.102820905	0.006590727
GO:0050896	biological_process	response to stimulus	1	3251	10438	45240	13378	0.074846633	0.012472089
GO:0005515	molecular_function	protein binding	1	3299	10399	45240	13378	0.101392361	3.32E-05
GO:0005794	cellular_component	Golgi apparatus	6	611	1835	45240	13378	0.171200701	0.057432963
GO:0012505	cellular_component	endomembrane system	2	1521	4648	45240	13378	0.146146563	0.000353056
GO:0071944	cellular_component	cell periphery	2	2059	6559	45240	13378	0.086204434	0.065663723
```

我们先看下其中几列的含义是什么：

* `q`: 用于分析的基因集中匹配到该通路的基因数目
* `m`: 背景基因集中落在该通路的基因数目
* `t`: 背景基因集中总的基因数目
* `k`: 用于分析的基因集中总的基因数目
* `p`: 富集显著性值(FDR，[多重假设检验](https://mp.weixin.qq.com/s/Kzj_qaI15pT4Gup_rVv1cA)校正后的p-value)
* `log_odds_ratio`: 富集比，具体见上面基础部分

富集分析泡泡图实际是一种散点图，这个图怎么绘制需要我们先理解这个图每一部分的含义。理解了图，剩下的就是把对应列的信息赋值到图上。

我们先把数据导入平台，选择一些参数，体会下它们在图上的体现和意义。

<img src="image/goeast_input.png" width="100%" style="display: block; margin: auto;" />

然后选择参数

* `log_odds_ratio`列作为横轴(`X-axis`)信息
* `Term`列作为纵轴(`Y-axis`)信息

这两列就确定了点的分布，下面三个参数是给点的属性赋值

* 统计显著性`p`列作为`Color variable`，给每个点根据数值大小进行上色，从颜色上区分富集显著性
* `q`列用于设置点的大小`Point size variable`，点越大表示目标基因集中落在对应通路的基因越多
* `Neg log10 transform variable`是指定哪个变量进行对数转换，这是可选参数，但通常我们会对`p-value`列做这个转换。转换后越小的`p-value`值就会变得越大

<img src="image/goeast_parameter1.png" width="100%" style="display: block; margin: auto;" />

提交后，获得结果图如下：

<img src="image/goeast_parameterView1.png" width="100%" style="display: block; margin: auto;" />


图中每个点代表一个富集的条目，在`Y`轴有对应标记。这些条目按其`log_odds_ratio`的值排序后展示，`log_odds_ratio`高的条目在Y轴上方展示；每个点的大小代表用于分析的基因集中匹配到该通路的基因数目，颜色代表富集程度。

但这个图中，点的大小有些太分散，颜色是绿色饱和度越高表示富集越显著，可能跟常规认知不同。修改两个参数：

* `Variable for be transformed in square root way`选择`q`，通过平方根降低数据之间的差距
* 设置颜色 `Manual color vector (color set)`为`OrRd`

<img src="image/goeastParameter2.png" width="100%" style="display: block; margin: auto;" />

获得结果如下

<img src="image/goeastParameter2view.png" width="100%" style="display: block; margin: auto;" />

### 多个基因集富集结果展示 {#goeastmultiplegeneset}

通常我们会同时对多个基因集分别进行富集分析，结果放在一起展示。这时我们需要在富集结果后面加一列，标记该结果是哪个基因集的富集，在`Excel`中可以很方便地操作。如下面动图所示，分组的名字自己根据实际取名即可。


<img src="image/goeastmultipleGroup.gif" width="100%" style="display: block; margin: auto;" />


有了这个多组基因富集后整合起来的数据，就可以用BIC绘图了。数据粘贴就不展示了，直接看参数选择。

与单组富集结果相比，最大的改动就在：

* 新增的`Group`列而非 `log_odds_ratio`列作为横轴(`X-axis`)信息

<img src="image/goeastmultipleGroupParameter1.png" width="100%" style="display: block; margin: auto;" />


提交后获得结果。图中每个点代表一个富集的条目，在`Y`轴有对应标记。每一列是一组基因的富集结果。三组共有的富集在最上面，2组共有的富集在中间，每组特有的富集在底部。每个点的大小代表用于分析的基因集中匹配到该通路的基因数目，颜色代表富集程度。

<img src="image/goeastmultipleGroupView1.png" width="100%" style="display: block; margin: auto;" />

如果希望在显示多组时，依然保留`log_odds_ratio`的信息，也可以。

这里换一套数据更好展示(因为Group2、Group3是模拟数据，直接从Group1中抽取出来的，所以绘制出来会存在重叠)

```
GOID	Ontology	Term	Level	q	m	t	k	log_odds_ratio	p	Group
GO:0006730	biological_process	one-carbon metabolic process	4	340	57	45240	13378	1.012309306	0.001481151	Group1
GO:0007154	biological_process	cell communication	2	2169	6843	45240	13378	0.100137585	0.007326261	Group1
GO:0007165	biological_process	signal transduction	5	1955	6136	45240	13378	0.107606604	0.006325629	Group1
GO:0023052	biological_process	signaling	1	2100	6613	45240	13378	0.102820905	0.006590727	Group1
GO:0044700	biological_process	single organism signaling	2	2100	6613	45240	13378	0.102820905	0.006590727	Group1
GO:0050896	biological_process	response to stimulus	1	3251	10438	45240	13378	0.074846633	0.012472089	Group1
GO:0006730	biological_process	one-carbon metabolic process	4	340	57	45240	13378	1.212309306	0.001481151	Group2
GO:0007154	biological_process	cell communication	2	2169	6843	45240	13378	0.200137585	0.007326261	Group2
GO:0007165	biological_process	signal transduction	5	1955	6136	45240	13378	0.207606604	0.006325629	Group2
GO:0023052	biological_process	signaling	1	2100	6613	45240	13378	0.302820905	0.006590727	Group2
GO:0007165	biological_process	signal transduction	5	1955	6136	45240	13378	0.307606604	0.006325629	Group3
GO:0023052	biological_process	signaling	1	2100	6613	45240	13378	0.202820905	0.006590727	Group3

```

* `log_odds_ratio`列依然作为横轴(`X-axis`)信息
* 新增的`Group`列作为`Shape variable`，用不同的形状表示不同的组
* `Shape variable order`是可选项，调节组的顺序，默认不填写或按需设置都可
* 修改下颜色，用`colorPicker`设置，前面工具有介绍

<img src="image/goeastmultipleGroupParameter2.png" width="100%" style="display: block; margin: auto;" />

提交后获得结果。图中每个点代表一个富集的条目，在`Y`轴有对应标记。这些条目按其`log_odds_ratio`的值排序后展示，`log_odds_ratio`高的条目在Y轴上方展示；每个点的大小代表用于分析的基因集中匹配到该通路的基因数目，颜色代表富集程度。点的形状则代表其所属的组信息。

<img src="image/goeastmultipleGroupView2.png" width="100%" style="display: block; margin: auto;" />


但是这个图出现了一个问题，图例显示不全。最简单的解决办法就是把图的宽度和高度调大。

<img src="image/goeastEnlarge.png" width="100%" style="display: block; margin: auto;" />

结果就正常了，可以下载PDF版、PPT版（如果选了参数）和对应的R代码

<img src="image/goeastEnlargeView.png" width="100%" style="display: block; margin: auto;" />


### Venn网络展示富集结果 {#govenn}

前面讲述了富集分析泡泡图的绘制，富集分析结果也可以用网络形式同时展示富集的条目以及对应的基因。

首先看下示例数据，列数可多可少，这里只用到`Description`列和`geneID`列。

```
ID	Description	GeneRatio	BgRatio	pvalue	p.adjust	qvalue	geneID	Count	Group
HALLMARK_TNFA_SIGNALING_VIA_NFKB	HALLMARK_TNFA_SIGNALING_VIA_NFKB	26/156	200/4386	4.45471795944512e-09	2.09371744093921e-07	1.82877895177221e-07	PER1/DUSP1/IRS2/KLF9/CEBPD/DNAJB4/CFLAR/GADD45B/PDLIM5/SAT1/TSC22D1/KLF6/RHOB/MAFF/PTX3/NR4A3/MAP3K8/GCH1/NFIL3/CYR61/NR4A1/DUSP5/ATF3/GFPT2/RCAN1/PTPRE	26	trt._higherThan_.untrt
HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION	18/156	200/4386	0.000216131430625001	0.00507908861968753	0.0044363819970395	NNMT/FZD8/GADD45B/SAT1/COL7A1/LAMA2/THBS1/RHOB/PTX3/COL4A1/ANPEP/FSTL3/CYR61/COL11A1/LAMA3/ACTA2/TAGLN/FBN2	18	trt._higherThan_.untrt
HALLMARK_HYPOXIA	HALLMARK_HYPOXIA	17/156	200/4386	0.000638557923391064	0.0100040741331267	0.00873816105693035	DUSP1/MT2A/ERRFI1/IRS2/MT1E/FOXO3/SAP30/KLF6/GLRX/MAFF/UGP2/CITED2/NFIL3/CYR61/ATF3/STC1/GCNT2	17	trt._higherThan_.untrt
HALLMARK_P53_PATHWAY	HALLMARK_P53_PATHWAY	16/156	200/4386	0.00176676135024713	0.0207594458654038	0.0181325506999047	STOM/ZBTB16/ABAT/ALOX15B/DCXR/FOXO3/SAT1/TSC22D1/CCND3/INHBB/TM4SF1/ATF3/CD82/PDGFA/SLC19A2/PTPRE	16	trt._higherThan_.untrt
HALLMARK_UV_RESPONSE_DN	HALLMARK_UV_RESPONSE_DN	12/156	144/4386	0.00478020785355157	0.0449339538233847	0.0392480223765287	DUSP1/APBB2/MT1E/ANXA4/TGFBR2/PDLIM5/AMPH/CITED2/CYR61/COL11A1/DDAH1/PPARG	12	trt._higherThan_.untrt
HALLMARK_ANDROGEN_RESPONSE	HALLMARK_ANDROGEN_RESPONSE	9/156	101/4386	0.00920383270379172	0.0720966895130351	0.0629735921838381	FKBP5/ADAMTS1/PDLIM5/SAT1/TSC22D1/CCND3/STEAP4/SLC38A2/PTK2B	9	trt._higherThan_.untrt
```

采用`BIC`的工具`Explode matrix` (<http://www.ehbio.com/Cloud_Platform/front/#/analysis?page=b%27NDI%3D%27>)对矩阵进行转换，把`geneID`列的基因按行拆分开：

1. 设置`geneID`列为`Column for exploding`
2. 设置`/`为`Item separtor in exploding column`
3. 设置只保留`geneID`和`Description`列，且`geneID`列在前 (`Specify columns to be included in final matrix`)

<img src="image/explode_matrix_input.png" width="100%" style="display: block; margin: auto;" />

点击提交，下载结果（如果结果直接在浏览器打开了，则**右键另存为**下载）

<img src="image/explode_matrix_output.png" width="100%" style="display: block; margin: auto;" />


获得转换后的数据格式如下 (两列文件，基因和其对应的富集条目)：

```
geneID	Description
PER1	HALLMARK_TNFA_SIGNALING_VIA_NFKB
DUSP1	HALLMARK_TNFA_SIGNALING_VIA_NFKB
IRS2	HALLMARK_TNFA_SIGNALING_VIA_NFKB
KLF9	HALLMARK_TNFA_SIGNALING_VIA_NFKB
CEBPD	HALLMARK_TNFA_SIGNALING_VIA_NFKB
DNAJB4	HALLMARK_TNFA_SIGNALING_VIA_NFKB
CFLAR	HALLMARK_TNFA_SIGNALING_VIA_NFKB
GADD45B	HALLMARK_TNFA_SIGNALING_VIA_NFKB
PDLIM5	HALLMARK_TNFA_SIGNALING_VIA_NFKB
SAT1	HALLMARK_TNFA_SIGNALING_VIA_NFKB
TSC22D1	HALLMARK_TNFA_SIGNALING_VIA_NFKB
KLF6	HALLMARK_TNFA_SIGNALING_VIA_NFKB
RHOB	HALLMARK_TNFA_SIGNALING_VIA_NFKB
MAFF	HALLMARK_TNFA_SIGNALING_VIA_NFKB
PTX3	HALLMARK_TNFA_SIGNALING_VIA_NFKB
NR4A3	HALLMARK_TNFA_SIGNALING_VIA_NFKB
MAP3K8	HALLMARK_TNFA_SIGNALING_VIA_NFKB
GCH1	HALLMARK_TNFA_SIGNALING_VIA_NFKB
NFIL3	HALLMARK_TNFA_SIGNALING_VIA_NFKB
CYR61	HALLMARK_TNFA_SIGNALING_VIA_NFKB
NR4A1	HALLMARK_TNFA_SIGNALING_VIA_NFKB
DUSP5	HALLMARK_TNFA_SIGNALING_VIA_NFKB
ATF3	HALLMARK_TNFA_SIGNALING_VIA_NFKB
GFPT2	HALLMARK_TNFA_SIGNALING_VIA_NFKB
RCAN1	HALLMARK_TNFA_SIGNALING_VIA_NFKB
PTPRE	HALLMARK_TNFA_SIGNALING_VIA_NFKB
NNMT	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
FZD8	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
GADD45B	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
SAT1	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
COL7A1	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
LAMA2	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
THBS1	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
RHOB	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
PTX3	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
COL4A1	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
ANPEP	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
FSTL3	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
CYR61	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
COL11A1	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
LAMA3	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
ACTA2	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
TAGLN	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
FBN2	HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
DUSP1	HALLMARK_HYPOXIA
MT2A	HALLMARK_HYPOXIA
ERRFI1	HALLMARK_HYPOXIA
IRS2	HALLMARK_HYPOXIA
MT1E	HALLMARK_HYPOXIA
FOXO3	HALLMARK_HYPOXIA
SAP30	HALLMARK_HYPOXIA
KLF6	HALLMARK_HYPOXIA
GLRX	HALLMARK_HYPOXIA
MAFF	HALLMARK_HYPOXIA
UGP2	HALLMARK_HYPOXIA
CITED2	HALLMARK_HYPOXIA
NFIL3	HALLMARK_HYPOXIA
CYR61	HALLMARK_HYPOXIA
ATF3	HALLMARK_HYPOXIA
STC1	HALLMARK_HYPOXIA
GCNT2	HALLMARK_HYPOXIA
STOM	HALLMARK_P53_PATHWAY
ZBTB16	HALLMARK_P53_PATHWAY
ABAT	HALLMARK_P53_PATHWAY
ALOX15B	HALLMARK_P53_PATHWAY
DCXR	HALLMARK_P53_PATHWAY
FOXO3	HALLMARK_P53_PATHWAY
SAT1	HALLMARK_P53_PATHWAY
TSC22D1	HALLMARK_P53_PATHWAY
CCND3	HALLMARK_P53_PATHWAY
INHBB	HALLMARK_P53_PATHWAY
TM4SF1	HALLMARK_P53_PATHWAY
ATF3	HALLMARK_P53_PATHWAY
CD82	HALLMARK_P53_PATHWAY
PDGFA	HALLMARK_P53_PATHWAY
SLC19A2	HALLMARK_P53_PATHWAY
PTPRE	HALLMARK_P53_PATHWAY
DUSP1	HALLMARK_UV_RESPONSE_DN
APBB2	HALLMARK_UV_RESPONSE_DN
MT1E	HALLMARK_UV_RESPONSE_DN
ANXA4	HALLMARK_UV_RESPONSE_DN
TGFBR2	HALLMARK_UV_RESPONSE_DN
PDLIM5	HALLMARK_UV_RESPONSE_DN
AMPH	HALLMARK_UV_RESPONSE_DN
CITED2	HALLMARK_UV_RESPONSE_DN
CYR61	HALLMARK_UV_RESPONSE_DN
COL11A1	HALLMARK_UV_RESPONSE_DN
DDAH1	HALLMARK_UV_RESPONSE_DN
PPARG	HALLMARK_UV_RESPONSE_DN
FKBP5	HALLMARK_ANDROGEN_RESPONSE
ADAMTS1	HALLMARK_ANDROGEN_RESPONSE
PDLIM5	HALLMARK_ANDROGEN_RESPONSE
SAT1	HALLMARK_ANDROGEN_RESPONSE
TSC22D1	HALLMARK_ANDROGEN_RESPONSE
CCND3	HALLMARK_ANDROGEN_RESPONSE
STEAP4	HALLMARK_ANDROGEN_RESPONSE
SLC38A2	HALLMARK_ANDROGEN_RESPONSE
PTK2B	HALLMARK_ANDROGEN_RESPONSE
```

把这个文件粘贴到最全Venn图绘制工具`Evenn` (<http://www.ehbio.com/test/venn/#/>，更多功能见网站帮助)的`Venn network`处，直接点击`submit`。

<img src="image/GOVennNetwork.png" width="100%" style="display: block; margin: auto;" />

点击提交后，直接出来一张网络图

<img src="image/GOVennNetwork2.png" width="100%" style="display: block; margin: auto;" />

点击`Preferred layout`按钮，看动画，调布局 (具体操作可查看`EVenn`的`Help`帮助文档和对应的视频)。

<img src="image/GOVennNetwork3.png" width="100%" style="display: block; margin: auto;" />







<!--chapter:end:04.Enrichmentplot.Rmd-->

# PCoA分析  {#pcoa}

[一文学会PCA/PCoA相关统计检验(PERMANOVA)和可视化 ](https://mp.weixin.qq.com/s/v8gbmaFwkrDCe9EeJeNABA)详细论述了PERMANOVA 检验（也包括最基本的方差检验基础），PERMANOVA检验的问题，并提供了代码生成 PCoA+统计结果。

下面我们看下如何在线完成这个操作。

## 输入数据 {#pcoainputdata}

输入数据支持 2 种，一种是标准化后的 OTU 表([太愁了！这个分析需要哪种数据？原始count？标准化？抽平？FPKM？TPM？](https://mp.weixin.qq.com/s/_zmBNNH_lNaKXPlvkxUftw))，一种是计算好的距离矩阵。

### OTU 表 {#pcoainputotu}

每一行为一个`OTU`，每一列为一个样品。

```
ID	Sample1	Sample2	Sample3	Sample4	Sample5	Sample6	Sample7	Sample8	Sample9	Sample10	Sample11	Sample12	Sample13	Sample14	Sample15	Sample16	Sample17	Sample18	Sample19	Sample20
OTU_1	1	3	0	0	2	2	2	0	0	4	0	0	0	0	0	0	2	0	0	0
OTU_2	0	0	4	8	0	0	0	4	3	0	0	4	5	4	4	7	0	0	0	5
OTU_3	0	0	0	0	0	0	0	0	0	0	0	0	0	0	0	0	2	0	3	0
OTU_4	0	2	7	2	0	0	0	5	3	0	0	8	5	0	0	4	0	0	0	0
```

如果给定 OTU 表，还可以进一步选择数据归一化方式、距离计算算法和是否加权等。

<img src="image/pcoa_distance_parameter.png" width="100%" style="display: block; margin: auto;" />

### 距离矩阵 {#pcoainputdist}

每一行和每一列都是样品之间的距离。

```
bray_curtis	KO1	KO2	KO3	KO4	KO5	KO6	OE1	OE2	OE3	OE4	OE5	OE6	WT1	WT2	WT3	WT4	WT5	WT6
KO1	0	0.282	0.317	0.267	0.332	0.253	0.327	0.357	0.319	0.288	0.292	0.311	0.310	0.319	0.301	0.311	0.326	0.283
KO2	0.282	0	0.355	0.338	0.432	0.308	0.331	0.331	0.332	0.326	0.297	0.325	0.298	0.339	0.283	0.295	0.342	0.295
KO3	0.317	0.355	0	0.314	0.331	0.316	0.422	0.398	0.357	0.355	0.358	0.407	0.375	0.364	0.365	0.351	0.355	0.324
KO4	0.267	0.338	0.314	0	0.325	0.262	0.397	0.401	0.347	0.334	0.332	0.386	0.333	0.335	0.347	0.344	0.337	0.323
```

### 实验设计信息 {#metadata}

至少 2 列，第一列为样本名字，系统会检测与数据表是否一致；第二列为样本属性，一般是分组信息。在线平台设置了该信息为必选项。

```
ID	A1	Moisture	Management	Use	Manure
Sample1	2.8	1	SF	Haypastu	4
Sample2	3.5	1	BF	Haypastu	2
Sample3	4.3	2	SF	Haypastu	4
Sample4	4.2	2	SF	Haypastu	4
```


## 必选参数 {#pcoaessentialparameter}

把数据粘贴或上传后，点击`Check data`核对数据是否有问题。

为了避免一般性错误，在线平台设置了一个必选项`Color variable`。该选项有 2 个用途：

1. 设置样本点的颜色
2. 设置样本点的分组信息 (如果 `Group variable`没设置的情况下)

之所以这么设计，是习惯上样本点的颜色属性一般等同于分组属性。

## 美化参数、统计参数 {#aestheticpcoa}

与其它工具类似，不再赘述。

## 查看结果 {#pcoaresult}

<img src="image/pcoaResult.png" width="100%" style="display: block; margin: auto;" />






<!--chapter:end:05.PCoA.Rmd-->

# limma 差异分析 {#limma}

差异基因表达是芯片、转录组分析的基本内容。R中的limma包 <https://bioconductor.org/packages/release/bioc/html/limma.html>是芯片差异分析的**金标准**，其优化后的`limma-voom`可用于处理转录组的`reads-count`数据。在后续的评估中，其鉴定差异基因的效果如果不说比`edgeR`, `DESEq2`好，也是结果相当。其作者 Gordon K Smyth长期活跃于Bioconductor的论坛里面。解读差异分析相关问题。

<div class="figure" style="text-align: center">
<img src="image/limma_voom_genome_biology.png" alt="https://genomebiology.biomedcentral.com/articles/10.1186/gb-2014-15-2-r29" width="100%" />
<p class="caption">(\#fig:unnamed-chunk-116)https://genomebiology.biomedcentral.com/articles/10.1186/gb-2014-15-2-r29</p>
</div>


<div class="figure" style="text-align: center">
<img src="image/limma_voom_figure4.png" alt="Power to detect true differential expression. (From voom: precision weights unlock linear model analysis tools for RNA-seq read counts)" width="100%" />
<p class="caption">(\#fig:unnamed-chunk-117)Power to detect true differential expression. (From voom: precision weights unlock linear model analysis tools for RNA-seq read counts)</p>
</div>


在[39个转录组分析工具，120种组合评估(转录组分析工具哪家强-导读版)](http://mp.weixin.qq.com/s/NUEi6oRFL7B3f1FpCD4Xug)中，`limma`表现与`DESeq2`和`edgeR`相近。

limma还有4个优势：

1. 处理速度快。
2. 支持芯片数据。
3. (不推荐) 也支持转录组的TPM、FPKM数据 (虽然不推荐，若拿不到reads-count数据，也只能将就着用)。
4. 支持复杂设计。

## limma用于转录组reads-count数据差异基因分析 {#limma_reads_counts_normal}

做转录组差异分析，我们通常是基于`reads-count`数据，这个数据可以来源于`Salmon`的结果、`STAR`的结果或从网上下载的数据。

这个数据怎么获取，具体见下方的教程。

* [基于Salmon的转录组批量定量流程和差异分析](https://mp.weixin.qq.com/s/F_m7tinYS3i_Hn7oWmWGgQ)
* [STAR直接就可以输出readsCount，为什么还需要featurecounts？](https://mp.weixin.qq.com/s/OJ1MpHhW08BcZSjMvFs3eg)
* [利用R代码从UCSC XENA下载mRNA, lncRNA, miRNA表达数据并匹配临床信息 ](https://mp.weixin.qq.com/s/l3JL8KBk-nivpwz3mC_jtQ)

### 输入数据1： reads-count数据 {#limma_reads_counts_normal-readscounts}

现在假如我们已经拿到了8个样品的`reads-count`数据。点击下载[ehbio_trans.Count_matrix.txt](data/ehbio_trans.Count_matrix.txt)。

这是`TAB`键分割的文本文件：

1. 第一列是基因名字，基因名可以是`ENSEMBL ID`、`Gene symbol`或任意其它`ID`，但不允许有重复的名字。
2. 第一行除第一列`ENSG` (第一列的名字可以是任意字符，不影响)外，其它列都是样本名字。样本名字建议只包括`数字`，`字母`和`下划线`。尤其是不能有`-`，不能以数字开头，最好`下划线`都不要有。
3. 数据矩阵中的其它内容都是整数。
4. 从第二行起，每一行代表一个基因在每个样品里面的原始`reads-count`值。


```
##                 untrt_N61311 untrt_N052611 untrt_N080611 untrt_N061011
## ENSG00000227232           13            25            23            24
## ENSG00000278267            0             5             3             4
## ENSG00000241860            3            11             1             5
## ENSG00000279457           46            90            73            49
## ENSG00000228463            5             4            13             6
## ENSG00000237094            0            16             7             2
##                 trt_N61311 trt_N052611 trt_N080611 trt_N061011
## ENSG00000227232         12          12          22          22
## ENSG00000278267          2           4           3           1
## ENSG00000241860          3           2           0           2
## ENSG00000279457         52          46          89          31
## ENSG00000228463          5           0          11           4
## ENSG00000237094          1           3           3           2
```

### 输入数据2：样本分组信息 (sampleFile) {#limma_reads_counts_normal-samplefile}

既然做差异基因分析，通常是2组或多组之间的比较。如果是多组，也是两两组之间的组合比较。在上面的`reads-count`矩阵中只有样本名称，但不知道哪些样本是来源于一个生物处理组的，如对照组或处理组等。所以需要提供这样一个文件，指示样本的属性信息，如所属组信息。这里有一个示例数据，[sampleFile2.txt](data/sampleFile2.txt):


```
##               conditions individual sizeFactor    SV1    SV2    SV3
## untrt_N61311       untrt     N61311  1.0211325 -0.101 -0.494 -0.316
## untrt_N052611      untrt    N052611  1.1803986  0.018 -0.170  0.588
## untrt_N080611      untrt    N080611  1.1796083 -0.429  0.376 -0.089
## untrt_N061011      untrt    N061011  0.9232642  0.535  0.241 -0.176
## trt_N61311           trt     N61311  0.8939275 -0.125 -0.496 -0.366
## trt_N052611          trt    N052611  0.6709229  0.036 -0.151  0.591
```

需要注意的有一下几点：

1. 样本分组信息`sampleFile`文件至少需要有`2`列。
1. 第一列表示样本名字，需要与`reads-count`文件中的第一行中的样本名字能对应上。顺序没有关系。大小写要一致。比如在`sampleFile`中样本名写做`untrt_N61311`，而在`reas-count`文件中写做`UNtrt_N61311`或`untrt N61311`，大小写不一致是不对的。一定注意是完全一致。
2. 第二列表示样本分组信息。示例中前4个文件属于`untrt`组，后4个文件属于`trt`组。一个组的样本不要求必须挨着。样本的组名不要有除`数字`，`字母`和`下划线`之外的字符。
3. 其它列都是样本的属性信息，可有可无。有时也会用到，后面会有例子演示。

### 导入数据，设置参数 {#limma_reads_counts_normal-parameter}

表达矩阵通常比较大，在1M左右或更大，直接粘贴进入浏览器的文本域会导致浏览器变卡。这不是网站速度慢的问题，是浏览器自身问题，不适合承载太大的数据。这里建议用上传的方式，免费注册一个账户，按下图所示上传数据。

<img src="image/personal_center_file_upload.png" width="100%" style="display: block; margin: auto;" />

数据上传好之后，需要刷新工具页面，才可以看到新上传的数据。选择相应的数据，如下图

<img src="image/limma_normal_input.png" width="100%" style="display: block; margin: auto;" />


依次设置参数：

1. `Input way`设置为`Select uploaded file`
2. `Upload main expression data (Gene X Sample)`选择上传的`reads-count`文件
3. `Select sample attributes file (first column must match first row of expression data matrix)`选择上传的`sampleFile2.txt`文件
4. 选择`Expression data type`为`Raw reads count`
5. 选择`Group`为`conditions` (sampleFile2.txt中表示分组的列)

<img src="image/limma_normal_input_parameter.png" width="100%" style="display: block; margin: auto;" />

其它参数可以暂时先不管。

点击提交，获得结果。

### 差异分析结果报告 {#limma_reads_counts_normalresult}

默认输出一个结果文档，`1`个大章节，`2`个小章节，分别是整体丰度图谱比较和差异分析结果。点击各个子章节可以展开查看具体内容。

<img src="image/limma_result_1.png" width="100%" style="display: block; margin: auto;" />


#### 1.1 所有样品丰度图谱展示 (聚类热图和PCA) {#limma_reads_counts_normalresultheatmappca}

1.1.1 是样品表达图谱聚类热图，一幅下三角热图，一幅交互式热图。展示样本之间的相似性关系。标准化后的表达值也可从这下载。该工具主要定位是差异分析，可视化也有一些，不过都不能调整参数。如果需要进一步可视化，可以基于这里提供的表达数据，通过BIC的其它工具进行进一步可视化分析。后面我们会讲到。

<div class="figure" style="text-align: center">
<img src="image/limma_normal_result_heatmap.png" alt="(ref:heatmaptuiwen)" width="100%" />
<p class="caption">(\#fig:unnamed-chunk-124)(ref:heatmaptuiwen)</p>
</div>

1.1.2 是样本表达图谱的PCA图谱绘制（静态图和交互图），在PC1轴上样品按处理和对照分成2簇，在PC2轴上，样品的分布与个体来源相关（这里是一个信号，我们后面会提到，感兴趣的可以先看下[高通量数据中批次效应的鉴定和处理 - 系列总结和更新](https://mp.weixin.qq.com/s/xLSKGRTRqZkzF-Gn6gekpQ)）。默认出图不太美观，数据可以下载下来，用我们的PCoA工具进行进一步绘制。

<div class="figure" style="text-align: center">
<img src="image/limma_normal_result_pca.png" alt="(ref:pcatuiwen)" width="100%" />
<p class="caption">(\#fig:unnamed-chunk-125)(ref:pcatuiwen)</p>
</div>



#### 1.2 差异分析结果 {#limma_reads_counts_normalresultDE}





因为只有一个比较组，所以只有1.2.1的结果；如果有多个比较组，还会有`1.2.2 DE analysis results (A vs B)`, `1.2.3 DE analysis results (A vs C)`等。


主要展现的是交互式差异火山图，鼠标悬浮可直接查看差异基因。 火山图的数据也可以拿下来用BIC绘图平台定制绘制。

(ref:volcanoplot) [Volcano plot | 别再问我这为什么是火山图](https://mp.weixin.qq.com/s/TZDCFgBKu_G4gTMrK1rqIQ)

<div class="figure" style="text-align: center">
<img src="image/limma_normal_result_interactive_volcano.png" alt="(ref:volcanoplot)" width="100%" />
<p class="caption">(\#fig:unnamed-chunk-126)(ref:volcanoplot)</p>
</div>

差异分析的表格数据可下载用于进一步地分析和可视化。如下包括绘制火山图的数据、上调基因的表达矩阵、下调基因的表达矩阵、差异基因的列表等。

<img src="image/limma_normal_result_filedownload.png" width="100%" style="display: block; margin: auto;" />

### 差异分析结果可视化 {#limma_reads_counts_normalresultvisual}

#### 差异基因热图 {#limma_reads_counts_normalresultdegeneheatmap}

在热图部分有详细的图文介绍见章节\@ref(heatmap)。

#### 差异基因转换ID后绘制热图 {#limma_reads_counts_normalresultdegeneheatmapidmap}

表达矩阵中`Gene ID`为`Ensembl ID`，通常我们可视化时希望展示`Gene Symbol`更为直观一些，我们可以通过`Ensembl`网站的 BioMart (<http://www.ensembl.org/biomart/martview/>)获取`Ensembl ID`与`Gene Symbol`的对应关系。操作见下图。

<img src="image/biomartID.png" width="100%" style="display: block; margin: auto;" />

获得三种ID之间的映射关系，存储为[GRCh38.idmap.txt](data/GRCh38.idmap.txt)，文件内容预览如下：

```
ENSG	Symbol	Entrez
ENSG00000081181	ARG2	384
ENSG00000081189	MEF2C	4208
ENSG00000019505	SYT13	57586
ENSG00000062524	LTK	4058
ENSG00000170004	CHD3	1107
ENSG00000284010	MIR675	100033819
ENSG00000170006	TMEM154	201799
ENSG00000284011	MIR6502	102465249
ENSG00000158014	SLC30A2	7780
ENSG00000284012	MIR6840	102466747
ENSG00000284013	KIR2DL4	112268354
ENSG00000284014	AL353997.6	
```

借助ImageGP平台的`Merge Matrix`功能 (<http://www.ehbio.com/Cloud_Platform/front/#/analysis?page=b%27NQ%3D%3D%27>)合并limma输出的表达矩阵和`GRCh38.idmap.txt`文件。

<img src="image/mergeMatrixInput.png" width="100%" style="display: block; margin: auto;" />

设置参数：

两个矩阵要合并，那么就得有一列共同列作为参照进行合并，具体是哪两列，就得靠下面这两个参数指定：

1. Column used for merging in left matrix (matrix 1): 选择第一个矩阵中包含匹配信息的列。
2. Column used for merging in right matrix (matrix 2): 选择第二个矩阵中包含匹配信息的列。

合并矩阵时就会出现几种情况，两个矩阵参考列内容完全一样直接合并即可，如果内容不完全一致，是取交集 (inner)，并集 (outer)，还是保留其中一个矩阵里面的值 (left, right)在此设置，具体见示意图 <http://www.ehbio.com/Cloud_Platform/Picture_list/MargeMatrxiDemo.png>。

3. Combined type：选择矩阵合并方式。

<img src="image/mergeMatrixParameterSelection.png" width="100%" style="display: block; margin: auto;" />

点击提交，即可下载合并后的结果矩阵。如果有必要，还需要在Excel中打开调整列的顺序。

使用Excel时一定要注意，[Excel改变了你的基因名，30% 相关Nature文章受影响，NCBI也受波及](https://mp.weixin.qq.com/s/eVCGmlUvB36Pehpv_tompg)。我们在视频中也演示了如何处理这个问题。

#### 提取部分差异基因绘制热图 {#limma_reads_counts_normalresultdegeneheatmappartid}

我们看到`Merge matrix`功能还可以进行数据提取。`Combined type`设置为`Inner`模式，即可完成提取。

前面差异基因获得的文件中有一个上下调基因的列表，如果想获取这些基因的表达量怎么操作呢？

[8de1bd28-4bb7-453e-a335-c95721aadbbb.all.DE](data/Degene/8de1bd28-4bb7-453e-a335-c95721aadbbb.all.DE.txt)文件内容如下（这是一个文本文件，只是默认没有加后缀，可以自己手动加一下后缀；另外这个文件没有列名，需要自己加一下,下面的`ID\tType`列是打开文件后手动加的）

```
ID    Type
ENSG00000196517	untrt._higherThan_.trt
ENSG00000178695	untrt._higherThan_.trt
ENSG00000144369	untrt._higherThan_.trt
ENSG00000116584	untrt._higherThan_.trt
ENSG00000181467	untrt._higherThan_.trt
ENSG00000206190	untrt._lowerThan_.trt
ENSG00000230018	untrt._lowerThan_.trt
ENSG00000197381	untrt._lowerThan_.trt
ENSG00000198108	untrt._lowerThan_.trt
ENSG00000241399	untrt._lowerThan_.trt
```

把修改后的`all.DE`文件和[8de1bd28-4bb7-453e-a335-c95721aadbbb.normalized.rlog.txt](data/Degene/8de1bd28-4bb7-453e-a335-c95721aadbbb.normalized.rlog.txt)上传到个人中心。

操作如下图，选择2个输入文件，设置相应参数，提交获得提取出的结果。

<img src="image/mergeMatrixSubstract.png" width="100%" style="display: block; margin: auto;" />

#### 提取特定通路的基因 {#limma_reads_counts_normalresultdegenepathway}

通过Biomart (<http://www.ensembl.org/biomart/martview/>)选择下载如下信息，获得基因的Symbol、类型、GO注释信息等。文件比较大，下载需要一些时间。

<img src="image/BiomartGO.png" width="100%" style="display: block; margin: auto;" />

下载后，打开文件内容大体如下：

```
Gene stable ID	Gene name	NCBI gene (formerly Entrezgene) ID	Gene type	GO term accession	GO term name
ENSG00000210049	MT-TF		Mt_tRNA	GO:0030533	triplet codon-amino acid adaptor activity
ENSG00000210049	MT-TF		Mt_tRNA	GO:0006412	translation
ENSG00000209082	MT-TL1		Mt_tRNA	GO:0030533	triplet codon-amino acid adaptor activity
ENSG00000209082	MT-TL1		Mt_tRNA	GO:0006412	translation
ENSG00000198888	MT-ND1	4535	protein_coding	GO:0016020	membrane
ENSG00000198888	MT-ND1	4535	protein_coding	GO:0016021	integral component of membrane
ENSG00000198888	MT-ND1	4535	protein_coding	GO:0005739	mitochondrion
```

<!--chapter:end:06.limma.Rmd-->

# 柱状图 {#barplot}

柱状图是比较常见的一种展示基因表达、物种丰度信息的一种图示，简单、直观，便于理解。

## 单组柱状图 {#singgroupbarplot}

假设有个数据集如下：

```
Gene	Expression
BOLD	36.22
PG1	29.93
PG1+BOLD	49.42
```

如何绘制一个简单的柱状图？


<img src="image/singlebarplot.png" width="100%" style="display: block; margin: auto;" />


首先看下对应关系：

1. 图中横轴标题是`Gene`，有 2 个柱子标记了`BOLD`、`PG1`和`BOLD+PG1`。回看数据集，这个信息来源于数据的`Gene`列。
2. 图中纵轴标题是`Expression`，仔细看下，是数值的累加，应该对应于数据的`Expression`列。
3. 每个柱子 颜色不同，对应图例(Legend)来看，分别是不同的基因，应该对应于数据的`Gene`列。

根据上面的对应关系，我们就可以粘贴数据，选择参数了，如下表：

<img src="image/singlebarplot_form.png" width="100%" style="display: block; margin: auto;" />


得到结果，如下：

<img src="image/singlebarplot_result.png" width="100%" style="display: block; margin: auto;" />


1. 可以右键下载 png 图。
2. 可以点击按钮下载 PDF 格式的图。
3. 可以下载绘图脚本。
4. 可以分享绘制结果。
5. 如果你登录了，可以分享你的绘图过程（包括数据和参数）。

## 堆积柱状图 {#stackbarplot}

假设有个数据集如下：

```
ID	Gene	Expression
Dlang	BOLD	36.22
Dlang	PG1	29.93
Dlang	PG1+BOLD	49.42
FCC	BOLD	21.26
FCC	PG1	15.73
FCC	PG1+BOLD	24.35
```

如果想绘制一个堆积柱状图，如下，

<img src="image/stackbarplot.png" width="100%" style="display: block; margin: auto;" />


怎么操作呢？

首先看下对应关系：

1. 图中横轴标题是`ID`，有 2 个柱子标记了`Dlang`和`FCC`。回看数据集，这个信息来源于数据的`ID`列。
2. 图中纵轴标题是`Expression`，仔细看下，是数值的累加，应该对应于数据的`Expression`列。
3. 每个柱子都由 3 块不同颜色的长方形组成，对应图例(Legend)来看，分别是不同的基因，应该对应于数据的`Gene`列。

根据上面的对应关系，我们就可以粘贴数据，选择参数了，如下表：

<img src="image/stackbarplot_form.png" width="100%" style="display: block; margin: auto;" />

粘贴一个数据框，设置这 3 个必填参数（把数据中的列分配到不同的轴或映射到不同的属性），点击提交，就可以获得上面的结果。

<img src="image/stackbarplot_result.png" width="100%" style="display: block; margin: auto;" />



## 百分比堆积柱状图 {#stackfillbarplot}

假如我们的数据可以计算其相对含量，那我们改一个参数`Bar placement`从`Stack`变为`Fill`，就可以出现百分比堆积柱状图。

<img src="image/fillbarplot_form.png" width="100%" style="display: block; margin: auto;" />


结果如下

<img src="image/fillbarplot_result.png" width="100%" style="display: block; margin: auto;" />

## 并排柱状图 {#dodgebarplot}



<img src="image/dodgebarplot_form.png" width="100%" style="display: block; margin: auto;" />

修改同一个参数`Bar placement`从`Fill`变为`Dodge`，并通过`Variable order`修改柱子的排列顺序，可以获得如下的结果：


<img src="image/dodgebarplot_result.png" width="100%" style="display: block; margin: auto;" />

## 分面柱状图 {#facetbarplot}

也可以通过设置`Facet variable`绘制分面的柱状图，所有修改过的参数都用黄色高亮显示，参数和结果见下图：


<img src="image/facet_barplot.png" width="100%" style="display: block; margin: auto;" />

<!--chapter:end:07.barplot.Rmd-->

# Scatter plot {#scatterplot}

散点图页面: [点击我](https://www.bic.ac.cn/BIC/#/analysis?page=b%27MTI%3D%27&tool_type=tool)

## 分组散点图绘制 {#scatterplotgroup}

假设有下面一组差异基因数据（基因的名字列没有展示），前两列显示的是表达倍数差异，第三列显示的是基因的分组信息。表头可以是任意合法的字符串，列的顺序也没有限制。



```
##   log2FoldChange_X log2FoldChange_Y  Set_C
## 1            2.091            0.269 Diff_0
## 2           -2.645           -1.600 Diff_1
## 3           -1.837           -0.816 Diff_3
## 4            1.230            0.686 Diff_1
## 5           -3.785           -1.180 Diff_2
## 6           -1.877           -0.956 Diff_3
```

用这个数据绘制散点图，应该怎么做呢？

按下图粘贴数据、点击 `Check Data`，选择参数

<img src="image/scatterplot_parameter1.png" width="100%" style="display: block; margin: auto;" />

点击提交，获得结果

<img src="image/scatterplot_result1.png" width="100%" style="display: block; margin: auto;" />


这个图有 2 个问题：

1. 图例里面多了一个 NA，说明我们的分组有一个或多个数据为空。这个可以在 Excel 中查看，如下图

<img src="image/excel_data_filter_NA.png" width="100%" style="display: block; margin: auto;" />

2. 紫色的点覆盖了其它颜色的点，掩盖住了信息。

这个怎么解决呢？

### 给点设置透明色 {#pointcoloralpha}

单独给第一个点设置颜色，给透明度看看效果。

为了保持颜色统一，我们通过[取色器](https://mp.weixin.qq.com/s/76fodQ0Wg3xLm403wcghUw)获得这些颜色。

第一张图是设置第一个颜色为透明色，第二个颜色是正常颜色，后面的颜色设置没有展示，也都是正常颜色。

<img src="image/scatterplot_alpha.png.png" width="100%" style="display: block; margin: auto;" /><img src="image/scatterplot_alpha16jinzhi.png" width="100%" style="display: block; margin: auto;" />

为了方便设置颜色的顺序，这里首先选择了`Color variable order`，也顺便把 NA 值的数据给过滤掉了；然后设置了 5 个颜色，如图，第一个颜色明显的浅很多。

<img src="image/scatterplot_variableorder_color.png" width="100%" style="display: block; margin: auto;" />


提交后获得结果如下，从图中可以看到确实 `Diff_0`组的点盖住了其它点，那能不能调下顺序，把`Diff_0`组的点调到最下面呢？

<img src="image/scatterplot_alpha5.png" width="100%" style="display: block; margin: auto;" />


### 控制不同组的点绘制的顺序 {#pointcoloralphaorder}

绘图时默认每个组绘制的顺序取决于组第一次出现的顺序，如我们示例数据`Diff_0`是第 1 条，则这个组的点出现在图的最上面，覆盖其它点；然后是`Diff_1`, `Diff_3`, `Diff_2`, `Diff_4`。如果你想让`Diff_0`出现在最底部，把第一行数据后移，保证前面的行中`Diff_1`, `Diff_3`, `Diff_2`, `Diff_4`都出现过 1 次。这是一个方法。


不过我们对程序做了更新，可以通过`Color variable order`来控制点的绘制顺序，与图例的顺序保持一致。图例中第一组点出现在最上面，然后是第二、三、四组点。

在`Color variable order`下拉框中，按顺序选择`Diff_1`, `Diff_2`, `Diff_3`, `Diff_4`, `Diff_0`，最终效果如下图：

<img src="image/scatterplot_colororder.png" width="100%" style="display: block; margin: auto;" />


然后点击提交，看到不一样的模式出来了。`Diff_1`, `Diff_2`, `Diff_3`, `Diff_4` 4 组的模式呈现了出来。`Diff_0`放到了最下面。

<img src="image/scatterplot_legendorder.png" width="100%" style="display: block; margin: auto;" />

### 通过分面解决点的重合 {#facetpointcoloralphaorder}

有时如果你不知道数据是不是被覆盖了，怎么办？

我们也可以设置分面，看下每一组数据的分布规律，再决定绘制顺序。

黄色高亮的参数是我们设置的参数，如下图：

<img src="image/scatter_facet_parameter.png" width="100%" style="display: block; margin: auto;" />

点击提交后，看结果，整体分布模式与把`Diff_0`放在最下面出现的分布模式是一致的。

<img src="image/scatter_facet.png" width="100%" style="display: block; margin: auto;" />

<!--chapter:end:08.scatterplot.Rmd-->

# Waiting for modification

1. ~~boxplot的宽矩阵格式调整或去掉~~
2. ~~volcano的status variable order增加placeholder或改名；增加一个输入框，标记基因~~
3. pheatmap图例过长超出图形下边界

<!--chapter:end:10.Todolist.Rmd-->

