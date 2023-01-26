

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
## Q5:
**Code get (name, gender, work) of 3 persons using a dictionary**

***
     people = [
         {"name":"mohamed" , "gender":"male" , "work":"manager"},
         {"name":"mona" , "gender":"female" , "work":"engineer"},
         {"name":"ahmed" , "gender":"male" , "work":None}
         ]

     for person in people:
         print(person["name"] , person["gender"] , person["work"] , sep=" | ")

***
## Q6:
**Code asks a user to enter a number only and handle a user error with a function**

***
     def main():
         
         def get_int():
             while True:
                 try:
                     X=int(input("what is x : "))
                 except ValueError:
                     print("x is not an int")
                 else:
                     break
              return X
          X=get_int()
          print(f"x is {X}")
      main()

***
## Q6َ : 
**Create a sum calculator, ask a user count of numbers will be calculated and each number then print a sum & average**

***
      count = 0
      times=int(input("how many numbers for sum: "))
      sum=0
      while count<times:
          number = float(input("what is the number: "))
          sum=sum+number
          count+=1
      else:
          print(f"the total is {sum:,}")
          print(f"the average is {sum/times}")

***


## Q7:
**Imagine you flip a coin & write a Code to get king or text randomly**

***
      import random
      coin = random.choice(["king" , "text"])
      print(coin)

***
## Q8:
**Imagine you have 4 cards (A, King, Queen, Jack). Write a code to random order the cards**

***
      import random
      cards=["A" , "King" , "Queen" , "Jack"]

      random.shuffle(cards)
      for card in cards:
          print(card)

***
## Q9:
**Imagine you have 200 people and want 10 people to win. Write a code to select a random number **
**from a range of numbers each time you run a program**

***
      import random
      paper=random.randint(1,200)
      print(paper)

***
## Q10:
**Code print multiple strings in one line with (end)**

***
      FName = input("enter your first name ").strip().title()
      LName = input("enter your last name ").strip().title()
      print("your full name is " , end=(" "))
      print(FName , end=(" "))
      print(LName)

***
## Q11:
**Code to Extract 1st name from 3 names**

***
      Name = input("what is your name? ").strip().title()
      FName , MName , LName = Name.split()
      print("your first name is: " , FName)

***
## Q12:
**Code to enter 2 numbers & compare by (greater, smaller, equal) by if statement**

***
      X=int(input("what is x? : "))
      Y=int(input("what is Y? : "))

      if X>Y:
          print("x is greater than y")
      elif X<Y:
          print("x is smaller than y")
      else:
          print("x is equal to y")

***
## Q13:
**Code decides the grades of students depending on the score**
**(Grades are : A,B,C,D)**

***
      Score=int(input("what is the score : "))
      if Score >90:
          print("Grade is A")
      elif Score>80:
          print("Grade is B")
      elif Score>70:
          print("Grade is C")
      else:
          print("Grade is D")

***
## Q14:
**Code asks a user 2 numbers and compares it (is it equal or not) **
**if it’s not equal it gives you the total of it**

***
      X=int(input("what is x? : "))
      Y=int(input("what is y? : "))

      if X!=Y:
          print("x is not equal y")
          Z=X+Y
          print(f"the sum is: {Z:,}")
      else:
          print("x is equal to y")

***
## Q15:
**Do the following steps:**
       * open vs code.
       * using terminal create a folder in your computer & name it as student. 
       * by windows explorer go inside a folder and using note pade create a txt file and name it students.txt.
       * enter 3 names, each name on a single line and save it.
       * on vs code create a python file and name it students.py
       * make a code that create an empty list , read data from file and append data in the list , 
         print data from a list

