
# RegEx# 


* Find Near words {1,50} specifying min and max distance between words here at least 1 and at most 50:-
* \b(word1|word2|word3)(?:\W+\w+){1,50}?\W+(word1|word2|word3)\b
* Find Near %words% multiline:-
* \b(.\*word1.\*|word2|word3)(?:\W+\w+){1,50}?\W+(.\*word1.\*|word2|word3)\b
* Source: https://www.regular-expressions.info/near.html

# Javas (not script) regex builder , used to see how to replace parts of string after building regex
* https://www.regexplanet.com/advanced/java/index.html