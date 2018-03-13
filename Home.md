Welcome to the Automatic_month_calendar wiki!
# How to show any month of any year in C++ without any builtin function without Year limit..

### At first we have to found the first day of that desired month by a formula..
## The Formula
### The formula is:

(Year Code + Month Code + Century Code + Date Number + number of leap year in year code) mod 7


## Here’s How it Works
### I’ll run through an example with the date, 14 March 1897 — Einstein’s birthday.


## The Year Code
### Just take last two digit of the year..


## The Month Code
### This is easy — just memorize the number 144 025 036 146:


January = 1
February = 4
March = 4
April = 0
May = 2
June = 5
July = 0
August = 3
September = 6
October = 1
November = 4
December = 6

n.b- For the leap year Month code of January and February will decrease by 1.

## The Century Code

### The century code repeat a cycle after every 400 years.

For the Gregorian Calendar, remember the number 4206:
1700s = 4
1800s = 2
1900s = 0
2000s = 6

if your desired year is 2446 then subtract 400 = 2046 so the century code will be 6.

## Number of leap year

### divide year code by 4 take the quotient..

##So for the example of Einstein’s birthday(14 March 1897) the solution is:

incomplete


