# Jacard係数を利用した類似度計算の実装(java)
## org.apache.commons.text.similarity.JaccardSimilarity 
Download Apache Commons Text.
https://commons.apache.org/proper/commons-text/download_text.cgi

eclipseの場合,JARの関連付けは、Build Path -> Add External Archives. 

コマンドラインからのjavac,jreでの関連付けの方法は忘れた  
`(javac -classpath ~/lib/commons-text-1.4.jarみたいな感じ？)`
 [org.apache.commons.text.similarity.JaccardSimilarity ](https://commons.apache.org/proper/commons-text/apidocs/org/apache/commons/text/similarity/JaccardSimilarity.html)より、
###サンプルコード
`Double	apply(CharSequence left, CharSequence right)`
とあるので、左右にCharSeruenceをいれれば両者の類似度が得られる。CharSequenceはStirng型で構わない。

	import org.apache.commons.text.similarity.JaccardSimilarity;

	public class JaccardTest { 

	public static void main(String[] args) {
  		
		JaccardSimilarity jacc = new JaccardSimilarity();
		Jaccard jacc = new Jaccard();
		String str1 = "I love you much";
		String str2 = "I hate you little";
		System.out.println( jacc.apply(t1, t2));

		}

	}


## 簡易な実装

単語が個別にArraylistに格納されているとして、AllayListのretainAllを使用し、共通集合を取り出す。
日本語なら前処理に形態素解析が必要か。

    ArrayList<String> setA = new HashSet<String>();
    ArrayList<String> = new HashSet<String>();
    setA.add("ABC"); setA.add("DEF"); setA.add("GHI");setB.add("ABC");
    setB.add("DEF"); setB.add("JKL");
    float similarity = 0f;
    ArrayList<String> setC = new ArrayList<String>(hashA);
    hashC.retainAll(hashB);//共通集合
    if(hashA.size() + hashB.size() >= 0 && hashC.size() >= 0 ) {
        similarity = (float)hashC.size() / (float)(hashA.size()+hashB.size()) *2;
    } 
    return similarity;`
