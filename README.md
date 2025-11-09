# Control-Structures-in-Python
# task 1
num = int(input("Enter a number: "))

if num % 2 == 0:
    print(num, "is even number")
else:
    print(num, "is an odd numbeer")

# task 2

total = 0

for i in range(51):   # loop runs from 0 to 50
    total += i

print("The sum of integers from 0 to 50 is:", total)