***
[Answer with a sample download](https://drive.google.com/file/d/1m4TFjKB8M09bcm5S2SbdU-wxl6O77MV5/view?usp=sharing)

***
      students=[]
      with open("students.txt") as file:
          for lines in file:
              students.append(lines.rstrip())
      for student in sorted(students):
          print(f"{student}")

***
## Q16:
**Create TXT file and save it. , create a code to enter and save 4 names of your friends. , create another code to **
**create an empty list, read data from a txt file and append the data in the list. print data from a list.**

***
      name=input("what is the name: ")
      with open("names.txt","a") as file:
          file.write(f"{name}\n")

***
      names=[]
      with open("names.txt") as file:
           for lines in file:
              names.append(lines.rstrip())
      for name in sorted(names):
           print(f"{name}")

***
## Q17:
**in the same folder you create in Q15 create a csv file named students.csv, create a 2 python files the make :**
      * code 1 : ask a user to enter name of his friends and the area of their homes 
        (each time you run a code- 4 times) and save a user inputs in the csv file (using csv library)
      * code 2 : read data from csv file and add it to a list named students then sort a data by 
        a student name (using csv library)

[Download Files](https://drive.google.com/file/d/1l9ZEQvoXZxr7PAXKm8UzRbIXAsaiC0nK/view?usp=sharing)

***

      #code 1: 
      import csv
      name=input("what's name? : ")
      house=input("whare's house? : ")
      with open("students.csv" , "a") as file:
          writer=csv.DictWriter(file , fieldnames=["name" , "house"])
          writer.writerow({"house":house , "name":name})

***

      #code 2:
      import csv
      students=[]
      with open ("students.csv") as file:
          reader=csv.DictReader(file)
          for row in reader:
              students.append({"name":row["name"] , "house":row["house"]})
      for student in sorted(students , key=lambda student:student["name"]):
          print(f"{student['name']} is in {student['house']}")

***
## Q18:
**write a code to create animated Gif from 5 gif files**
[Download Files](https://drive.google.com/file/d/19f3zATBsym4hEtyI1-pgc9mQHshBQS3N/view?usp=sharing)


***
      import sys
      from PIL import Image
      images=[]
      for arg in sys.argv[1:]:
          image=Image.open(arg)
          images.append(image)
      X=int(input("no of images: "))
      images[0].save("giphy.gif" , save_all=True , append_images=[images[X]] , duration=200 , loop=0)

      print("done, open the folder & find giphy.gif file")

***
## Q19: 
**write a code to Ask a user to enter his email and a code will tell you if the email is valid or not depending on these rules:**

        * format is user_name@domain.com or user_name@sub-domain.domain.com

        * allow user name to accept letters, numbers, underscore, dash

        * don't allow more than 1 @

        * allow only .com .org .net .edu

        * Ignore letter cases (upper or lower)

        * allow subdomain or regular domain

***
      import re
      email=input("what is your email: ").strip()
      if re.search(r"^\w+@(\w+\-.)?\w+\.(edu|com|net|eg)$" , email , re.IGNORECASE):
          print("valid")
      else:
          print("invalid")

***
## Q20 : 
**Create an empty list and assign a range of numbers from 1 to 20 and get a squares of each number in the range and assign it in a list. print**:

      * print a list

      * print the power numbers of a list

      * minimum number in the list

      * maximum number in the list

      * sum of the numbers in the list

      * use range function to print the odd numbers pf a list

***
      print("the list is :\n")
      #use for loop to print 1-20
      squares=[]
      for squares in range(1,21):
          print(squares)

      """use comprehension list to print the power of the list
      then print sum the numbers in the list, minimum number,
      maximum number
      """
      squares=[pow(value,2) for value in range(1,21)]
      print(f"the power of the list is :\n {squares}")
      print(f"the sum is {sum(squares)}")
      print(f"the minimum is {min(squares)}")
      print(f"the maximum is {max(squares)}")

      """use range function to print a list of odd numbers
      of the list"""
      squares=[pow(value,2) for value in range(1,21,2)]
      print(f"the odd list is {squares}")

***
## Q21:
**write a code to ask a user to enter his name. if a user enter his first name and last name** 
**with a comma in between. we want a code print last name then first name without comma**

***
      import re
      name=input("what's your name: ").strip()
      matches=re.search(r"^(\w+),?(\w+)$" , name)
      if matches:
          name=matches.group(2) + " " + matches.group(1)
      print(f"hello {name}")

***
## Q22:
**we ask a user to enter his twitter profile link and we need a code to extract a user name only**

***
      import re
      url=input("URL: ").strip()
      matches=re.search(r"^(www\.)?twitter\.com/(.+)$" , url , re.IGNORECASE)

      if matches:
          print(f"username: ",matches.group(2))

***

## Q23:

**Make a list of five or more usernames, including the name 'admin'. Imagine you are writing code that **

**will print a greeting to each user after they log in to a website.**

    * If the username is 'admin', print a special greeting, such as Hello admin,
      would you like to see a status report?

    * Otherwise, print a generic greeting, such as Hello Jaden, thank you for logging in again.

    * Add an if test to make sure the list of users is not empty:

          - If the list is empty, print the message We need to find some users!

          - Remove all of the usernames from your list, and make sure the correct
            message is printed.


***
      username=["admin" , "ahmed" , "mohamed" , "hany" , "shrin"]
      login=input("what is your user name : ")

      if len(username)>=1:
         if login in username:
            print("you are logged in")
            if login == "admin":
               print("hello Admin")
            else:
               print(f"welcome {login}".title())
         else:
            print("wrong user name")

      else:
         print("this user is not available")
         print("we are waiting to add some users")

***
## Q24:
**using OOP write a code that store 3 skills on a list (html,CSS,python). and make** :
      * print all skills
      * print number of skills
      * Add another 2 skills (PHP, MySQL)
      * print all skills after addition
      * print number of skills after addition

***
      class skills:
          def __init__(self):
              self.skills=["Html" , "Css" , "Python"]
          def __str__(self):
              return f"{self.skills}"
          def __len__(self):
              return len(self.skills)
      profile=skills()
      print(f"my current skills are : {profile}")
      print(f"number of current skills : {len(profile)}")
      profile.skills.append("php")
      profile.skills.append("mysql")
      print(f"after updates skills are : {profile}")
      print(f"number of updated skills : {len(profile)}")

***
## Q25:
**using OOP write a code that ask a user to enter (first name, middle name, last name, gender, status(single or married),print full name with prefix by check a user status if male a program tell him MR , female single : Miss , female married : MRS**


***
      class Members:
          def __init__ (self, first_name, middle_name, last_name, gender, status):
              self.fname=first_name
              self.mname=middle_name
              self.lname=last_name
              self.gender=gender
              self.status=status

          def full_name(self):
               return f"{self.fname} {self.mname} {self.lname}"

          def name_with_title(self):
              if self.gender=="male":
                  return f"hello, MR. {Member_one.full_name()}"
              else:
                   if self.status=="single":
                      return f"hello, Miss {Member_one.full_name()}"
                   else:
                      return f"hello, MRS. {Member_one.full_name()}"

      Member_one=Members(input("what is your first name : ") , input("what is your middle name : ") ,
      input("what is your last name : ") , input("what is your gender : ") , input("what is your status : "))

      print(f"{Member_one.name_with_title()}")

***
## Q26:
create a list containing 5 usernames including "Admin" and ask a user to login with his username. a program check if a list of username is empty or not. if empty , say "this user is not available, we are waiting to add some users". check if a user enter an available username or not. if a username is admin , say "you logged in. hello, Admin". if other user logged in say"welcome username" . if a user name is not in the list , say "wrong user name".


***
      username=["admin" , "ahmed" , "mohamed" , "hany" , "shrin"]
      login=input("what is your user name : ")

      if len(username)>=1:
          if login in username:
              print("you are logged in")
              if login == "admin":
                  print("hello Admin")
              else:
                  print(f"welcome {login}".title())
          else:
              print("wrong user name")

      else:
          print("this user is not available")
          print("we are waiting to add some users")


***
## Q27:
**A Cinema charges different ticket prices depending on a person age as follow:**
* under 4 years : the ticket is free
* between 4 and 12 years : the ticket price is $10
* over 12 years : the ticket price is $15

**write a loop inwhich asking a user to enter their ages until a user enter 'quit' word**
**and take in consideration any other entries**


***
     
     active = True
     # create loop to ask a user enter age
     while active == True:
         age = (input("what is your age: "))

         # check if age variable contains letters
         if age.isalpha()==True:

             # check if user type Quit or other word
             if age == 'quit':
                 print("Quit")
                 active=False
                 quit()
             else:
                 print("unsupported value, try again")
         
         # check if a user type numbers and convert it to int
         else:
             if int(age)<4:
                 print("your ticket is free")
             elif int(age)<13:
                 print("your ticket price is : $10")
             elif int(age)>12:
                 print("your ticket price is : $15")

***
## Q28:
**Make a list called sandwich_orders and fill it with the names of various sandwiches.** 

**Then make an empty list called finished_sandwiches. Loop through the list of sandwich orders** 

**and print a message for each order, such as I made your tuna sandwich.** 

**As each sandwich is made, move it to the list of finished sandwiches. After all the sandwiches** 

**have been made, print a message listing each sandwich that was made.**


**Using the list sandwich_orders make sure the sandwich 'pastrami' appears in the list at least three times**

**Add code near the beginning of your program to print a message saying the deli has run out of pastrami,**

**and then use a while loop to remove all occurrences of 'pastrami' from sandwich_orders. Make sure no**

**pastrami sandwiches end up in finished_sandwiches.**



***

     sandwich_orders=["pastrami", "cheese burger", "pastrami", "fahita chicked" , "mashroom and soccage", "pastrami"]
     finished_sandwiches = []

     print("deli has run out of pastrami")
     print("-"*40)
     while "pastrami" in sandwich_orders:
         sandwich_orders.remove('pastrami')
     print(f"{sandwich_orders}\n")

     while sandwich_orders:
         current_orders = sandwich_orders.pop()
         print(f"finished sandwich {current_orders}")
         finished_sandwiches.append(current_orders)
     for sandwishes in finished_sandwiches:
         print(f"delivered sandwich is {sandwishes}")


***
## Q29:
Write a function called make_album() that builds a dictionary
describing a music album. The function should take in an artist name and an
album title, and it should return a dictionary containing these two pieces of
information. Use the function to make three dictionaries representing different
albums. Print each return value to show that the dictionaries are storing the
album information correctly.

***
      def makeAlbum(artistName,albumTitle):
        Album={'Artist Name':artistName , 'Album Title':albumTitle , 'songs no'=None}
        return Album

     while True:
        artist = input("what is the artist name ")
        if artist == 'q':
           break
        title = input("what is the title name ")
        if title == 'q':
           break
        album_details=makeAlbum(artist,title)
        print(album_details)

***
## Q30:
**create a dictionary including 5 skills with its progress in percentage. create a function using packing and unpacking to print the 3 skills without progress and 2 skills with its progress.**

***
       mySkills={
           'Html':"80%",
           'Css':"70%",
           'Js':"50%",
           'python':"50%",
           'Mysql':"80%"
      }

      def show_skills(name,*skills,**skillsProgress):
          print(f"hello {name} \nskills without progress")
          for skill in skills:
              print(f"\t- {skill}")

          print("skills with progress is : ")
          for skillKey , skillValue in skillsProgress.items():
              print(f"\t- {skillKey} => {skillValue}")

      show_skills("Osama" , "Css" , "Js" , Python = "95%" , Html = "80%" )

***
## Q31:
**using the recursion function, create a code that removes a repeated letter in each word within a sentence**

***
      def cleanword(word):
          # check if a word contains one letter
          if len(word) == 1:
              return word
          # if first letter = second letter
          # remove the first letter and return the second letter 
          # to the end of the word
          if word[0] == word[1]:
              return cleanword(word[1:])

          # if first letter not = second letter
          # return first letter + call function for word 
          # from the second letter to the end
          return word[0] + cleanword(word[1:])

      print(cleanword("iiii     lloveee   pppythoooonnnnnnnn"))
***
## Q32:
**write a while loop that ask admin to enter a name of each visitor until he enter a "q" character **
**and all names must be recorded in a text file called "guest_name.txt" and make sure that each name**
**appeared in a new line in the file**

***
      def Addname(name):
          with open ("guest_name.txt" , 'a') as file_object:
              file_object.write(f"{name}\n")

      while True:
          name = input("what is your name : ")
          if name == 'q':
              break
          Addname(name)

***

## Q33:
**write a code that print a current GMT time with a time zone and current Cairo time with a timezone **
**using dateutil library. format the last one like this format **
**Thu,01 Dec 2022 - 02:15 PM - +0200**

***
      from datetime import date , timedelta , time , datetime
      from dateutil import tz

      my_tz = tz.UTC
      now = datetime.now(tz=my_tz)    # GMT time now 
      print(now)

      my_tz = tz.gettz("Africa/Cairo")    # Cairo time with timezone
      now = datetime.now(tz=my_tz)
      print(now.strftime("%a,%d %b %Y , %H:%M %p - %z"))

***
## Q34 : 
**write a code that generates all regions available in timezone**


***
      from datetime import date , timedelta , time , datetime
      from dateutil import tz , zoneinfo

      zonenames = zoneinfo.get_zonefile_instance().zones
      for region in zonenames:
          print(region)

***
## Q35 : 

***

**Write a program to prompt the user for hours and rate per hour using input to compute gross pay. Pay the hourly rate for the hours up to 40 and 1.5 times the hourly rate for all hours worked above 40 hours. Use 45 hours and a rate of 10.50 per hour to test the program (the pay should be 498.75). You should use input to read a string and float() to convert the string to a number**

***
      hrs = input("Enter Hours:")
      h = float(hrs)
      rate= input("Enter rate:")
      r = float(rate)

      if h<=40:
          print(h*r)
      else:
          print(((h-40)*(r*1.5))+(40*r))

***
## Q36:

***
**Write a program to prompt the user for hours and rate per hour using input to compute gross pay. Pay should be the normal rate for hours up to 40 and time-and-a-half for the hourly rate for all hours worked above 40 hours. Put the logic to do the computation of pay in a function called computepay() and use the function to do the computation. The function should return a value. Use 45 hours and a rate of 10.50 per hour to test the program (the pay should be 498.75). You should use input to read a string and float() to convert the string to a number**

***
      def computepay(h,r):
         if h<=40:
            hr=h*r
            return hr
         else:
            hr=((h-40)*(r*1.5))+(40*r)
            return hr


      hrs = input("Enter Hours:")
      h = float(hrs)
      rate= input("Enter rate:")
      r = float(rate)
      p = computepay(h,r)
      print("Pay", p)

***
## Q37:
**Write a program that repeatedly prompts a user for integer numbers until the user enters 'done'. Once 'done' is entered, print out the largest and smallest of the numbers. If the user enters anything other than a valid number catch it with a try/except and put out an appropriate message and ignore the number. Enter 7, 2, bob, 10, and 4 and match the output below**

***
      list = []
      while True:
          try:
              number = input("Enter a number:")
              if number == 'done':
                  break
              converted = int(number)
              list.append(converted)
              maximum = max(list)
              minimum = min(list)

          except:
              print("Invalid input")
      print("Maximum is",maximum)
      print("Minimum is",minimum)

***
## Q38:
**Write a program that prompts for a file name, then opens that file and reads through the file, looking for lines of the form:**
**X-DSPAM-Confidence:    0.8475**

Count these lines and extract the floating point values from each of the lines and compute the average of those values and produce an output as shown below. Do not use the sum() function or a variable named sum in your solution.
You can download the sample data at **[http://www.py4e.com/code3/mbox-short.txt](http://www.py4e.com/code3/mbox-short.txt)** when you are testing below enter mbox-short.txt as the file name.

***
      # lecture 2 assignment 2 (7.2)
      fname = input("Enter file name: ")
      fh = open(fname)            # file name : mbox-short.txt
      count = 0
      newnum=[]
      for line in fh:
          if not line.startswith("X-DSPAM-Confidence:"):
              continue

          fl=line.find('0')
          num=line[fl:]
          num=float(num)
          newnum.append(num)
          count = count+1
      total=0
      for i in range(len(newnum)):
          total += newnum[I]
      listavg= total/len(newnum)
      print(f"Average spam confidence: {listavg}")
      print(f"no of lines : {count}")

***
## Q39:
**Open the file romeo.txt and read it line by line. For each line, split the line into a list of words using the split() method. The program should build a list of words. For each word on each line check to see if the word is already in the list and if not append it to the list. When the program completes, sort and print the resulting words in python sort() order as shown in the desired output.**
[link of the file](https://drive.google.com/file/d/1dcZpaConudK_TDBBJFEtnliKndZEW2fx/view?usp=sharing)

**desired output:**
['Arise', 'But', 'It', 'Juliet', 'Who', 'already', 'and', 'breaks', 'east', 'envious', 'fair', 'grief', 'is', 'kill', 'light', 'moon', 'pale', 'sick', 'soft', 'sun', 'the', 'through', 'what', 'window', 'with', 'yonder']
***
      fname = input("please enter a file name: ")
      Data = open(fname)
      org=[]
      for line in Data:
          line=line.rstrip()
          org.append(line.split())
      flat_list=sorted(set([word for sublist in org for word in sublist]))
      print(flat_list)

***
## Q 40:
**Write a program to read through the mbox-short.txt and figure out who has**
**sent the greatest number of mail messages. The program looks for 'From ' lines**
**and takes the second word of those lines as the person who sent the mail. The**
**program creates a Python dictionary that maps the sender's mail address to a**
**count of the number of times they appear in the file. After the dictionary is**
**produced, the program reads through the dictionary using a maximum loop to find**
**the most prolific committer.**

***
      # Ask a user of a file name you want to open
      fname = input("please enter a file name: ")
      Data = open(fname)

      # create 2 empty list
      # 1st list (org) to store lines starting with "from "
      # 2nd list (email) to store second word after "from "
      # in each line (full email)
      # create dictionary to store each email and how 
      # many times was repeated

      org=[]
      email=[]
      counts_dict = dict()
      count=0
      for line in Data:
          line=line.rstrip()
          if line.startswith('From '):
             org.append(line.split())
             email.append(org[count][1])
             count=count+1
          else:
             continue

      for item in email:
          counts_dict[item] = counts_dict.get(item,0)+1

      # count the most common email used and time was repeated
      big_count = None
      big_item = None

      for item,count in counts_dict.items():
          if big_count is None or count > big_count:
             big_item = item
             big_count = count
      print(big_item , big_count)

***
## Q 41:
**Write a program to read through the mbox-short.txt and figure out the distribution by hour of the day for each of the messages. You can pull the hour out from the 'From ' line by finding the time and then splitting the string a second time using a colon.**

From stephen.marquard@uct.ac.za Sat Jan  5 09:14:16 2008

**Once you have accumulated the counts for each hour, print out the counts, sorted by hour as shown below.**
[download data file](https://drive.google.com/file/d/1DNI4OolDEBbr3D8aEhbsz1oemX22TACn/view?usp=sharing)

***
      # Ask a user of a file name you want to open
      fname = input("please enter a file name: ")
      Data = open(fname)

      # create 2 empty list
      # 1st list (org) to store lines starting with "from "
      # 2nd list (email) to store hour form full time
      # in each line
      # create dictionary to store each hour and how 
      # many times was repeated

      org=[]
      email=[]
      counts_dict = dict()
      count=0
      for line in Data:
          line=line.rstrip()
          if line.startswith('From '):
             org.append(line.split())
             email.append(org[count][-2][0:2])
             count=count+1
          else:
             continue

      # create a list for sorting purpose
      hours = list()
      for item in email:
          counts_dict[item] = counts_dict.get(item,0)+1

      # get each hour and repeated times from dictionary
      # and add it in a tuple
      for key,val in counts_dict.items():
          newtup = (key,val)
          hours.append(newtup)
      hours = sorted(hours)

      for key,val in hours:
          print(key , val)

***
