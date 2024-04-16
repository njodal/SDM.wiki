This project implements many type of [Sparse Distributed Memory](https://en.wikipedia.org/wiki/Sparse_distributed_memory).

# References

## Types
* [Integer Sparse Distributed Memory](https://digitalcommons.memphis.edu/cgi/viewcontent.cgi?article=1041&context=ccrg_papers)
  * this is a special case where integer are used instead of bits
  * [Integer SDM, analisys and results](https://d1wqtxts1xzle7.cloudfront.net/66381088/j.neunet.2013.05.00520210420-16574-rj1dqo-libre.pdf?1618981368=&response-content-disposition=inline%3B+filename%3DInteger_sparse_distributed_memory_Analys.pdf&Expires=1712547913&Signature=N6RxaDDg5vr0L0QWTWoKZ5f~-U0c4E-0CqdspVnYL3tTwbhJcWydcq6pMD-Ve0GQlAC0PQne4MUShv0yysBz~Ghug3DJewwovU8bcbmp2u3XhbWSBBBqQ~ay0v8XXImvaF3y9Z5A5sixFtrNb5UrfOWF8XNnmrGjiehkZ54WEKva5WwsVY9LN7KEuGkTlRxR9Ra~n953MVlK3V1G6u9tHpeglnv9wMDUvi4ITK8IusbMSPkcfMBIv~44fmt-psrQ~0Pm~2aJBwu6ZHqy--NT7QaTPOBCfKjmF6lIxgONWIiOphQDIwU09ND7L5ik5y6BQtJI364OGT~SjY4j48Oyvg__&Key-Pair-Id=APKAJLOHF5GGSLRBV4ZA) its a follow up paper from same authors

* Arithmetic SDM
  * [Robot Navigation Using a Sparse Distributed Memory](https://www.academia.edu/66152980/Robot_navigation_using_a_sparse_distributed_memory) describes pretty well this SDM variation specially suited for storage images
  * [Sparse Distributed Memories for On-Line Value-Based Reinforcement Learning](https://link.springer.com/content/pdf/10.1007/978-3-540-30115-8_33.pdf) also uses integers instead of bit
  * [Parallel implementation of a SDM using a GPU for vision-based robot navigation](http://www.aedie.org/eeej/webrevista/articulos/num2/209-rodrigues.pdf) details how to implemented it in a GPU

## Usages
* [Assis - Cicerone Robot With Visual Obstacle Avoidance Using a Stack of Odometric Data](https://www.iaeng.org/IJCS/issues_v45/issue_1/IJCS_45_1_26.pdf)
  * uses an 'arithmetic SDM' to store images along a path in order to later let the vehicle replicate the path

### SDM to store images
* [Assessing a sparse distributed memory using different encoding methods](https://www.academia.edu/88964610/Assessing_a_sparse_distributed_memory_using_different_encoding_methods) discuss how to encode an image to be stored in an SDM
* [Assessing the Performance of SDM-based Robot Navigation with Different Image Processing Techniques](https://www.iaeng.org/IJCS/issues_v39/issue_4/IJCS_39_4_03.pdf) details the kind of prepossessing the image needs and the encoding used


# Encoding
The black magic on successfully using an SDM lays in how to encode the information.

* [SOME METHODS OF ENCODING SIMPLE VISUAL IMAGES FOR USE WITH A SPARSE DISTRIBUTED MEMORY, WITH APPLICATIONS TO CHARACTER RECOGNITION](https://ntrs.nasa.gov/api/citations/19920003218/downloads/19920003218.pdf) presents a clever method to define characters as a set of lines and arcs that can be encoded in an SDM
* [The Spatter Code for Encoding Concepts at Many Levels](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=940f29f161666a673abd79ce80021474cd6118ec)
* [Fully Distributed Representation](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=b68ff3c9a767558cf4d381e4a3aa507505d01957) here Kanerva himself discuss how to store a table of records in an SDM

