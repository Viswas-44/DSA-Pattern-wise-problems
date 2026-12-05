**📌 Two Pointers**

The Two Pointer Technique is a problem-solving approach where two pointers are used to traverse an array or string efficiently.

It helps reduce unnecessary iterations and often optimizes brute-force solutions.

1. Palindrome of an Array

Problem: Check whether the given array is a palindrome or not.

Approach:

Initialize left at index 0 and right at the last index.
Compare the elements at both pointers.
If they are equal, move left forward and right backward.
If they are different, the array is not a palindrome.

Code:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int num[] = {1, 2, 2, 1};

    int size = sizeof(num) / sizeof(num[0]);

    int left = 0;
    int right = size - 1;

    while (left < right) {
        if (num[left] != num[right]) {
            cout << "This is not a palindrome";
            return 0;
        }

        left++;
        right--;
    }

    cout << "This is a valid palindrome";

    return 0;
}
```

Output:

```text
This is a valid palindrome
```


Time Complexity: O(n)

Space Complexity: O(1)

2. Palindrome of a Number

Problem: Check whether a given number is a palindrome or not.

Approach:

Store the original number in a separate variable.
Reverse the number using the remainder and division operators.
Compare the reversed number with the original number.
If both are equal, it is a palindrome.

Code:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int num;
    cin >> num;

    int copy = num;
    int rev = 0;

    if (num < 0) {
        cout << "This is not a palindrome";
        return 0;
    }

    while (copy > 0) {
        int digit = copy % 10;
        rev = rev * 10 + digit;
        copy /= 10;
    }

    if (num == rev) {
        cout << "This is a palindrome";
    }
    else {
        cout << "This is not a palindrome";
    }

    return 0;
}
```

Input:

```text
121
```

Output:

```text
This is a palindrome
```

Time Complexity: O(log n)

Space Complexity: O(1)

3. Palindrome of a String

Problem: Check whether a given string is a palindrome or not.

Approach:

Initialize two pointers at the beginning and end of the string.
Compare the characters at both positions.
If they are different, the string is not a palindrome.
Otherwise, move both pointers towards the center.

Code:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    string hi;
    cin >> hi;

    int size = hi.length();

    int left = 0;
    int right = size - 1;

    while (left < right) {
        if (hi[left] != hi[right]) {
            cout << "This is not a palindrome";
            return 0;
        }

        left++;
        right--;
    }

    cout << "This is a palindrome";

    return 0;
}
```

Input:

```text
madam
```

Output:

```text
This is a palindrome
```

Time Complexity: O(n)

Space Complexity: O(1)

4. Two Sum Using Two Pointers

Problem: Find two elements in an array whose sum is equal to the given target.

Approach:

Initialize left at the beginning and right at the end.
Calculate the sum of both elements.
If the sum is smaller than the target, increment left.
If the sum is greater than the target, decrement right.
If both are equal, print the pair.

Note: The array must be sorted for this approach.

Code:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int arr[] = {1, 2, 3, 4, 5};

    int left = 0;
    int right = sizeof(arr) / sizeof(arr[0]) - 1;

    int target;
    cin >> target;

    while (left < right) {
        int sum = arr[left] + arr[right];

        if (sum < target) {
            left++;
        }
        else if (sum > target) {
            right--;
        }
        else {
            cout << arr[left] << " " << arr[right];
            return 0;
        }
    }

    cout << "No pair found";

    return 0;
}

```
Input:

```text
6
```

Output:

```text
1 5
```

Time Complexity: O(n)

Space Complexity: O(1)

5. Reverse of a String

Problem: Reverse a given string using the Two Pointer Technique.

Approach:

Initialize two pointers at the beginning and end.
Swap the characters at both positions.
Increment left and decrement right.
Continue until both pointers meet.

Code:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    string hi;
    cin >> hi;

    int size = hi.length();

    int left = 0;
    int right = size - 1;

    while (left < right) {
        swap(hi[left], hi[right]);

        left++;
        right--;
    }

    for (char x : hi) {
        cout << x;
    }

    return 0;
}

```
Input:

```text
hello
```

Output:

```text
olleh
```

Time Complexity: O(n)

Space Complexity: O(1)

6. Removing Duplicates from an Existing Array

Problem: Remove duplicate elements from an existing sorted array without using an extra array.

Approach:

Initialize left at index 0.
Start right from index 1.
Compare the elements at both pointers.
If the elements are different, increment left and swap the elements.
Finally, print the unique elements from index 0 to left.

Code:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int arr[] = {1, 2, 2, 3, 3, 4, 4, 5};

    int size = sizeof(arr) / sizeof(arr[0]);

    int left = 0;

    for (int right = 1; right < size; right++) {
        if (arr[left] != arr[right]) {
            left++;
            swap(arr[left], arr[right]);
        }
    }

    // Print unique elements
    for (int i = 0; i <= left; i++) {
        cout << arr[i] << " ";
    }

    return 0;
}
```

