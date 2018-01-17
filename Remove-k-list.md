Remove k digits
Corner case:
1.	S is negative
2.	K >= s
3.	升序：1234, k=2
4.	有0：10423

```Java
class Solution {
    public String removeKdigits(String s, int k) {
        if(k >= s.length()){
            return "0";
        }
        
        Stack<Character> stack = new Stack<>();
        for(int i = 0; i < s.length(); i++){
            char c = s.charAt(i);
            while(k > 0 && !stack.isEmpty() && stack.peek() > c){
                stack.pop();
                k--;
            }
            
            stack.push(c);
        }
        
        for(; k > 0 && !stack.isEmpty(); k--){
            stack.pop();
        }
        
        StringBuilder sb = new StringBuilder();
        while(!stack.isEmpty()){
            sb.append(stack.pop());
        }
        
        sb.reverse();
        int start = 0;
        for(; start < sb.length() && sb.charAt(start) == '0'; start++);
        String result = sb.substring(start).toString();
        return result.length() == 0 ? "0" : result;
    }
}
```
自己写stack，好处：维护一个char数组+一个top指针更简单高效，且可以直接转换为string。
```Java
class Solution {
    public String removeKdigits(String num, int k) {
        if(k >= num.length()){
            return "0";
        }
        
        int n = num.length();
        char[] stack = new char[n];
        int top = -1;
        
        for(int i = 0; i < n; i++){
            char c = num.charAt(i);
            while(k > 0 && top > -1 && stack[top] > c){
                k--;
                top--;
            }
            stack[++top] = c;
        }
        
        // remove extra
        if(k > 0){
            top -= Math.min(top + 1, k);
        }
        
        // find start not '0'
        int start = 0;
        for(;start <= top && stack[start] == '0'; start++);
        
        return start > top ? "0" : new String(stack, start, top - start + 1);
    }
}
```