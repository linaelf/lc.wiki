```Java
class Solution {
    public double myPow(double x, int n) {
        if(x == 0){
            return 0;
        }
        
        if(x == 1 || n == 0){
            return 1;
        }
        
        if(n == Integer.MIN_VALUE){
            x = Math.abs(x);
            if(x == 1) return 1;
            if(x > 1) return 0;
            if(x < 1) return Double.POSITIVE_INFINITY;
        }
        
        if(n < 0){
            x = 1 / x;
            n = -n;
        }
        
        double half = myPow(x, n / 2);
        return (n % 2 == 0) ? half * half : x * half * half;
    }
}
```