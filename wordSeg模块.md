## 功能简介

该模块处理分词和检索，输入一段文本和一个关键词，可以查找该词是否在该文本中出现。

## 模块使用

项目的starter.py中已经提供了一个调用示例，使用步骤如下：

首先应导入wordSeg模块，在CoreSource目录下。
调用函数wordSeg.do_tts(file_path, file_format)。

模块包含两个函数，详细说明如下：

`do_cut`是调用结巴分词的函数，只是多封装了一层，具体调用的是搜索引擎模式。
- sentence：输入参数，是所需要分词的片段，utf-8或GBK编码的字符串。
- seg_list：输出参数，是分出的词语列表，generator。

`do_search`是检索函数，遍历分词列表generator，找到关键词在文段中是否有匹配。
- seg_list：输入参数，词列表，List或generator，只要是python能处理迭代的结构都可，词元素是string。
- word：输入参数，关键词，string。

## 计划任务
- 增加形参使其能够选择性处理检索和文本分析的分析需要

