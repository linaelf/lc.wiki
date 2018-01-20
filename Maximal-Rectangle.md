bars长度为n+2,左右两边各加一个guard 0，这样就不用check empty stack了。

```Java
class Solution {
    public int maximalRectangle(char[][] matrix) {
        if(matrix == null || matrix.length == 0) return 0;
        
        int m = matrix.length, n = matrix[0].length;
        int[] bars = new int[n + 2];
        
        int maxArea = 0;
        for(int i = 0; i < m; i++){
            // construct current bars
            for(int j = 0; j < n; j++){
                bars[j + 1] = matrix[i][j] == '0' ? 0 : bars[j + 1] + 1;
            }
            
            // iterate bars to find max area
            Stack<Integer> stack = new Stack<>();
            stack.push(0);
            for(int j = 1; j <= n + 1; j++){
                if(bars[j] >= bars[stack.peek()]){
                    stack.push(j);
                }else{
                    // new area determined
                    int height = bars[stack.pop()];
                    int width = j - stack.peek() - 1;
                    maxArea = Math.max(maxArea, height * width);
                    j--;
                }
            }
        }
        
        return maxArea;
    }
}
```