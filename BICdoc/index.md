--- 
title: "BIC: Bioinformatics intelligent cloud-platform"
author: 
- "Chen Tong"
- "New address: http://www.ehbio.com/Cloud_Platform/front/"
- "Old address (ImageGP): http://www.ehbio.com/ImageGP/"
- "chent@nrc.ac.cn"
date: "2021-04-29"
documentclass: article
site: bookdown::bookdown_site
---





# Overview of BIC {-}

Data visualization plays crucial roles in illustrating results and sharing knowledge among researchers. Though many types of visualization tools are widely used, most of which require enough coding experiences or designed for specialized usages. Here, we present ImageGP, a generalized visualization platform which has been running for nearly 4 years and serving 222,643 visits from all over the world. ImageGP supports generalized plots like lines, bars, scatters, boxes, sets, heatmaps and histograms with up to 40 parameters to meet versatile requirements. ImageGP also contains specialized plots like volcano plot, functional enrichment plot, ChIP-binding profiles and single-cell marker-genes plot for more quickly usages. Each tool of ImageGP contains 1 to 6 demos showing input data formats and parameter combinations. ImageGP is specially optimized for commonly used data matrix formats as inputs and could generate publish-ready plots in multiple formats like PDF, PPTX by just two-clicks. 

Input data would be first format checked and required information would be filled in drop-down menu for selection to avoid typo errors. Pasting data tables larger than 1 Mb to text-area of web pages normally would freeze the web browsers. Then the file uploading and management module is developed and uploaded files could be selected and part of contents could be previewed when plotting. The R codes used to generate each plot could be downloaded for reproducible research. Professional users could also tailor the codes for in-depth customization. ImageGP supports data visualization for wet-lab experiment results as well as various types of omics results like scRNA-seq, metagenome, RNA-seq, metabolome with a broad range of users. 

ImageGP is freely accessible at http://www.ehbio.com/Cloud_Platform/front/#/. R package with all codes, documentations and demo files are also available in the GitHub repository (https://github.com/Tong-Chen/ImageGP).

**How to cite?**

ImagGP has served 267,964 individual visits since year 2017 (https://www.revolvermaps.com/livestats/5nn5d3nw217/ ). Searching  www.ehbio.com/ImageGP (old version web sites) in Google Scholar shows that ImageGP has been cited by 160 academic articles in biology fields, including 108 citations since 2020.

Searching www.ehbio.com/Cloud_Platform/front in Google Scholar show that BIC has been cited by 3 academic articles since 2021. 


Some citation words for references:

1. The bubble plots of GO analysis, bar plots, scatterplots, and boxplots were plotted using on-line imageGP (http://www.ehbio.com/ImageGP/) <https://www.nature.com/articles/s41467-020-20713-z>.
2. All plots were generated using www.ehbio.com/ImageGP. <https://advances.sciencemag.org/content/5/3/eaau7887>.
3. Moreover, after downloading the correlative data of TXT les, we employed visual hierarchical cluster analysis to show the heatmap and volcano plot of AR and no rejection samples via ImageGP (http://www.ehbio.com /ImageGP/index.php/Home/Imdex/index.html) <https://www.researchsquare.com/article/rs-34209/latest.pdf>.
4. Scatter plots were graphed by ImageGP (http://www.ehbio.com/
ImageGP). <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7541017/>










<!--chapter:end:index.Rmd-->

# 箱线图Boxplot {#boxplot}

## 无代码绘制基因表达箱线图 {#geneexprboxplot}

给定一个基因表达矩阵和样本分组信息，如何绘制样品整体表达箱线图、单个或多个基因表达箱线图。

* [ehbio.simplier.DESeq2.normalized.rlog.xls]("data/ehbio.simplier.DESeq2.normalized.rlog.xls")
* [sampleFile.txt]("data/sampleFile.txt")


```
##                id untrt_N61311 untrt_N052611 untrt_N080611 untrt_N061011
## 1 ENSG00000109906     5.268665      5.226571      5.085428      5.994250
## 2 ENSG00000112936     8.629499      8.533432      9.712791      8.362987
## 3 ENSG00000152583     6.986655      7.415962      7.198043      7.247240
## 4 ENSG00000096060     8.746695      8.907472      9.345941      8.370004
## 5 ENSG00000226715     8.958724      7.380031      4.706040      4.919761
## 6 ENSG00000002933     9.763474      8.725505      6.187768      6.895360
##   trt_N61311 trt_N052611 trt_N080611 trt_N061011
## 1   9.185347    8.890379    8.364767    9.573464
## 2  11.981758   10.559710   11.824015   10.842183
## 3  10.578523   10.301892   10.031654   10.565346
## 4  11.915752   12.050505   11.573491   11.709942
## 5   8.968624    7.848349    4.628991    4.829325
## 6  10.116160    8.948490    5.869693    7.194362
```


```
##            Samp conditions individual
## 1  untrt_N61311      untrt     N61311
## 2 untrt_N052611      untrt    N052611
## 3 untrt_N080611      untrt    N080611
## 4 untrt_N061011      untrt    N061011
## 5    trt_N61311        trt     N61311
## 6   trt_N052611        trt    N052611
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

# Waiting for modification

1. ~~boxplot的宽矩阵格式调整或去掉~~
2. ~~volcano的status variable order增加placeholder或改名；增加一个输入框，标记基因~~
3. 

<!--chapter:end:10.Todolist.Rmd-->

