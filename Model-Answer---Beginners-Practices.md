

## Q1

**Code to ask a user to enter a number and decide whether the number is even or odd with the function**

***
    `def main():
        def is_even(n):
           return True if n%2==0 else False
        X=int(input("what is x? : "))
        if is_even(X):
            print("number is even")
        else:
            print("number is odd")
      main()`

***
## Q2

**Code to get the power of the number like 3²**

***
    `def main():
        def square(n):
            return pow(n,2)

        X=int(input("what is x? : "))
        print("X squared is" , square(X))

     main()`

***
## Q3
**Code to ask a user to enter two numbers, get the total with US format like 1,000**

***

    `X=int(input("what is x : "))
     Y=int(input("what is y: "))

     Z=X+Y

     print(f"the result is {Z:,}")`

***
## Q4
**Code asks a user of a country and gives you a currency using match**

***

    `country=input("what is country? : ")
     match country:
        case "Egypt" | "egypt" | "Misr" | "misr":
            print("egyptian pound - LE")

        case "UK" | "uk" | "united kingdom" | "england":
            print("sterlin pound")

        case "United States" | "united states" | "USA" | "usa" | "America":
            print("US Dollar")

        case _:
            print("unknown country")`

***
