# if-elif-else-practice-...
i love python language for coding
n1 = int(input("First Number"))
op = input("opertor (+,-,*,/):")
n2 = int(input("Second Number"))

if op == "+":
    print("Result:",n1 + n2)
elif op == "-":
    print("Result:",n1 - n2)
elif op == "*":
    print("Result:",n1 * n2)
elif op == "/":
    if n2 != 0:
        print("Result:", n1/n2)
    else:
        print("Error! 0 se not divide")
else:
    print("wrong operator")
