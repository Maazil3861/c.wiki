<h2> Definition : The number is equal to the sum of it's nth power.  For example 153         
   
Solution. 153 is Armstrong number or not.  
  
Step 1 :  
3 = 153 % 10  
27 = 3 * 3 * 3 
27 = 0 + 27      
15 = 153 / 10  

step 2 :   
5 = 15 % 10     
125 =  5 * 5 * 5  
152 = 27 + 125   
1 = 15 / 10  

step 3 :   
1 = 1 % 10   
1 = 1 * 1 * 1    
153 = 152 + 1  
0.1 = 1 / 10  

<h3> logic  
   
int isArmstrong (int no){   
   
int r,power,s;   
power = 0;  
s = 0; 
copy=no        
      
while(no>0){  
r = no % 10   
power = r * r * r 
s = s + power   
no = no / 10  
}  

if(copy==s) return 0;  
return 1;  
}

