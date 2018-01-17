以下写法不用把单拿出来的再放入results中了。
```Java
class Solution {
    public List<Interval> merge(List<Interval> intervals) {
        LinkedList<Interval> results = new LinkedList<>();
        
        Collections.sort(intervals, (a, b)->{
            return a.start - b.start;
        });
        
        for(Interval interval : intervals){
            if(results.isEmpty() || results.getLast().end < interval.start){
                results.add(interval);
            }else{
                results.getLast().end = Math.max(interval.end, results.getLast().end);
            }
        }
        
        return results;
    }
}
```