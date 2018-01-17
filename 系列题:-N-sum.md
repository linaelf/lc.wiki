2 sum, 2 sum sorted, 2 sum data structure, 2 sum in BST, 3 sum, 3 sum closest, 4 sum, 4 sum II, k sum (positive-DP), k sum II (dfs)
总之，离不开map或者双指针。

4 Sum II

Given four lists A, B, C, D of integer values, compute how many tuples (i, j, k, l) there are such that A[i] + B[j] + C[k] + D[l]is zero.
思路：两个list视为一个，变成2 sum of 2 lists。List大小为平均m，O(m^2), O(m^2)
```Java
class Solution {
 public int fourSumCount(int[] A, int[] B, int[] C, int[] D) {
  if (A == null || B == null || C == null || D == null) {
   return 0;
  }

  Map < Integer, Integer > sumMap = new HashMap < > ();
  for (int i = 0; i < A.length; i++) {
   for (int j = 0; j < B.length; j++) {
    int sum = A[i] + B[j];
    sumMap.put(sum, sumMap.getOrDefault(sum, 0) + 1);
   }
  }

  int count = 0;
  for (int i = 0; i < C.length; i++) {
   for (int j = 0; j < D.length; j++) {
    int sum = C[i] + D[j];
    if (sumMap.containsKey(-sum)) {
     count += sumMap.get(-sum);
    }
   }
  }

  return count;
 }
}


