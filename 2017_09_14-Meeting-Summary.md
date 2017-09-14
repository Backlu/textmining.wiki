```
predefined的重點提示字: Ida看完整篇簡總會議記錄後訂出來的三類key words
Domain關鍵字: 用NLP的方法extract的key words

1. jieba有沒有斷錯的？
  - 特別是predefined的重點提示字

2. TF-IDF
  - 每一個 predefined的重點提示字的TF, IDF, TFIDF, 排名, 
  - TFIDF找出來的前N個Domain關鍵字
  - 用TF, IDF 畫scatter plot

3. word2vec
  - predefined的重點提示字相似的字, & 關聯性
  - Domain關鍵字相似的字, & 關聯性

4. k-means
  - 分群後是否有意義

5. 分群, LDA / k-means
  - 用word2vec計算組間組內差距驗證分群的好壞, ex:計算F值(組間/組內), 並觀察F值vs. K的變化, 是否可以挑到一個最好的K? (K：分群的數目)
 
```
 



