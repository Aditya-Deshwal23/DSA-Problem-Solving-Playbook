# Next Greater Element (Monotonic Stack)

## Problem
Given an array `arr[]`, find the **next greater element** for every element.  
The next greater element is the **first element on the right which is greater than the current element**.  
If no greater element exists, return `-1`.

---

## Example

Input:
arr = [4, 5, 2, 25]

Output:
[5, 25, 25, -1]

Explanation:
4 → 5  
5 → 25  
2 → 25  
25 → -1  

---

# When to Use This Pattern
Use **Next Greater Element / Monotonic Stack** when:

- nearest greater element required
- nearest smaller element required
- next greater/smaller to left or right
- span problems (Stock Span)
- monotonic increasing/decreasing sequence
- histogram problems
- temperature / stock price problems

Keywords:
- "nearest"
- "next"
- "previous"
- "first greater"
- "first smaller"

---

# Approach 1 — Brute Force

### Idea
For each element, scan right side and find first greater element.

### Steps
- loop i from 0 to n-1
- loop j from i+1 to n-1
- if arr[j] > arr[i] → store answer
- if none found → -1

### Time Complexity
O(n²)

### Space Complexity
O(n)

### Code
```cpp
#include<iostream>
using namespace std;

int main(){
    int arr[] = {4,5,2,25};
    int n = sizeof(arr)/sizeof(arr[0]);

    int ans[n];

    for(int i=0;i<n;i++){
        ans[i] = -1;
        for(int j=i+1;j<n;j++){
            if(arr[j] > arr[i]){
                ans[i] = arr[j];
                break;
            }
        }
    }

    for(int i=0;i<n;i++)
        cout << ans[i] << " ";
}
Approach 2 — Optimal (Monotonic Stack)
Intuition

We want:

nearest greater
on right side

So we:

traverse from right to left
maintain decreasing stack
remove smaller elements
top becomes next greater
Algorithm

Traverse from right to left:

Pop all elements smaller than current
If stack empty → answer = -1
Else answer = stack.top()
Push current element
Time Complexity

O(n)

Each element pushed once and popped once

Space Complexity

O(n)

Stack + output array

Code
#include<iostream>
#include<stack>
using namespace std;

int main(){
    int arr[] = {4,5,2,25};
    int n = sizeof(arr)/sizeof(arr[0]);

    int ans[n];
    stack<int> st;

    for(int i=n-1;i>=0;i--){

        while(!st.empty() && st.top() <= arr[i]){
            st.pop();
        }

        if(st.empty()) ans[i] = -1;
        else ans[i] = st.top();

        st.push(arr[i]);
    }

    for(int i=0;i<n;i++)
        cout << ans[i] << " ";
}
Why This Works

Stack always maintains:

decreasing order
next greater stays on top

We remove useless smaller elements.

This guarantees nearest greater.

Variations of This Pattern
1. Next Greater Element (Right)

Traverse right → left

2. Previous Greater Element (Left)

Traverse left → right

3. Next Smaller Element

Change condition:

st.top() >= arr[i]
4. Previous Smaller Element

Reverse direction + change condition

Pattern Template
for(int i=n-1;i>=0;i--){
    
    while(!st.empty() && st.top() <= arr[i])
        st.pop();

    if(st.empty()) ans[i] = -1;
    else ans[i] = st.top();

    st.push(arr[i]);
}
Important Observations
Stack stores candidates
smaller elements removed
only useful elements remain
each element processed once
Similar Problems
Stock Span
Daily Temperatures
Next Greater Element II
Previous Greater Element
Largest Rectangle in Histogram
Trapping Rain Water (variant)
Key Takeaway

Whenever problem asks:

nearest greater
nearest smaller
next or previous
first greater

Think Monotonic Stack

give all in single copy paste man to paste in readme

Here’s one single copy-paste block for your README — everything included: when to use, intuition, brute, optimal, TC/SC, template, variations.

Just paste this whole thing:

# Next Greater Element (Monotonic Stack)

## Problem
Given an array `arr[]`, find the **next greater element** for every element.  
The next greater element is the **first element on the right which is greater than the current element**.  
If no greater element exists, return `-1`.

---

## Example
Input:
arr = [4, 5, 2, 25]

Output:
[5, 25, 25, -1]

Explanation:
4 → 5  
5 → 25  
2 → 25  
25 → -1  

---

# When to Use This Pattern
Use **Monotonic Stack / Next Greater Element** when:

- nearest greater element
- nearest smaller element
- next greater to right
- previous greater to left
- span problems (Stock Span)
- monotonic increasing/decreasing
- histogram problems
- temperature / stock problems

Keywords:
- "nearest"
- "next"
- "previous"
- "first greater"
- "first smaller"

---

# Approach 1 — Brute Force

## Idea
For each element, check all elements on the right and find first greater.

## Algorithm
- loop i from 0 to n-1
- loop j from i+1 to n-1
- if arr[j] > arr[i] → store answer
- else return -1

## Time Complexity
O(n²)

## Space Complexity
O(n)

## Code
```cpp
#include<iostream>
using namespace std;

