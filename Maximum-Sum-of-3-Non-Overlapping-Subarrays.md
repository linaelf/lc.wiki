3个non-overlapping, 最快的就是先fix中间那个，再分别用O(1)的方式得到左右的值。

O(n), O(n).

```Java
class Solution {
    public int[] maxSumOfThreeSubarrays(int[] nums, int k) {
        if(nums == null || nums.length < 3 || k < 1 || 3 * k > nums.length){
      return new int[]{-1,-1,-1};
    }
    
    int n = nums.length;
    System.out.println(Integer.MIN_VALUE);
    
    // construct k sum array
    int[] ksum = new int[n - k + 1];
    int sum = 0;
    for(int i = 0; i < n; i++){
      sum += nums[i];
      if(i >= k){
        sum -= nums[i - k];
      }
      
      if(i + 1 >= k){
        ksum[i + 1 - k] = sum;
      }
    }
    
    // construct start id of left-k max array
    int[] leftMaxId = new int[n];
    int max = ksum[0], maxId = 0;
    for(int i = 1; i <= n - 3 * k; i++){
      if(ksum[i] > max){
        maxId = i;
        max = ksum[i];
      }
      
      leftMaxId[i] = maxId;
    }
    
    // construct start id of right-k max array
    int[] rightMaxId = new int[n];
    max = ksum[n - k];
    maxId = n - k;
    rightMaxId[n - k] = n - k;
    for(int i = n - k - 1; i >= 2 * k; i--){
      if(ksum[i] > max){
        max = ksum[i];
        maxId = i;
      }
      rightMaxId[i] = maxId;
    }
    
    // find max sum group
    int[] result = new int[3];
    int maxSum = Integer.MIN_VALUE;
    for(int i = k; i <= n - 2 * k; i++){
      int l = leftMaxId[i - k];
      int r = rightMaxId[i + k];
      int s = ksum[l] + ksum[i] + ksum[r];
      if(s > maxSum){
        result[0] = l;
        result[1] = i;
        result[2] = r;
        maxSum = s;
      }
    }
    
    return result;
    }
}
```