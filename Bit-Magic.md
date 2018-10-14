1. http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetTable
2. https://www.geeksforgeeks.org/bits-manipulation-important-tactics/
3. https://www.hackerearth.com/practice/basic-programming/bit-manipulation/basics-of-bit-manipulation/tutorial/

***

Number of set bits -> while (x!=0) { x = x & (x-1)}

x-1 flips all the bits till (including) the rightmost set bit. 

***

a+b = a^b + 2(a&b)

***

Swap two numbers -> a = a^b; b = b^a; a= a^b;

***

Flip the bits of number -> (Have number with all set bits) ^ number


***
