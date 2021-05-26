--- 
title: "BIC: Bioinformatics intelligent cloud-platform"
author: 
- "Chen Tong"
- "New address: http://www.ehbio.com/Cloud_Platform/front/"
- "Old address (ImageGP): http://www.ehbio.com/ImageGP/"
- "chent@nrc.ac.cn"
date: "2021-05-26"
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
3. Moreover, after downloading the correlative data of TXT les, we employed visual hierarchical cluster analysis to show the heatmap and volcano plot of AR and no rejection samples via ImageGP (http://www.ehbio.com/ImageGP/index.php/Home/Imdex/index.html) <https://www.researchsquare.com/article/rs-34209/latest.pdf>.
4. Scatter plots were graphed by ImageGP (http://www.ehbio.com/
ImageGP). <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7541017/>










<!--chapter:end:index.Rmd-->

# Boxplot 箱线图 {#boxplot}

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

# Heatmap 热图  {#heatmap}

热图是很常见的图形展示方式，在[◾图形解读系列 | 给你5个示例，你能看懂常用热图使用吗？](https://mp.weixin.qq.com/s/ykp1q7CiyTL2PCK5PuNyzw)有详细描述。

热图基本原则是用颜色代表数字，让数据呈现更直观、对比更明显。常用来表示不同样品组代表性基因的表达差异、不同样品组代表性化合物的含量差异、不同样品之间的两两相似性。实际上，任何一个表格数据都可以转换为热图展示。

热图通过将数据矩阵中的各个值按一定规律映射为颜色展示，利用颜色变化来可视化比较数据。当应用于数值矩阵时，热图中每个单元格的颜色展示的是行变量和列变量交叉处的数据值的大小；若行为基因，列为样品，则是对应基因在对应样品的表达值；若行和列都为样品，展示的可能是对应的两个样品之间的相关性。

**注意**：正因为热图应用如此之广，又可以表示很多种不同类型数据。解读热图时不要先入为主，直接就给其定性为表达热图、相关性热图；而是要想看图例、横轴、纵轴，结合图形标题一起解读。


## 基因表达热图绘制 {#geneexprheatmap}

使用的绘图数据是`DESeq2`标准化后的表达矩阵 [ehbio.simplier.DESeq2.normalized.rlog.xls](data/ehbio.simplier.DESeq2.normalized.rlog.xls)。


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

# Waiting for modification

1. ~~boxplot的宽矩阵格式调整或去掉~~
2. ~~volcano的status variable order增加placeholder或改名；增加一个输入框，标记基因~~
3. pheatmap图例过长超出图形下边界

<!--chapter:end:10.Todolist.Rmd-->