Output:

```text
1 2 3 4 5
```

Time Complexity: O(n)

Space Complexity: O(1)

**Move zeros to end**
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int arr[]={1,0,0,1,1,0,0,2};
    int size=sizeof(arr)/sizeof(arr[0]);
    int left=0;
    for(int right=0;right<size;right++){
        if(arr[right]==0){
            swap(arr[left],arr[right]);
            left++;
        }
    }
    for(int i=0;i<size;i++){
        cout<<arr[i]<<" ";
    }}
    
```
output
```text
1,1,1,2,0,0,0,0
```
**Move zeros to front**
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int arr[]={1,0,0,1,1,0,0,2};
    int size=sizeof(arr)/sizeof(arr[0]);
    int left=0;
    for(int right=0;right<size;right++){
        if(arr[right]==0){
            swap(arr[left],arr[right]);
            left++;
        }
    }
    for(int i=0;i<size;i++){
        cout<<arr[i]<<" ";
    }}
    
```
output
```text
0 0 0 0 1 1 1 2 
```

**Sort Colors (Dutch National Flag):**
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int arr[] = {0, 1, 0, 1, 2, 0, 1, 0, 2};
    int size = sizeof(arr) / sizeof(arr[0]);

    int low = 0, mid = 0, high = size - 1;

    while (mid <= high) {
        if (arr[mid] == 0) {
            swap(arr[low], arr[mid]);
            low++;
            mid++;
        } else if (arr[mid] == 1) {
            mid++;
        } else { // arr[mid] == 2
            swap(arr[mid], arr[high]);
            high--;
        }
    }

    for (int x : arr) {
        cout << x << " ";
    }
    return 0;
}
```
output:
```text
0 0 0 0 1 1 2
```


**Container With Most Water**
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int arr[] = {1,8,6,2,5,4,8,3,7};
    int size = sizeof(arr) / sizeof(arr[0]);
    int left=0;
    int max_area=0;
    int right=size-1;
    while(left<right){
        int height=min(arr[left],arr[right]);
        int width=right-left;
        int area=height*width;
        if(arr[left]<arr[right]){
            left++;
        }
        else{
            right;
        }
        if(area>max_area){
            max_area=area;
        }
        else{
            left++;
            right--;
        }
    }
    
    cout<<max_area;
}
```
Output:
```text
49
```
**Trapping Rain Water(Bruce force method)**
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    
	vector<int>height={4, 2, 0, 3, 2, 5};
	int size=height.size()-1;
    int leftMax=0;
    int rightMax=0;
    int water=0;
    for(int i=0;i<size;i++){
        for(int j=0;j<=i;j++){
            leftMax=max(leftMax,height[j]);
        }
        for(int k=i; k<size;k++){
            rightMax=max(rightMax,height[k]);
        }
        water+=min(leftMax,rightMax)-height[i];
    }
    cout<<water;

}
```
Output:
```text
9
```

**Trapping rain water(2 pointers)**
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    vector<int>height={4, 2, 0, 3, 2, 5};
    int size=height.size();
    int left=0;
    int right=size-1;
    int leftMax=0;
    int rightMax=0;
    int water=0;
    while(left<right){
        if(height[left]<height[right]){
            leftMax=max(leftMax,height[left]);
            water+=leftMax-height[left];
            left++;
        }
        else{
            rightMax=max(rightMax,height[right]);
            water+=rightMax-height[right];
            right--;
        }
    }
    cout<<"Water Trapped:"<<water;
    return 0;
}
```
Output:
```text
9
```

🎯 Learning Objectives
Understand different DSA patterns.
Improve logical thinking and problem-solving skills.
Learn to optimize brute-force solutions.
Understand time and space complexity.
Practice writing clean and efficient C++ code.
Prepare for technical interviews and coding assessments.
📈 My Learning Approach

For every problem, I follow these steps:

Understand the problem statement.
Identify the suitable pattern.
Develop the logic.
Implement the solution using C++.
Check the output with sample test cases.
Analyze time and space complexity.
🌱 My DSA Journey

This repository is a continuous learning project. I will keep adding new problems and exploring different approaches as I progress through Data Structures and Algorithms.

My goal is to understand concepts deeply rather than simply memorize solutions.

⭐ If you find this repository helpful, don't forget to give it a star!

Happy Coding! 💻