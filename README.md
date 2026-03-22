# expenses = {}

while True:
    print("\n1.Add 2.View 3.Update 4.Delete 5.Monthly 6.Weekly 7.Exit")
    ch = input("Choice: ")

    # Add
    if ch == '1':
        d = input("Date: ")
        a = float(input("Amount: "))
        c = input("Category: ")

        if d not in expenses:
            expenses[d] = ()

        expenses[d] = expenses[d] + ((a, c),)
        print("Added")

    # View
    elif ch == '2':
        for d in expenses:
            print(d, expenses[d])

    # Update
    elif ch == '3':
        d = input("Date: ")
        if d in expenses:
            print(expenses[d])
            n = int(input("Index: "))
            a = float(input("New Amount: "))
            c = input("New Category: ")

            temp = list(expenses[d])
            temp[n] = (a, c)
            expenses[d] = tuple(temp)
            print("Updated")
        else:
            print("Not found")

    # Delete
    elif ch == '4':
        d = input("Date: ")
        if d in expenses:
            print(expenses[d])
            n = int(input("Index: "))

            temp = list(expenses[d])
            temp.pop(n)
            expenses[d] = tuple(temp)
            print("Deleted")
        else:
            print("Not found")

    # Monthly
    elif ch == '5':
        m = input("Month (YYYY-MM): ")
        total = 0

        for d in expenses:
            if d.startswith(m):
                for x in expenses[d]:
                    total = total + x[0]

        print("Monthly:", total)

    # Weekly
    elif ch == '6':
        dates = input("Enter dates: ").split(',')
        total = 0

        for d in dates:
            d = d.strip()
            if d in expenses:
                for x in expenses[d]:
                    total = total + x[0]

        print("Weekly:", total)

    # Exit
    elif ch == '7':
        break

    else:
        print("Wrong")