# Python program to generate magic square
import numpy as np

order = int(input("Enter order of magic square (order must be odd): "))

# if even number is given then it will be incremented by one
if order % 2 == 0:
    order += 1
    print("Given order is even, so it is incremented by 1.")

mid = order // 2

magic = np.zeros((order, order), dtype=int)

k = mid
j = 0

for i in range(1, order * order + 1):
    magic[j][k] = i
    prev_j, prev_k = j, k
    j -= 1
    k += 1

    if j < 0:
        j = order - 1
    if k > order - 1:
        k = 0
    if magic[j][k] != 0:
        j = prev_j + 1
        k = prev_k

print("\nGenerated Magic Square is:\n")

for row in magic:
    print("|", end="")
    for val in row:
        print(f"{val:4d} |", end="")
    print()

print("-" * (6 * order))