int main(){
    int arr[] = {4,5,2,25};
    int n = sizeof(arr)/sizeof(arr[0]);

    int ans[n];

    for(int i=0;i<n;i++){
        ans[i] = -1;
        for(int j=i+1;j<n;j++){
            if(arr[j] > arr[i]){
                ans[i] = arr[j];
                break;
            }
        }
    }

    for(int i=0;i<n;i++)
        cout << ans[i] << " ";
}
Approach 2 — Optimal (Monotonic Stack)
Intuition

We need nearest greater on right.
Use stack to maintain decreasing order.
Remove smaller elements because they can never be answer.

Traverse from right to left.

Algorithm
Traverse from right to left
Pop all smaller elements
If stack empty → -1
Else stack.top() is answer
Push current element
Time Complexity

O(n)

Each element pushed once and popped once

Space Complexity

O(n)

Stack + output array

Code
#include<iostream>
#include<stack>
using namespace std;

int main(){
    int arr[] = {4,5,2,25};
    int n = sizeof(arr)/sizeof(arr[0]);

    int ans[n];
    stack<int> st;

    for(int i=n-1;i>=0;i--){

        while(!st.empty() && st.top() <= arr[i]){
            st.pop();
        }

        if(st.empty()) ans[i] = -1;
        else ans[i] = st.top();

        st.push(arr[i]);
    }

    for(int i=0;i<n;i++)
        cout << ans[i] << " ";
}
Pattern Template
for(int i=n-1;i>=0;i--){
    
    while(!st.empty() && st.top() <= arr[i])
        st.pop();

    if(st.empty()) ans[i] = -1;
    else ans[i] = st.top();

    st.push(arr[i]);
}
Variations
Next Greater Element (Right)

Traverse right → left

Previous Greater Element (Left)

Traverse left → right

Next Smaller Element

Change condition:

st.top() >= arr[i]
Previous Smaller Element

Reverse direction + change condition

Key Observations
Stack stores useful elements
smaller elements removed
nearest greater stays on top
each element processed once
Similar Problems
Stock Span
Daily Temperatures
Next Greater Element II
Previous Greater Element
Largest Rectangle Histogram
Trapping Rain Water
Key Takeaway

Whenever problem asks:

next greater
previous greater
next smaller
nearest element

Think Monotonic Stack

bro give everyhting what all could be required in an interview and give a bit detailed yrr

Here’s a full interview-ready README for Next Greater Element — detailed, structured, and complete.
You can copy paste everything into your README.

# Next Greater Element (Monotonic Stack)

## Problem Statement
Given an array `arr[]` of size `n`, find the **Next Greater Element (NGE)** for every element.  
The Next Greater Element of an element is the **first greater element on the right side** of that element.  
If no greater element exists, return `-1`.

---

## Example

Input:
arr = [4, 5, 2, 25]

Output:
[5, 25, 25, -1]

Explanation:
4 → next greater = 5  
5 → next greater = 25  
2 → next greater = 25  
25 → no greater element → -1  

---

# Interview Intuition
We need:
- nearest greater element
- on the right side
- for every element

Brute force would compare every element with all elements on right.

This leads to **O(n²)**.

Observation:
If we already know larger elements to the right, we can reuse them.

We maintain a **monotonic decreasing stack**:
- stack keeps only useful greater elements
- remove smaller elements
- top becomes answer

This reduces complexity to **O(n)**.

---

