# 📊 Arrays

## 🟢 Category: Easy

---

## 🔍 Problem 1: Find the Largest Element in an Array

### **Solution 1: Sorting Approach**

**Complexity:**

- **Time Complexity:** O(n log n)
- **Space Complexity:** O(1)

```cpp
class Solution {
  public:
    int largest(vector<int> &arr) {
        sort(arr.begin(),arr.end());
        return arr[arr.size() - 1];
    }
};
```

### **Solution 2: Single Pass (Optimal)**

**Complexity:**

- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

```cpp
class Solution {
  public:
    int largest(vector<int> &arr) {
        int max = INT_MIN;
        for(int i = 0; i < arr.size(); i++) {
            if(arr[i] > max) {
                max = arr[i];
            }
        }
        return max;
    }
};
```

---

## 🔍 Problem 2: Find Second Smallest and Second Largest Element in an Array

### **Finding Second Largest**

#### **Solution 1: Sorting Approach**

**Complexity:**

- **Time Complexity:** O(n log n)
- **Space Complexity:** O(1)

```cpp
class Solution {
  public:
    int getSecondLargest(vector<int> &arr) {
        int largest = - 1;
        int secondLargest = -1;
        sort(arr.begin(),arr.end());
        for(int i = arr.size() - 1; i > 0; i--) {
            if(arr[i] != arr[i - 1]) {
                secondLargest = arr[i - 1];
                return secondLargest;
            }
        }
        return secondLargest;
    }
};
```

#### **Solution 2: Two Pass with Max**

**Complexity:**

- **Time Complexity:** O(2n)
- **Space Complexity:** O(n)

```cpp
class Solution {
  public:
    int getSecondLargest(vector<int> &arr) {
        int largest = - 1;
        int secondLargest = -1;

        for(int i = 0; i < arr.size(); i++) {
            largest = max(largest, arr[i]);
        }

        for(int i = 0; i < arr.size(); i++) {
            if(arr[i] == largest) {
                continue;
            }
            else {
                secondLargest = max(secondLargest,arr[i]);
            }
        }
        return secondLargest;
    }
};
```

#### **Solution 3: Two Pass**

**Complexity:**

- **Time Complexity:** O(2n)
- **Space Complexity:** O(1)

```cpp
class Solution {
  public:
    int getSecondLargest(vector<int> &arr) {
        int largest = - 1;
        int secondLargest = -1;

        for(int i = 0; i < arr.size(); i++) {
            if(arr[i] > largest) {
                largest = arr[i];
            }
        }

        for(int i = 0; i < arr.size(); i++) {
            if(arr[i] > secondLargest && arr[i] < largest) {
                secondLargest = arr[i];
            }
        }

        return secondLargest;
    }
};
```

#### **Solution 4: Single Pass (Optimal)**

**Complexity:**

- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

```cpp
class Solution {
  public:
    int getSecondLargest(vector<int> &arr) {
        int largest = arr[0];
        int secondLargest = -1;
        for(int i = 0; i < arr.size(); i++) {
            if(arr[i] > largest) {
                secondLargest = largest;
                largest = arr[i];
            }
            else if (arr[i] > secondLargest && arr[i] != largest) {
            secondLargest = arr[i];
            }
        }
        return secondLargest;
    }
};
```

---

### **Finding Second Smallest**

#### **Solution 1: Sorting Approach**

**Complexity:**

- **Time Complexity:** O(n log n)
- **Space Complexity:** O(1)

```cpp
class Solution {
  public:
    vector<int> minAnd2ndMin(vector<int> &arr)
    {
    vector<int> ans;
    int smallest = -1;
    int secondSmallest = -1;

    sort(arr.begin(), arr.end());

    for (int i = 0; i < arr.size(); i++)
    {
        if ((i + 1 < arr.size()) && (arr[i] != arr[i + 1]))
        {
            secondSmallest = arr[i + 1];
            break;
        }
    }


    if (secondSmallest != -1)
    {
        ans.push_back(arr[0]);
        ans.push_back(secondSmallest);
    }
    else
    {
        ans.push_back(-1);
    }

    return ans;
    }
};
```

#### **Solution 2: Two Pass (Optimal)**

**Complexity:**

- **Time Complexity:** O(2n)
- **Space Complexity:** O(1)

```cpp
vector<int> minAnd2ndMin(vector<int> &arr)
    {
    vector<int> ans;
    int smallest = arr[0];
    int secondSmallest = INT_MAX;
    for (int i = 0; i < arr.size(); i++)
    {
        if (arr[i] < smallest)
        {
            smallest = arr[i];
        }
    }

    for (int i = 0; i < arr.size(); i++)
    {
        if (arr[i] < secondSmallest && arr[i] != smallest)
        {
            secondSmallest = arr[i];
        }
    }

    if (secondSmallest == INT_MAX)
    {
        ans.push_back(-1);
    }
    else
    {
        ans.push_back(smallest);
        ans.push_back(secondSmallest);
    }
    return ans;
    }
```

---

## 🔍 Problem 3: Check if an Array is Sorted

### **Solution: Single Pass**

**Complexity:**

- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

```cpp
class Solution {
 public:
   bool isSorted(vector<int> &arr)
   {
   for (int i = 0; i < arr.size(); i++)
   {
       if ((i + 1 < arr.size()) && arr[i] > arr[i + 1])
       {
           return false;
       }
   }
   return true;
   }
};
```

---

## 📈 Complexity Analysis Summary

| Problem             | Optimal Time | Optimal Space | Approach    |
| ------------------- | ------------ | ------------- | ----------- |
| **Largest Element** | O(n)         | O(1)          | Single Pass |
| **Second Largest**  | O(n)         | O(1)          | Single Pass |
| **Second Smallest** | O(2n)        | O(1)          | Two Pass    |
| **Is Sorted**       | O(n)         | O(1)          | Single Pass |
