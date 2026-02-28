Given two sorted arrays arr1[] and arr2[] of size n and m and a number x, find the pair whose sum is closest to x and the pair has an element from each array. In the case of multiple closest pairs return any one of them.

Note : In the driver code, the absolute difference between the sum of the closest pair and x is printed.

Examples:
```
Input : arr1[] = [1, 4, 5, 7], arr2[] = [10, 20, 30, 40], x = 32
Output : [1, 30]
Explanation:The closest pair whose sum is closest to 32 is [1, 30] = 31.
```
```
Input : arr1[] = [1, 4, 5, 7], arr2[] = [10, 20, 30, 40], x = 50 
Output : [7, 40] 
Explanation: The closest pair whose sum is closest to 50 is [7, 40] = 47.
```
Constraints:
1 ≤ arr1.size(), arr2.size() ≤ 105
1 ≤ arr1[i], arr2[i] ≤ 109
1 ≤ x ≤ 109


```cpp

class Solution {
  public:
    vector<int> findClosestPair(vector<int> &arr1, vector<int> &arr2, int x) {
         int n = arr1.size();
        int m = arr2.size();
        
        int i = 0;
        int j = m - 1;
        
        vector<int> pair(2,0);
        
        int minDifference = INT_MAX;
        
        while(i<n && j>=0)
        {
            int pairSum = arr1[i] + arr2[j];
            int difference = pairSum - x;
            if(abs(difference)< minDifference)
            {
                minDifference = abs(difference);
                pair[0] = arr1[i];
                pair[1] = arr2[j];
            }
            if(difference > 0)
            {
                j--;
            }
            else
            {
                i++;
            }
        }
        
        return pair;
    }
};
```

