Corner case: 
1. Number leading 0
2. number overflows int
```Java
class Solution {
    public List<String> addOperators(String num, int target) {
        List<String> results = new LinkedList<>();
        if(num == null || num.length() == 0){
            return results;
        }
        
        dfs(num, target, 0, 0, "", results);
        
        return results;
    }
    
    private void dfs(String num, int target, long sum, long pre, String current, List<String> results){
        if(num.length() == 0){
            if(sum == target){
                results.add(current);
            }
            return;
        }
        
        for(int i = 0; i < num.length(); i++){
            String part1 = num.substring(0, i + 1);
            if(part1.length() > 1 && part1.charAt(0) == '0'){
                return;
            }
            
            long val = Long.valueOf(part1);
            if(val > Integer.MAX_VALUE){
                return;
            }
            
            String part2 = num.substring(i + 1);
            if(current.length() == 0){
                dfs(part2, target, val, val, part1, results);
                continue;
            }
            
            dfs(part2, target, sum + val, val, current + "+" + part1, results);
            dfs(part2, target, sum - val, -val, current + "-" + part1, results);
            dfs(part2, target, (sum - pre) + (pre * val), pre * val, current + "*" + part1, results);
        }
    }
}
```