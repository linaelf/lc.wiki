```Java
class Solution {
    public List<String> removeInvalidParentheses(String s) {
        List<String> results = new ArrayList<>();
        if(s == null || s.length() == 0){
            results.add("");
            return results;
        }
        
        dfs(s, 0, 0, results, '(', ')');
        return results;
    }
    
    private void dfs(String s, int pos, int lastPos, List<String> results, char left, char right){
        int count = 0;
        for(int i = pos; i < s.length(); i++){
            char c = s.charAt(i);
            if(c == left){
                count++;
            }else if(c == right){
                count--;
            }
            
            if(count < 0){
                // need remove
                for(int j = i; j >= 0 && j >= lastPos; j--){
                    if(s.charAt(j) == right){
                        if(j == 0 || s.charAt(j - 1) != right){
                            dfs(s.substring(0, j) + s.substring(j + 1), i, j, results, left, right);
                        }
                    }
                }
                return;
            }
        }
        
        if(count >= 0){
            String reversed = new StringBuilder(s).reverse().toString();
            if(left == ')'){
                results.add(reversed);
            }else{
                dfs(reversed, 0, 0, results, right, left);
            }
        }
    }
}
```