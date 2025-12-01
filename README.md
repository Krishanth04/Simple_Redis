# Coding project: Simple_Redis
Trying to make a simple Redis using the Book: Build_Your_Own_Redis 2th edition
This project will give a good understand and grasp two fundamental skill:
    1. Network programming
    2. Data strucure

Redis is a popular choise for a in memory key-value store for caching. 
It supports any of the data structures, hash, list or sorted set. It is refered to as a 
data structure server or DSS as i am going to refer to as going forward .

As i read the book and try to implement the DSS i will take breif notes or state important 
facts from each and every chapter. 

"*" Is used for important concept
"+" is used for pros
"-" is used for cons

## chapter 2: Socket Programming
    * TCP bytes treams and protocols
A "message" can be of objects like a string, structs or list. There needs to be a way
to differentiate them using only binary. Serializatlion is the process of creating a mapping from object to bytes. Deserialization is from bytes to objects. 

C10K problem: is a problem of accepting 10'000 or $10^3$ concurrent request. This was
a problem that was proposed by Dan Kegel in 1999. At that time each router had a storage of 2GB
and one Gb of ethernet card (1000 Mb/s of internet connection). For 10'000 concurrent users, the
memory they each had would be 200KB (2000Mb / 10'000), and the network bandwidth would be 100Kbit each client. This was enough for that period of time. Threads were assigned to each client for processing, this would work if there was around maybe 100 clients, but not when its increased with a total of 100 times more.

    * Event-based concurrency with event loops