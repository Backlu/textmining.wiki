實作natural annotation + lda的關鍵字抽取
 
Reference Paper: 基于自然标注信息和隐含主题模型的无监督文本特征抽取
http://jcip.cipsc.org.cn/CN/Y2015/V29/I6/141
 這篇Paper跟我們一樣focus在某個主題(計算機學報), 並嘗試用LDA的方法找到術語和慣用短語這兩類key words/key phrases.  最後有跟單純算詞頻比較, 可以找到這個主題內較有意義的特徵詞語(術語和慣用短語)

Sample Code:
https://github.com/Backlu/textmining/blob/master/unsupervised_text_feature_extraction.ipynb