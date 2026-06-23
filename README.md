# For_while_loop_assignment.py
1. count valid ages ?
count = 0
while True:                                 
    age = int(input("Enter age: "))
    if age == -1:
        break
    if age < 1 or age > 120:
       continue
       count += 1
print("Valid ages count =", count)
Output :
Enter age: 25
Enter age: 150
Enter age: 40
Enter age: -5
Enter age: 18
Enter age: -1
Valid ages count = 3

2. sum multiples of 5 ?
sum = 0
while True:
    num = int(input("Enter a number: "))
    if num == 0:
        break                         # Logic :
    if num % 5 != 0:           # 10%5=0, 12%5=2, 15%5=0, 18%5=3, 20%5=0, 0%5=0  here '0' means true because those values are divisible with 5.
                               #   so add those nums like 10+15+20=45. so total sum=45
        continue
    sum += num
print("Sum:", sum)
Output:
Enter a number: 12
Enter a number: 10
Enter a number: 15
Enter a number: 20
Enter a number: 0
Sum: 45


    3.count uppercase letters ?

text="PyTHon ProGRAM"
count=0
for char in text:                             # Logic:
    if not  ('A'<= char <= 'Z'):       # by using not all the lower case letters are skipped.and only print the uppercase chareters count.
        continue
    count+=1
print("upper case letters:",count)
Output :
upper case letters: 8

 4. total sales amount ?
sales=[500,0,1200,0,700]
total=0                                                 # Logic:
for amount in sales:
    if amount==0:                                # 500+1200+700=2400, 500 = false  500
        continue                                                      0   = true   500+0 =500
 total+=amount                                     
    print("total sales amount:", total)                               1200 = false 500+1200=1700
Output:                                                                       0 = true      1700+0=1700
total sales amount: 500
total sales amount: 1700
total sales amount: 2400700 = false    1700+700=2400

