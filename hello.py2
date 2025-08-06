print("✅ Thank you for using the Python Calculator!")
print("Welcome!\n")

print("Select operation:")
print("1. Sum (Addition)")
print("2. Subtract")
print("3. Multiply")
print("4. Divide")

choice = input("Enter your choice (1/2/3/4): ")

# Check if choice is valid
if choice in ['1', '2', '3', '4']:
    print("\nCalculator is activated!\n")
    
    # Enter numbers
    try:
        num1 = float(input("Enter first number: "))
        num2 = float(input("Enter second number: "))
    except ValueError:
        print("Invalid number entered.")
        exit()

    # Perform selected operation
    if choice == '1':
        print("You selected: Addition")
        print("Result:", num1 + num2)

    elif choice == '2':
        print("You selected: Subtraction")
        print("Result:", num1 - num2)

    elif choice == '3':
        print("You selected: Multiplication")
        print("Result:", num1 * num2)

    elif choice == '4':
        print("You selected: Division")
        if num2 != 0:
            print("Result:", num1 / num2)
        else:
            print("Error: Cannot divide by zero.")

else:
    print("Invalid choice. Please select 1, 2, 3, or 4.")

print("\n✅ Thank you for using the calculator. enjoy!")
