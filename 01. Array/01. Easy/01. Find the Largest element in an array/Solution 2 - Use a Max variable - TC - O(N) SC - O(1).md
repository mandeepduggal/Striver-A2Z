## **Solution2: Using a max variable**

### **Intuition:**

We can maintain a max variable that will update whenever the current value is greater than the value in the max variable.

### **CODE:**
```JS

c
class Solution {
    /**
    * @param number[] arr

    * @returns number
    */
    largest(arr) {
        // code here
        let max = arr[0];
        for(let i=1; i< arr.length;i++){
            if (arr[i] > max){
                max = arr[i];
            }
        }
        return max;
    }
}


```