# When to Use This Pattern
Use **Monotonic Stack** when problem contains:

- next greater element
- next smaller element
- previous greater element
- previous smaller element
- nearest greater/smaller
- span problems
- monotonic increasing/decreasing
- histogram problems
- temperature / stock problems

Keywords in interview:
- "nearest"
- "next"
- "previous"
- "first greater"
- "first smaller"

---

# Approach 1 — Brute Force

## Idea
For each element, search right side and find first greater element.

## Algorithm
1. loop i from 0 to n-1
2. set answer[i] = -1
3. loop j from i+1 to n-1
4. if arr[j] > arr[i] → store and break

## Time Complexity
O(n²)

## Space Complexity
O(n)

## Code
```cpp
#include<iostream>
using namespace std;

int main(){
    int arr[] = {4,5,2,25};
    int n = sizeof(arr)/sizeof(arr[0]);

    int ans[n];

    for(int i=0;i<n;i++){
        ans[i] = -1;
        for(int j=i+1;j<n;j++){
            if(arr[j] > arr[i]){
                ans[i] = arr[j];
                break;
            }
        }
    }

    for(int i=0;i<n;i++)
        cout << ans[i] << " ";
}
Approach 2 — Optimal (Monotonic Stack)
Intuition

We traverse from right to left.

We remove smaller elements because:

they cannot be next greater
current element is bigger than them

Stack maintains decreasing order.

Top of stack becomes next greater.

Algorithm
Create empty stack
Traverse from right to left
Pop smaller elements
If stack empty → answer = -1
Else answer = stack.top()
Push current element
Time Complexity

O(n)

Each element:

pushed once
popped once

Total operations = 2n

Space Complexity

O(n)

Stack + output array

Code
#include<iostream>
#include<stack>
using namespace std;

int main(){
    int arr[] = {4,5,2,25};
    int n = sizeof(arr)/sizeof(arr[0]);

    int ans[n];
    stack<int> st;

    for(int i=n-1;i>=0;i--){

        while(!st.empty() && st.top() <= arr[i]){
            st.pop();
        }

        if(st.empty())
            ans[i] = -1;
        else
            ans[i] = st.top();

        st.push(arr[i]);
    }

    for(int i=0;i<n;i++)
        cout << ans[i] << " ";
}
Alternative Implementation (Using Indices)

Useful when we need index-based answers

#include<iostream>
#include<stack>
using namespace std;

int main(){
    int arr[] = {4,5,2,25};
    int n = sizeof(arr)/sizeof(arr[0]);

    int ans[n];
    stack<int> st;

    for(int i=n-1;i>=0;i--){

        while(!st.empty() && arr[st.top()] <= arr[i]){
            st.pop();
        }

        if(st.empty())
            ans[i] = -1;
        else
            ans[i] = arr[st.top()];

        st.push(i);
    }

    for(int i=0;i<n;i++)
        cout << ans[i] << " ";
}
Dry Run

arr = [4,5,2,25]

Start from right:

25 → stack empty → -1 → push 25
2 → 25 > 2 → answer 25 → push 2
5 → pop 2 → 25 > 5 → answer 25 → push 5
4 → 5 > 4 → answer 5 → push 4

Result:
[5,25,25,-1]

Pattern Template
for(int i=n-1;i>=0;i--){

    while(!st.empty() && st.top() <= arr[i])
        st.pop();

    if(st.empty()) ans[i] = -1;
    else ans[i] = st.top();

    st.push(arr[i]);
}
Variations of This Pattern
1. Next Greater Element (Right)

Traverse right → left

2. Previous Greater Element

Traverse left → right

3. Next Smaller Element

Change condition:
st.top() >= arr[i]

4. Previous Smaller Element

Reverse direction + change condition

Interview Follow-up Questions

Q1. Next greater to left
Q2. Next smaller to right
Q3. Circular array NGE
Q4. Stock span problem
Q5. Daily temperatures
Q6. Largest rectangle histogram

Key Observations
stack maintains useful elements
smaller elements removed
nearest greater always on top
each element processed once
Complexity Summary

Brute Force:
Time: O(n²)
Space: O(n)

Optimal:
Time: O(n)
Space: O(n)

Key Takeaway

Whenever problem asks:

next greater
previous greater
next smaller
nearest element

Think Monotonic Stack