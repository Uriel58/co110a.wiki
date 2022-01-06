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
0	@16384  
1	D=A  
2	@16  
3	M=D  
4	@8192  
5	D=A  
6	@17  
7	M=D  
8	@18  
9	M=0  
10	@18  
11	D=M  
12	@17  
13	D=D-M  
14	@36  
15	D;JEQ  
16	@24576  
17	D=M  
18	@27  
19	D;JEQ  
20	@16  
21	D=M   
22	@18  
23	A=D+M  
24	M=-1  
25	@32  
26	0;JMP    
27	@16  
28	D=M  
29	@18  
30	A=D+M  
31	M=0  
32	@18  
33	M=M+1  
34	@10  
35	0;JMP  
36	@0  
37	0;JMP  
<img src=Fill.png>  