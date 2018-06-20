便携式网络图形（Portable Network Graphics，PNG）是一种无损压缩的位图图形格式，支持索引、灰度、RGB三种颜色方案以及Alpha通道等特性。PNG的开发目标是改善并取代GIF作为适合网络传输的格式而不需专利许可，所以被广泛应用于互联网及其他方面上。

### 特性

* 支持256色调色板技术以产生小体积文件
* 最高支持24位真彩色图像以及8位灰度图像。
* 支持Alpha通道的透明/半透明特性。
* 支持图像亮度的Gamma校准信息。
* 支持存储附加文本信息，以保留图像名称、作者、版权、创作时间、注释等信息。
* 使用无损压缩。
* 渐近显示和流式读写，适合在网络传输中快速显示预览效果后再展示全貌。
* 使用CRC防止文件出错。
* 最新的PNG标准允许在一个文件内存储多幅图像。
***

PNG用来存储灰度图像时，灰度图像的深度可多到16位，存储彩色图像时，彩色图像的深度可多到48位，并且还可存储多到16位的α通道数据。PNG使用从LZ77派生的无损数据压缩算法。
PNG文件格式保留GIF文件格式的下列特性：

* 使用彩色查找表或者叫做调色板可支持256种颜色的彩色图像。
* 流式读/写性能(streamability)：图像文件格式允许连续读出和写入图像数据，这个特性很适合于在通信过程中生成和显示图像。
* 逐次逼近显示(progressive display)：这种特性可使在通信链路上传输图像文件的同时就在终端上显示图像，把整个轮廓显示出来之后逐步显示图像的细节，也就是先用低分辨率显示图像，然后逐步提高它的分辨率。
* 透明性(transparency)：这个性能可使图像中某些部分不显示出来，用来创建一些有特色的图像。
* 辅助信息(ancillary information)：这个特性可用来在图像文件中存储一些文本注释信息。
* 独立于计算机软硬件环境。
* 使用无损压缩。

PNG文件格式中要增加下列GIF文件格式所没有的特性：

* 每个像素为48位的真彩色图像。
* 每个像素为16位的灰度图像。
* 可为灰度图和真彩色图添加α通道。
* 添加图像的γ信息。
* 使用循环冗余码(cyclic redundancy code，CRC)检测损害的文件。
* 加快图像显示的逐次逼近显示方式。
* 标准的读/写工具包。
* 可在一个文件中存储多幅图像。

### 文件结构

PNG图像格式文件(或者称为数据流)由一个8字节的PNG文件署名(PNG file signature)域和按照特定结构组织的3个以上的数据块(chunk)组成。

PNG定义了两种类型的数据块，一种是称为关键数据块(critical chunk)，这是标准的数据块，另一种叫做辅助数据块(ancillary chunks)，这是可选的数据块。关键数据块定义了4个标准数据块，每个PNG文件都必须包含它们，PNG读写软件也都必须要支持这些数据块。虽然PNG文件规范没有要求PNG编译码器对可选数据块进行编码和译码，但规范提倡支持可选数块。

#### (1) PNG文件署名域

8字节的PNG文件署名域用来识别该文件是不是PNG文件。该域的值是：

> 十进制数	137	80	78	71	13	10	26	10

> 十六进制数	89	50	4e	47	0d	0a	1a	0a


十六进制 | 含义
-|-
89 |	用于检测传输系统是否支持8位的字符编码（8 bit data），用以减少将文本文件被错误的识别成PNG文件的机会，反之亦然。
50 4E 47 |	PNG每个字母对应的ASCII，让用户可以使用文本编辑器查看时，识别出是PNG文件。
0D 0A |	DOS风格的换行符（CRLF）。用于DOS-Unix数据的换行符转换。
1A	| 在DOS命令行下，用于阻止文件显示的文件结束符。
0A |	Unix风格的换行符（LF）。用于Unix-DOS换行符的转换。

#### (2) 数据块的结构

每个数据块都由表6-07所示的的4个域组成。

名称 | 字节数 | 说明 |
-|-|-
Length(长度) |	4字节	| 指定数据块中数据域的长度，其长度不超过
(231－1)字节
Chunk | Type Code(数据块类型码) |	4字节 |	数据块类型码由ASCII字母(A-Z和a-z)组成
Chunk Data(数据块数据) |	可变长度| 存储按照Chunk Type Code指定的数据
CRC(循环冗余检测)	| 4字节	| 存储用来检测是否有错误的循环冗余码

CRC(cyclic redundancy check)域中的值是对Chunk Type Code域和Chunk Data域中的数据进行计算得到的。CRC具体算法定义在ISO 3309和ITU-T V.42中，其值按下面的CRC码生成多项式进行计算：CRC(cyclic redundancy check)域中的值是对Chunk Type Code域和Chunk Data域中的数据进行计算得到的。CRC具体算法定义在ISO 3309和ITU-T V.42中，其值按下面的CRC码生成多项式进行计算：

> x^32+x^26+x^23+x^22+x^16+x^12+x^11+x^10+x^8+x^7+x^5+x^4+x^2+x+1
### 
PNG定义了两种类型的数据块：一种是PNG文件必须包含、读写软件也都必须要支持的关键块（critical chunk）；另一种叫做辅助块（ancillary chunks），PNG允许软件忽略它不认识的附加块。这种基于数据块的设计，允许PNG格式在扩展时仍能保持与旧版本兼容。

关键数据块中有4个标准数据块：

* 文件头数据块IHDR（header chunk）：包含有图像基本信息，作为第一个数据块出现并只出现一次。而且一个PNG数据流中只能有一个文件头数据块。
  文件头数据块由13字节组成。
* 调色板数据块PLTE（palette chunk）：必须放在图像数据块之前。它包含有与索引彩色图像((indexed-color image))相关的彩色变换数据，它仅与索引彩色图像有关，而且要放在图像数据块(image data chunk)之前。真彩色的PNG数据流也可以有调色板数据块，目的是便于非真彩色显示程序用它来量化图像数据，从而显示该图像。
* 图像数据块IDAT（image data chunk）：存储实际图像数据。PNG数据允许包含多个连续的图像数据块。
* 图像结束数据IEND（image trailer chunk）：放在文件尾部，表示PNG数据流结束。

除了表示数据块开始的IHDR必须放在最前面， 表示PNG文件结束的IEND数据块放在最后面之外，其他数据块的存放顺序没有限制。

####  辅助数据块

PNG文件格式规范制定的10个辅助数据块是：

(1) 背景颜色数据块bKGD(background color)。

(2) 基色和白色度数据块cHRM(primary chromaticities and white point)。所谓白色度是指当R＝G＝B＝最大值时在显示器上产生的白色度。

(3) 图像γ数据块gAMA(image gamma)。

(4) 图像直方图数据块hIST(image histogram)。

(5) 物理像素尺寸数据块pHYs(physical pixel dimensions)。

(6) 样本有效位数据块sBIT(significant bits)。

(7) 文本信息数据块tEXt(textual data)。

(8) 图像最后修改时间数据块tIME (image last-modification time)。

(9) 图像透明数据块tRNS (transparency)。

(10) 压缩文本数据块zTXt (compressed textual data)。
 

> [PNG](http://dev.gameres.com/Program/Visual/Other/PNGFormat.htm)

> [PNG Wiki](https://zh.wikipedia.org/wiki/PNG)

> [PNG 官方站](http://www.libpng.org/pub/png/)