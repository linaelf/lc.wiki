```Java
class Solution {
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        int n = numCourses;
        int[] order = new int[n];
        
        if(n <= 0) return order;
        
        int[] degrees = new int[n];
        for(int[] prereq : prerequisites){
            degrees[prereq[0]]++;
        }
        
        for(int i = 0; i < n; i++){
            // find course with degree as 0
            int course = -1;
            for(int j = 0; j < n; j++){
                if(degrees[j] == 0){
                    course = j;
                    degrees[j] = -1;
                    break;
                }
            }
            
            System.out.println(course);
            if(course == -1){
                return new int[0];
            }
            
            // add course to order
            order[i] = course;
            
            // decrease next level's degree
            for(int[] prereq : prerequisites){
                if(prereq[1] == course){
                    degrees[prereq[0]]--;
                }
            }
        }
        
        return order;
    }
}
```