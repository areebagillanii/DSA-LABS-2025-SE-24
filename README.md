[SDA LAB REPORT SINGLY LINKED LIST.docx](https://github.com/user-attachments/files/35096969/SDA.LAB.REPORT.SINGLY.LINKED.LIST.docx)
# DSA-LABS-2025-SE-24
[DSA LAB REPORT DOUBLY LINKED LIST.pdf](https://github.com/user-attachments/files/35098329/DSA.LAB.REPORT.DOUBLY.LINKED.LIST.pdf)


TASk 1 ARRAY BASICS

Task: Input an array of numbers, then display it.
Read the size, validate it, store each integer using a loop, then print each element using another loop.
Example input: 5 10 20 30 40 50
Result: Array: 10 20 30 40 50
Roman Urdu: Pehle size lete hain. Phir loop se har number array mein rakhte hain. Doosra loop tamam numbers ko usi order mein screen par dikhata hai. Index 0 se shuru hota hai.
Time: O(n). Storage: fixed array of 100 integers, O(1) relative to input size.



TASK 2,3,4,5⁠
Tasks Included


Task 2 -- Insertion in an Array
Insertion means adding a new element to an array at a specified
position.

How it works: 1. Read the array elements. 2. Select the position and
value to insert. 3. Shift the elements to the right to make space. 4.
Place the new value at the selected position. 5. Increase the array size
by one.

Important: Check that the array has available capacity and that the
position is valid.



Task 3 -- Deletion from an Array

Deletion means removing an element from an array.

How it works (deletion by position): 1. Read the array elements. 2.
Select the position of the element to delete. 3. Shift the following
elements one position to the left. 4. Decrease the array size by one.

Deletion by value first searches for the required value, then removes it
by shifting the remaining elements.


Task 4 -- Linear Search


Linear Search checks array elements one by one until the required value
is found or the array ends.

How it works: 1. Start from the first element. 2. Compare each
element with the search value. 3. If a match is found, display its
index. 4. If no match is found, display a not-found message.

Time Complexity: - Best case: O(1) - Worst case: O(n)

Linear Search works on both sorted and unsorted arrays.


Task 5 -- Binary Search
Binary Search finds a value by repeatedly dividing the search range into
two halves.

How it works: 1. The array must be sorted in ascending or descending
order (the comparison logic must match the order). 2. Set low to the
first index and high to the last index. 3. Calculate the middle index:
mid = (low + high) / 2. 4. Compare the middle element with the search
value. 5. If it matches, report the index. 6. If the middle element is
smaller, continue in the right half. 7. Otherwise, continue in the left
half. 8. Stop when the value is found or low becomes greater than
high.

