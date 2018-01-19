看情况：
* n不大(可以入ram)，pick被call很多次：binary search
* n很大(不能入ram)：reservoir sampling

Complexity

|Solution | initialization | pick() | space |
|---|---|---|---|
BS | O(nlog) | O(logn) | O(n) |
RS | O(1) | O(n) | O(1) |

### BS
```Java
class Solution {

    List<int[]> list; 
    Random random;
    public Solution(int[] nums) {
        random = new Random();
        list = new ArrayList<>();
        for(int i = 0; i < nums.length; i++){
            list.add(new int[]{nums[i], i});
        }
        
        Collections.sort(list, (a, b) ->{
            return Integer.compare(a[0], b[0]);
        });
    }
    
    public int pick(int target) {
        int left = bsFirstGreater(target - 1);
        int right = bsFirstGreater(target);
        
        return list.get(random.nextInt(right - left) + left)[1];
    }
    
    private int bsFirstGreater(int num){
        int start = 0, end = list.size() - 1;
        while(start + 1 < end){
            int mid = start + (end - start) / 2;
            if(list.get(mid)[0] > num){
                end = mid;
            }else{
                start = mid;
            }
        }
        
        if(list.get(start)[0] > num) return start;
        if(list.get(end)[0] > num) return end;
        return list.size();
    }
}
```
### RS
易错点：蓄水池中应该是所有candidates(本题是等于target的nums), 而不是所有数字。
```Java
class Solution {

    int[] nums;
    Random random;
    public Solution(int[] nums) {
        random = new Random();
        this.nums = nums;
    }
    
    public int pick(int target) {
        int idx = -1;
        int count = 0;
        for(int i = 0; i < nums.length; i++){
            if(target == nums[i]){
                count++;
                if(random.nextInt(count) == 0){
                    idx = i;
                }
            }
        }
        
        return idx;
    }
}
```