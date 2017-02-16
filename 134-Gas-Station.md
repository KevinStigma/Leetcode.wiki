### Description   
There are N gas stations along a circular route, where the amount of gas at station i is gas[i].
You have a car with an unlimited gas tank and it costs cost[i] of gas to travel from station i to its next station (i+1). You begin the journey with an empty tank at one of the gas stations.
Return the starting gas station's index if you can travel around the circuit once, otherwise return -1.

There are 3 solutions for this problem:  
1. Enumeration with brute force. The complexity is O(n^2).  
2. Firstly, compute the surplus gas list for each station by gas[i]-cost[i], and we define each element of surplus list as s[i]. Then we can find some ideas by simulating the process:
   Assuming we start our journey at station 0, and in the station k, we find the sumed surplus gas is below zero  (s[0]+s[1]+....s[k]<0, it means that we can't drive the car from station 0 to station k). From the result s[0]+s[1]+...+s[k]<0, we can find that the s[j]+s[j+1]+....+s[k]<0 (i<j<k) as well. It means that the stations from i to k can't be served as the start station for travelling the circuit once, and we must select our start position from index k+1.
   If the sum of surplus list is larger than zero or equal zero, we can say that we can find a start station to travel the circus once, otherwise it can't be. This is obvious. But how to find the start index?     
   Assuming we find a start index k, s[k]+s[k+1]+...+s[size-1]>=0 and s[0]+s[1]+...+s[k-1]<0, but the sum of surplus list is larger than zero or equal zero(s[0]+s[1]+...+s[size-1]>=0), then 
   