1.Mult.asm  
0	@0  
1	D=A  
2	@2    
3	M=D  ///R2
4	@0  
5	D=M  
6	@16  
7	D;JLE  //D<=0 jump  
8	@1  
9	D=M  
10	@2  
11	M=D+M  // R2 = R2 + R1  
12	@0  
13	M=M-1  //R0 = R0 - 1  
14	@4  
15	0;JMP  
16	@16  
17	0;JMP  
<img src=Mult.png>  
2.Fill.asm(不懂)  
0	@0   
1	D=A  
2	@2  
3	M=D  
4	@0   
5	D=M  
6	@16  
7	D;JLE  
8	@1  
9	D=M  
10	@2  
11	M=D+M  
12	@0  
13	M=M-1  
14	@4  
15	0;JMP  
16	@16  
17	0;JMP  
<img src=Fill.png>  