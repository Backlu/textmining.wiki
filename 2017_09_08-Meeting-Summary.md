```  
1. 找key words使用的工具：  
  - jieba  
  - tf-idf  
  
2. 找關聯字詞：  
  - 目前幾乎都用word2vec, apriori比較少用  
  - word2vec效率跟效果都比apriori好很多  
  - 使用word2vec需要大量的文章, 使用上可以先將各種面向的文章分類
  
3. 最終產出的詞典分為兩種
  - 產業辭典: 確保jieba能正確斷詞
  - 商業辭典: Domain key words

4. Ontology建立流程：
  a. 先人工建立第一版商業詞典
  b. 找大量文章, 斷詞後review是否有斷不好的字詞, 將正確的字詞加入產業辭典, 反覆review更新產業辭典
  c. 用tf-idf將關鍵字排序, 再透過人工review的方式將新的字詞加入商業辭典 
  d. 如果文章數量/關鍵字詞數量太多時, 有時也會利用word2vec先將關鍵字分群, 再透過人工review的方式加入商業辭典
  e. 通常新詞的量要夠大, 才會被tf-idf/word2vec找到, 如何在新詞跟出現的時候就立刻抓出來還需要進一步研究

```  








```