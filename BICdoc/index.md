--- 
title: "BIC: Bioinformatics intelligent cloud-platform"
author: 
- "Chen Tong"
- "New address: http://www.ehbio.com/Cloud_Platform/front/"
- "Old address (ImageGP): http://www.ehbio.com/ImageGP/"
- "chent@nrc.ac.cn"
date: "2021-05-06"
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


### 修改热图和注释颜色

<img src="image/heatmapColor.png" width="100%" style="display: block; margin: auto;" />

<img src="image/previewWhiteBlueHeatmap.png" width="100%" style="display: block; margin: auto;" />



五一假期了，来一点趣味性的。热图就是把数字转成颜色，我们去网上拿一张五一的图片，转成矩阵，存储到`wuyi.txt`文件。然后就可以用我们的热图工具或其它工具进行定制自己的“五一快乐了”。

<img src="image/wuyiData.png" width="100%" style="display: block; margin: auto;" />

隐去横轴和纵轴的标记，图例按说也应该隐去的，不过热图通常用不到这个功能，这里就不去改代码了，直接用起来。颜色自己随意设置。

<img src="image/wuyiParameter1.png" width="100%" style="display: block; margin: auto;" />

结果出来了。多个颜色的版本。那么以后自己拿到某个图觉得分辨率低或颜色配色不喜欢，也可以拿来自己配色了。

<img src="image/wuyiPreview1.png" width="32%" style="display: block; margin: auto;" /><img src="image/wuyiPink.png" width="32%" style="display: block; margin: auto;" /><img src="image/wuyiRedGreen.png" width="32%" style="display: block; margin: auto;" /><img src="image/wuyiSpectral.png" width="32%" style="display: block; margin: auto;" />

### 调整聚类分支的顺序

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

# Waiting for modification

1. ~~boxplot的宽矩阵格式调整或去掉~~
2. ~~volcano的status variable order增加placeholder或改名；增加一个输入框，标记基因~~
3. pheatmap图例过长超出图形下边界

<!--chapter:end:10.Todolist.Rmd-->

