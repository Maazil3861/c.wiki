<h2> Definition : A palindromic number is a number that remains the same when its digits are reversed.         
for example 121.    
                      
Solution :         
Step 1 :       
1 = 121 % 10       
1 = 1 + 0 * 10     
12 = 121 / 10       

step 2 :      
2 = 12 % 10      
12 = 2 + 1 * 10     
1 = 12 /10     

step 3 :    
1 = 1 % 10      
121 = 1 + 12 * 10     
0.1 = 1 /10       

<h3> logic    

int copy,r,s;  
s=0;   
copy=no;   
while(no>0)
{  
 r = no % 10 ;  
 s = r + s * 10 ;  
 no = no / 10 ;  
}  
if (copy==s)
return 0; 

return 1;   

<h3> proof 1 % 10 = 1    

Modulo Method      
      
1 /10 = 0.1     
   
0 is whole number.  
1 is fractional number.     
  
whole number * 10   
0 = 0 * 10      
  
fraction number - whole number       
1  = 1 - 0     
  
There for 1 =1 % 10. 

 

 

