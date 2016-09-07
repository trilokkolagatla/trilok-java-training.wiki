Description:
The Levenshtein distance between two words is the minimum number of single-character edits (insertions, deletions or substitutions) required to change one word into the other.This is also called as Edit Distance algorithm.
It is a metric string based on distance. This implementation uses dynamic programming approach to solve the complex problem and this is best to get the optimal solution.The time complexity of this algorithm is O(m*N).This is calculated based on the length of string.The below thing gives us the algorithm used for levenshtein distance of the string.There are normalized ,weighed and damerau types of levenshtein when talking about combinations in our algorithm.
``` java
     import info.debatty.java.stringsimilarity.*;
     public class MyApp {
     public static void main (String[] args) {
     Logger logger = LoggerFactory.getLogger(Dicecoefficient2.class);
        Levenshtein l = new Levenshtein();
        logger.info(l.distance("My string", "My $tring"));
    }
}
```
#Pratical Use
