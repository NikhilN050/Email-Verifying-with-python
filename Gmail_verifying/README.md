"THIS CODE IS RUN IN PYTHON"

In this Gmail verifying code first get the input frome the user:
email = input("Enter your email :")

After that we give some condition like :
if len(email) >= 6 :
    if email[0].isalpha:
        if ("@" in email) and (email.count("@")==1):
            if (email[-4]==".") ^ (email[-3]=="."):

And in the respect of wrong answer we used :
else:
    print("Wrong email")

And last Run A "for" loop with some variables k,j,d   :
for i in email:
                    if i==i.isspace():
                        k=1
                    elif i.isalpha():
                        if i==i.isupper():
                            j=1
                    elif i.isdigit():
                        continue
                    elif i=="_" or i=="." or i=="@":
                        continue
                    else:
                        d = 1
                if k==1  or j==1 or d==1:
                    print("Wrong email 5")    

Last else:
    print("Right email")
for the last check email is right