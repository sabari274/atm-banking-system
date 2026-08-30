# atm-banking-system
A simple ATM Management System built using Python. It includes balance checking, cash withdrawal, deposit, and basic transaction validation using if-else statements.
A simple ATM Management System built using Python.



balance=100000

print(1,"check balance")
print(2,"withdraw amount")
print(3,"credited amount")

case=int(input("Enter your case:"))

if case==1:
    print("Your balance is",balance)

elif case==2:
    amount=int(input("Enter your amount:"))

    if amount>balance:
        print("Invalid amount")
    else:
        balance=balance-amount
        print("Withdraw your amount",amount)
        print("Remaining balance",balance)

elif case==3:
    amount=int(input("Enter your amount:"))
    balance=balance+amount
    print("Amount is credited",amount)
    print("Total balance",balance)

else:
    print("Invalid case")