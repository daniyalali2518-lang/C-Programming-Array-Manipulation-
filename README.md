# C-Programming-Array-Manipulation-
FAST University - PF Lab: C Language ( One-Dimensional Arrays )

# Array Programming Concepts

This lab focuses on array manipulation and problem-solving techniques in C programming. It demonstrates the use of one-dimensional arrays, nested loops, conditional statements, and user-defined functions. The practical tasks involve finding pairs and triplets with specific sums, identifying maximum and second-maximum values, and reversing arrays. It also covers palindrome checking and different approaches to array reversal. These exercises improve logical thinking and strengthen practical programming skills.

Task 1: Pair Sum Finder
Code Type: Arrays and Nested For Loops

→Takes the array size and elements as input from the user. It also accepts a target value and uses nested loops to identify pairs whose sum equals the target.

→Displays all matching pairs and calculates the total number of pairs found.

Task 2: Triplet Sum Finder
Code Type: Arrays and Three Nested For Loops

→Accepts an array of integers and a target sum from the user. It uses three nested loops to find combinations of three elements whose sum matches the target value.

→Displays all matching triplets and counts the total number of combinations found.

Task 3: Second Maximum Finder
Code Type: Arrays, For Loops, and Conditional Statements

→Takes the array size and elements as input. It uses separate loops to identify the maximum and second-maximum values by comparing array elements.

→Displays the maximum and second-maximum values.

Task 4: Maximum and Second Maximum
Code Type: Arrays and If-Else Conditional Statements

→Accepts multiple integer values and initializes maximum and second-maximum variables. It uses a single traversal of the array to update both values through conditional comparisons.

→Displays the largest and second-largest distinct values.

Task 5: Reverse Array Copy
Code Type: Arrays and For Loop

→Takes an array of integers as input and declares a second array of equal size. It copies the original array elements into the second array in reverse order using indexing.

→Displays the newly created reversed array without changing the original array.

Task 6: Reverse Array Display
Code Type: Arrays and Reverse Indexing

→Accepts the array size and elements from the user. Instead of creating another array, it uses reverse indexing to access elements from the last position to the first.

→Displays the elements in reverse order without modifying the original array.

Task 7: Array Palindrome Checker
Code Type: Arrays, While Loop, and User-Defined Function

→Takes an array of integers as input and passes it to a user-defined function named isPalindrome(). The function compares elements from opposite ends using a while loop.

→Returns whether the array is a palindrome and displays the corresponding result.

Task 8: Array Reversal Using Function
Code Type: Arrays, While Loop, and User-Defined Function

→Accepts array elements from the user and passes the array to a function named reverse(). The function uses two indexes and a temporary variable to exchange elements from opposite ends.

→Continues swapping until the array is reversed and displays the modified array.

Task 9: First and Last Element Swapping
Code Type: Arrays, User-Defined Function, and Temporary Variable

→Takes an array of integers as input and passes it to a user-defined function. The function uses a temporary variable to exchange the first and last elements.

→The program then attempts to display an array element after the function call. The current implementation has an indexing issue in the display statement that should be corrected before execution.

# How to Compile and Run

Follow these steps to compile and execute the practical programs:

1.Download the ZIP file using the link provided below.

2.Extract the ZIP file into a folder.

3.Open the extracted folder in VS Code or Code::Blocks.

4.Select the required .c file from the folder.

5.Open the terminal and compile the selected program using GCC.

6.Execute the generated file to view the output.

Compilation Commands

For Linux:
gcc practice1.c -o program
./program

For Windows:
gcc practice1.c -o program.exe
program.exe

# Author
Daniyal Ali
