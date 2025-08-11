## **Solution1: Sorting**
### **Intuition:**

We can sort the array in ascending order, hence the largest element will be at the last index of the array.

### **CODE:**
```JS
class Solution {
    /**
    * @param number[] arr

    * @returns number
    */
    largest(arr) {
        // code here
        arr.sort((a,b) => a-b);
        return arr[arr.length-1];
    }
}

```

TC - O(n*(log(n)))
SC - O(n)