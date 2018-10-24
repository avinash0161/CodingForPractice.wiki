# Comparison Based Sorting
* **Insertion Sort**
  * In place i.e. no extra space needed
  * `for(i from 1 to n)`
    `{ `
       `Take A[i] and put it in the correct place in A[0] to A[i-1]  `
    `}`
  * O(n^2)

* **Selection Sort**
  * In place
  * `for(i=0; i<n; i++)`
    `{`
      `Find the minimum from A[i] to A[n-1] and swap it with A[i].`
    `}`
  * O(n^2)

* **QuickSort**
  * In place
  * `QuickSort(A, first, last)`    
`     {`      
`       if(first<last)`        
`       {`     
`          split_point = split(A, first, last);  // A[last] reaches its correct place that is the split point in split() function`         
`         QuickSort(A, first, split_point-1);`       
`          QuickSort(A, split_point + 1, last);`      
`       }`      
`     }`       

  * Any pair of numbers in the array gets compared at most once during quick-sort. Hence, worst case becomes O(n^2). But in average case, it is O(nlogn).
  * To have average case runtimes, we should choose better pivots. eg: median of 3,5 etc. OR random element as pivot.
  * To have less procedure call overhead, we can use insertion sort etc. when the size of array becomes less than a threshold.

* **MergeSort **
   * Not in place. Requires array
   * O(nLogn)

***

### Best Case that can be achieved by Comparison based sorting

* Any comparison based sorting method can be represented as a binary decision tree where each node is comparison between two indices. We go left if first index is lower than second and right otherwise. As for n elements, there can be n! permutations, one of which represents the actual sorted array, the number of leaves in this tree is n!. The depth of the tree is the minimum number of comparisons needed in worst case. The smallest depth of a tree with n! nodes is (log n!) which is theta(n log n). So, with comparison based sorting at least theta(n log n) comparisons must be made. Therefore, heapsort and mergesort are asymptotically optimal. However, it must be noted that these algorithms may make more comparisons than necessary.

***

# Questions:
**1. Counting the number of inversions in a list of numbers OR Find the number of intersections of line.**    
Ans. Do mergeSort and during the process, record all instances where the numbers in the right array is smaller than the number in the left array. In principle, we can use any sorting algorithm to count inversions.
Mergesort works particularly nicely.