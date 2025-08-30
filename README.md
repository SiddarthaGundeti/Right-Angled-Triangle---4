# Right-Angled-Triangle---4

Question Explanation:

The task is to write a program that prints two separate right-angled triangles each with N rows, made of asterisks (*). Each row in the triangles has an increasing number of asterisks, starting from one asterisk in the first row to N asterisks in the N-th row. The total output will consist of 2 * N rows, as it prints two such triangles consecutively.

Logical Approach:

Read Input:
Read the integer N, which is the number of rows for each triangle.

Print the First Triangle:
Use a loop (for or while loop) to iterate from 1 to N (inclusive).
In each iteration, print a row containing a number of asterisks equal to the current iteration number, each followed by a space.

Print the Second Triangle:
Repeat the same loop to print another triangle of N rows, just like the first one.

Output:
This will result in a total of 2 * N rows, with each set of N rows forming a right-angled triangle.

Example for Clarity:

If N = 4, the output will be:
The first set of 4 rows (first triangle):
  * 
  * * 
  * * * 
  * * *  *
The second set of 4 rows (second triangle):

  * 
  * * 
  * * * 
  * * *  *
