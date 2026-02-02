# palindrome-check
print("enter the number:")
num=int(input())
rev=0
temp=num
while temp>0:
  rem=temp%10
  rev=rem+(rev*10)
  temp=int(temp/10)
if rev==num:
    print("\n it is a palindrme number")
else:
    print("\n it is not a palindrme number")

Output
enter the number:
3

 it is a palindrme number
