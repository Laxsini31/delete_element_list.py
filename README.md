numbers=list(map(int,input("Enter numbers: ").split()))
pos=int(input("Enter position to delete: "))
numbers.pop(pos)
print(numbers)

OUTPUT
Enter numbers: 10 20 30 40
Enter position to delete: 1
[10, 30, 40]
