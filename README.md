# 🧮 Python List Manipulation Script

This script demonstrates basic list operations in Python, including appending, inserting, extending, removing, sorting, and indexing. It's designed for beginners and educators who want to understand how Python lists work step-by-step.

## 📋 Features

- Create and initialize a list
- Append multiple elements
- Insert an element at a specific position
- Extend the list with another list
- Remove the last element
- Sort the list in ascending order
- Find and print the index of a specific value

## 🧑‍💻 Code Overview

```python
my_list = []
my_list.append(10)
my_list.append(20)
my_list.append(30)
my_list.append(40)
my_list.insert(1, 15)
my_list.extend([50, 60, 70])
my_list.pop()
my_list.sort()
index_of_30 = my_list.index(30)
print("Final my_list:", my_list)
print("Index of 30:", index_of_30)
