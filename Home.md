**DISTRIBUTE COMPUTING**

Distribute computing simply means functionality which utilises many different computers to complete it’s functions.

The best example is google itself.

Looking simply at the web searching - google uses a server farm to execuite it’s processing :

There are a set of server responsible for fetching pages from the internet and crawling through the various pages and following links.
There are a set of server which get ‘read’ the text on the pages and try to categorise the content - i.e. understand in broad terms what the page is about - and build indexes.
There are a set of servers which take your input, work out what your question is about and search the indexes finding those pages which are a match.
There are a set of servers which actually display the web pages, and display the results in the relevant ordering.
Most large volume web sites will have a multi server architecture; I know Facebook does, and I would imagine that twitter, Snapchat, instagram and many others have multiple machines sharing processing between them. I would imagine Quora is a multi server plaform too.


https://www.tutorialspoint.com/Distributed-Systems

Also known as distributed computing and distributed databases, a distributed system is a collection of independent components(code) located on different machines that share messages with each other in order to achieve common goals.

for example for calculator

for add 
addserver1 addserver2 addserver3 addserver4

for sub 
subserver1 subserver2 subserver3 subserver4

for the expression : (3+3)-3

1.here it will handle more request so that we can achieve scalability 

2.their is no single point of failure If addserver1 fails then remaining 3 server will take care
