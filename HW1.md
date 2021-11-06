1.NOT  
Nand(a=in, b=in, out=out);   
<img src=1.jpg>  
2.AND  
Nand(a=a, b=b, out=AnandB);  
Nand(a=AnandB, b=AnandB, out=out);  

3.OR  
Not(in=a, out=nota);  
Not(in=b, out=notb);   
Nand(a=nota, b=notb, out=out);  

4.XOR  
Nand(a=a, b=b, out= AnandB);  
Or(a=a, b=b, out= AorB);  
And(a=AnandB, b=AorB, out=out);

5.MUX  
Not(in=sel,out=Notsel);  
And(a=a,b=Notsel,out=aNotsel);  
And(a=sel,b=b,out=selb);  
Or(a=aNotsel,b=selb,out=out);  

6.DMUX  
Not(in=sel,out=Notsel);  
And(a=in,b=Notsel,out=a);  
And(a=in,b=sel,out=b);  

