<h3> definition prime number is number which is greater then 1 whose only factors are 1 and itself. for example 2,3,5,7,11,13 etc   
Solution . To find number 7 is prime or not.   
  
0 = 7 % 1    
1 = 7 % 2   
1 = 7 % 3   
3 = 7 % 4     
2 = 7 % 5   
1 = 7 % 6   
0 = 7 % 7       
  
The result is 1 and 7 mod is equal to 0 and other number mod operation is non-zero.    
There for number 7 is prime number.      
  But in the program one variable flag=1 and check if(number % i )== 0 . if its equal to zero means it is not prime.Because prime number itself and 1 is mod by zero.        
flag = 1    
for(i = 2; i < number ; i++ ){   
if((number % i ) == 0)
flag = 0   }  
if(flag=1)  
printf("number is prime")   
else  
printf("number is not prime")
