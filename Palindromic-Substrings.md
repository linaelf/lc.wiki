```Java
class Solution {
    public int countSubstrings(String s) {
        if(s == null) return 0;
        
        int count = 0;
        for(int i = 0; i < s.length(); i++){
            count += count(s, i, i);// center is current char
            count += count(s, i, i + 1);// center is current + next char pair
        }
        
        return count;
    }
    
    private int count(String s, int i, int j){
        int n = s.length();
        int count = 0;
        while(i >= 0 && j < n){
            if(s.charAt(i--) != s.charAt(j++)) break;
            count++;
        }
        
        return count;
    }
}
```