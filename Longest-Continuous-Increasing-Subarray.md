易错点：严格升序时，没有记录maxLen。所以每次能走一步就记录一次maxLen.
```Java
class Solution {
    public int findLengthOfLCIS(int[] nums) {
        if(nums == null || nums.length == 0){
            return 0;
        }
        
        int maxLen = 1;
        for(int i = 0, j = 0; j < nums.length; j++){
            maxLen = Math.max(maxLen, j - i + 1);
            
            if(j + 1 < nums.length && nums[j + 1] > nums[j]){
                continue;
            }
            
            i = j + 1;
        }
        
        return maxLen;
    }
}
```