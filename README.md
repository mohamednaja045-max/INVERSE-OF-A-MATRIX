# INVERSE-OF-A-MATRIX
## Aim:
To write a python program to find the inverse of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1 : Import the NumPy library to perform matrix operations.
### Step 2: Define or input the matrix whose inverse is to be found.
### Step 3: Check whether the matrix is invertible (its determinant is not zero).
### Step 4: Use the numpy.linalg.inv() function to calculate the inverse of the matrix.

## Program:
import os

os.environ["OPENBLAS_NUM_THREADS"]= "1" 

import numpy

a=numpy.array([[6,2,3],[3,1,1],[10,3,4]])

b=numpy.linalg.inv(a)

print(b)

## Output:<img width="1920" height="1080" alt="Screenshot (20)" src="https://github.com/user-attachments/assets/45cd9f54-4a5a-4c21-956c-98aa8b1ef88f" />

## Result:
Thus the inverse of given matrix is successfully solved using python program

