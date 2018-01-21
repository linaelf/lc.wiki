### DP, O(n*n*m), O(m*n)
f[i, j]: 前i个split成j个的min largest sum

Init: f[0][0] = 0, f[k][0]=Integer.MAX_VALUE (前k个分成0个不可能)

f[i, j] = min{ max{ f[i - k, j - 1], sum[i - k + 1, i]} }, 其中i - k >= j - 1
```Java
class Solution {
    public int splitArray(int[] nums, int m) {
        if(nums == null || nums.length < m){
            return Integer.MAX_VALUE;
        }
        
        int n = nums.length;
        int[] sum = new int[n + 1];
        for(int i = 1; i <= n; i++){
            sum[i] = sum[i - 1] + nums[i - 1];
        }
        int[][] dp = new int[n + 1][m + 1];
        for(int i = 1; i <= n; i++){
            dp[i][0] = Integer.MAX_VALUE;
        }
        
        for(int i = 1; i <= n; i++){
            for(int j = 1; j <= Math.min(m, i); j++){
                dp[i][j] = Integer.MAX_VALUE;
                for(int k = 1; i - k >= j - 1; k++){
                    dp[i][j] = Math.min(dp[i][j], Math.max(dp[i - k][j - 1], sum[i] - sum[i - k]));
                }
            }
        }
        
        return dp[n][m];
    }
}
```
### Binary Search (值域) O(nlog(sum(nums))), O(1)
判断guess可行否，用greedy，O(n)

```Java
class Solution {
    public int splitArray(int[] nums, int m) {
        if(m < 1) return 0;
        if(nums == null || nums.length < m) return 0;
        
        int start = Integer.MIN_VALUE, end = 0;
        for(int num : nums){
            start = Math.max(start, num);
            end += num;
        }
        
        while(start + 1 < end){
            int guess = start + (end - start) / 2;
            if(canDo(nums, m, guess)){
                end = guess;
            }else{
                start = guess;
            }
        }
        
        if(canDo(nums, m, start)) return start;
        return end;
    }
    
    private boolean canDo(int[] nums, int m, int guess){
        int subsum = 0;
        for(int i = 0; i < nums.length; i++){
            if(subsum + nums[i] <= guess){
                subsum += nums[i];
                continue;
            }
            
            i--;
            m--;
            if(m == 0) return false;
            
            subsum = 0;
        }
        
        return true;
    }
}
```
