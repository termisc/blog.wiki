# Jacard係数を利用した類似度計算の実装(java)
## org.apache.commons.text.similarity.JaccardSimilarity 
Download Apache Commons Text.
https://commons.apache.org/proper/commons-text/download_text.cgi

eclipseの場合,JARの関連付けは、Build Path -> Add External Archives. 

コマンドラインからのjavac,jreでの関連付けの方法は忘れた `(javac -classpath ~/lib/commons-text-1.4.jarみたいな感じ？)`
 [org.apache.commons.text.similarity.JaccardSimilarity ](https://commons.apache.org/proper/commons-text/apidocs/org/apache/commons/text/similarity/JaccardSimilarity.html)より、

`Double	apply(CharSequence left, CharSequence right)`
とあるので、左右にCharSeruenceをいれれば両者の類似度が得られる。CharSequenceはStirng型で構わない。

## 簡易な実装



