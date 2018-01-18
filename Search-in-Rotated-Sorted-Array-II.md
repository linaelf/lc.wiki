nums[mid] 只需要和 nums[start]比较即可判定 mid 的位置。

```Java
class Solution {
    public boolean search(int[] nums, int target) {
        if(nums == null || nums.length == 0) return false;
        
        int start = 0, end = nums.length - 1;
        while(start + 1 < end){
            int mid = start + (end - start) / 2;
            if(nums[mid] == target) return true;
            if(nums[mid] == nums[start]){
                start++;
                continue;
            }
            
            if(nums[mid] < nums[start]){
                if(target > nums[mid] && target <= nums[end]){
                    start = mid;
                }else{
                    end = mid;
                }
            }else{
                if(target >= nums[start] && target < nums[mid]){
                    end = mid;
                }else{
                    start = mid;
                }
            }
        }
        
        if(nums[start] == target){
            return true;
        }
        
        if(nums[end] == target){
            return true;
        }
        
        return false;
    }
}
```