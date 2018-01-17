```Java
class Solution {
    public String multiply(String num1, String num2) {
        if(num1 == null || num2 == null) return "";
        if(num1.length() == 0 || num2.length() == 0) return "";
        
        int m = num1.length(), n = num2.length();
        int[] result = new int[m + n];
        
        for(int i = 0; i < m; i++){
            for(int j = 0; j < n; j++){
                int a = Integer.valueOf(num1.charAt(m - 1 - i) + "");
                int b = Integer.valueOf(num2.charAt(n - 1 - j) + "");
                
                int rpos = result.length - 1 - i - j;
                int sum = result[rpos] + a * b;
                result[rpos] = sum % 10;
                result[rpos - 1] += sum / 10;
            }
        }
        
        StringBuilder sb = new StringBuilder();
        for(int i = 0; i < result.length; i++){
            if(sb.length() == 0 && result[i] == 0){
                continue;
            }
            
            sb.append(result[i]);
        }
        
        return sb.length() == 0 ? "0" : sb.toString();
    }
}
```