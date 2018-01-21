LIS的follow up。对每个数A[i]，求其count of LIS，要iterate其之前的所有数A[j]，如果A[j] < A[i],那么计算candidate LIS就是A[j]开始再加上A[i]。如果这个LIS length比以往的大，那么update LIS的length和count；如果长度相等，LIS length不变，但是A[i]的count要加上此处的A[j]的count。需要知道A[j]处的length of LIS, 和count of LIS。所以需要2个状态。

len[i]: ends with A[i], LIS length
count[i]: ends with A[i], count of LIS

init: 
len[0] = 1
count[0] = 1

result: sum{count[i]}, with len[i]=maxLen

```Java
class Solution {
    public int findNumberOfLIS(int[] nums) {
        if(nums == null || nums.length == 0) return 0;
        
        int n = nums.length;
        int[] len = new int[n];
        int[] count = new int[n];
        
        len[0] = 1;
        count[0] = 1;
        
        int maxLen = 1;
        for(int i = 1; i < n; i++){
            len[i] = 1;
            count[i] = 1;
            for(int j = i - 1; j >= 0; j--){
                if(nums[j] < nums[i]){
                    int clen = len[j] + 1;
                    if(clen == len[i]){
                        count[i] += count[j];
                    }else if(clen > len[i]){
                        len[i] = clen;
                        count[i] = count[j];
                    }
                }
            }
            
            maxLen = Math.max(maxLen, len[i]);
        }
        
        int result = 0;
        for(int i = 0; i < n; i++){
            if(maxLen == len[i]){
                result += count[i];
            }
        }
        
        return result;
    }
}
```