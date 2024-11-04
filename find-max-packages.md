Welcome to the amazon wiki!
 /**
    given an costs array, we can construct a package, each has at most 2 items, return maximum number of package
    has same cost
    example 1 
    cost = [2,1,3]
    return = 2
    explaination
    cost    package               number of package
    1        [1]                         1
    2        [2]                         1
    3        [1,2],[3]                   2      this is the maximun number of package
    
     1. build counter (SC is O(2000)) 
    2. loop thru counter for each count is not 0
        if count != 0
            save (idx1, count1)
            save (idx1+idx1, count1/2)
            loop thru the rest count right after curCount
            save (idx1 + idx2, Min(count1, count2)
        loop thru map,get max value
        return ans
    TC is O(n + m*m + m*m) n is length of input, m is length of counter
    OC is O(m*m + m)
     */
    public static void main(String[] args) {
        System.out.println("Hello LeetCoder");
        int[] costs = new int[] {1,3,2};
        System.out.println(findMaxNumberOfPackage(costs) == 2);
        costs = new int[] {1};
        System.out.println(findMaxNumberOfPackage(costs) == 1);
        costs = new int[] {4,5,10,3,1,2,2,2,3};
        System.out.println(findMaxNumberOfPackage(costs) == 4);
        costs = new int[] {1,1,1,2,2,4};
        System.out.println(findMaxNumberOfPackage(costs) == 3);
         costs = new int[] {10,2,5};
        System.out.println(findMaxNumberOfPackage(costs) == 1);
    }

    public static int findMaxNumberOfPackage(int[] costs) {
        HashMap<Integer, Integer> counter = new HashMap<>();
        for(int cost : costs) {
            counter.put(cost, counter.getOrDefault(cost, 0) + 1);
        }

        int[][] counterArr = new int[counter.size()][2];
        int idx = 0;
        for(int cost : counter.keySet()) {
            counterArr[idx][0] = cost;
            counterArr[idx][1] = counter.get(cost);
            idx++;
        }

        int ans = 0;
        counter = new HashMap<>();
        for(int i = 0; i<counterArr.length; i++) {
            int costI = counterArr[i][0];
            int packageI = counterArr[i][1];
            counter.put(costI, counter.getOrDefault(costI, 0) + packageI);
            ans = Math.max(ans, counter.get(costI));
            counter.put(costI * 2, counter.getOrDefault(costI * 2, 0) + (packageI/2));
            ans = Math.max(ans, counter.get(costI * 2));

            for(int j = i + 1; j<counterArr.length; j++) {
                int costJ = counterArr[j][0];
                int packageJ = counterArr[j][1];
                counter.put(costI + costJ, counter.getOrDefault(costI + costJ, 0) + Math.min(packageJ, packageI));
                ans = Math.max(ans, counter.get(costI + costJ));
            }
        }

        return ans;
    }