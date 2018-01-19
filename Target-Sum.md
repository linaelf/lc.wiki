### backtrack
```Java
class Solution {
    public int findTargetSumWays(int[] nums, int S) {
        if(nums == null || nums.length == 0){
            return 0;
        }
        
        return helper(nums, 0, S);
    }
    
    private int helper(int[] nums, int start, int S){
        if(start == nums.length){
            if(S == 0){
                return 1;
            }else{
                return 0;
            }
        }
        
        return helper(nums, start + 1, S + nums[start]) 
             + helper(nums, start + 1, S - nums[start]);
    }
}
```
### DP
dp[i][j]表示前i个的sum为j的count。但是j可能为负数，因此把j+sum，这样j的范围从[-sum, +sum]变成[0, 2 * sum]。

dp[i][j] = dp[i - 1][j + A(i)] + dp[i - 1][j - A(i)];

初始化一般考虑dp[0][k],dp[k][0]。前0个的sum只能为0+sum，其他值都不可能。前k个为0 dp过程中可以计算。

```Java
class Solution {
    public int findTargetSumWays(int[] nums, int S) {
        if(nums == null || nums.length == 0){
            return 0;
        }
        
        int n = nums.length, sum = 0;
        for(int i = 0; i < n; i++){
            sum += nums[i];
        }
        
        if(S > sum || S < -sum){
            return 0;
        }
        
        int[][] dp = new int[n + 1][2 * sum + 1];
        dp[0][sum] = 1;
        for(int i = 1; i <= n; i++){
            for(int j = 0; j < 2 * sum + 1; j++){
                dp[i][j] += (j >= nums[i - 1] ? dp[i - 1][j - nums[i - 1]] : 0);
                dp[i][j] += (j + nums[i - 1] < 2 * sum + 1 ? dp[i - 1][j + nums[i - 1]] : 0);
            }
        }
        
        return dp[n][S + sum];
    }
}
```