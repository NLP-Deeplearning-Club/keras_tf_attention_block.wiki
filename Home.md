# 关于attention的背景知识

attention是一种用于全局加权的技术,开始的时候出现在encoder-decoder结构中,实际上与其说是一种模型不如说是一种思想.其核心思想就是将全局信息通过加权的方式处理后进入下一层.而其核心的可变化处也就在于如何计算处理出这个权重.本模块只处理二维的数据即(batch_size,time_steps,dim)形状的数据

现如今attention其实已经发展出了多种算法,但其实并没有一个统一的标准说怎样的就算是attention.本人能力有限,水平一般,只能大体上说说自己见过的几种attention.

## attention的结构

如果把attention看作黑盒,那它应该可以看作是这样一个东西:

$$ Attention(Key,Value,Query)=\sum_{i=0}^{time_steps} Similarity(Query,Key_i) \cdot Value_i  $$

其中的参数Key,Value,Query要视情况而定,但总的来说有这样的要求:

+ Query,Value,Key的dim一致
+ 输出的长度为Query的time_step长度

## 相关的资料

+ [Attention based model for 语音识别](https://zhuanlan.zhihu.com/p/28462545)
+ [all you need is attention](https://arxiv.org/pdf/1706.03762.pdf)及[其解析](http://skyhigh233.com/blog/2017/07/21/transformer/)
+ [常见Attention Model（注意力模型）学习总结](http://blog.csdn.net/mpk_no1/article/details/72862348)
+ [self attention 总结](http://pwnote.paperweekly.site/papers/notes/148)
+ [完全图解RNN、RNN变体、Seq2Seq、Attention机制](https://zhuanlan.zhihu.com/p/28054589)
+ [attention的本质](http://www.dataguru.cn/article-12415-1.html)



