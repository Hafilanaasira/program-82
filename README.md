# program-82
# Define the list
numbers = [3, 4, 1, 9, 6, 2, 8]
print("Original list:", numbers)

# Input the number to insert
x = int(input("Enter the number to be inserted: "))

# Input the position (index)
y = int(input("Enter the position (index) to insert at: "))

# Check if position is valid
if 0 <= y <= len(numbers):
    numbers.insert(y, x)
    print("Updated list:", numbers)
else:
    print("Invalid position! Please enter a value between 0 and", len(numbers))
output
Original list: [3, 4, 1, 9, 6, 2, 8]
Enter the number to be inserted: 7
Enter the position (index) to insert at: 3
Updated list: [3, 4, 1, 7, 9, 6, 2, 8]
