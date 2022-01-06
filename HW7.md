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
2.Fill.asm(仲彥贊助)     
0	@24576  
1	D=M  
2	@0  
3	D;JEQ  
4	@8192  
5	D=A    
6	@10    
7	M=D  
8	@16384   
9	D=A   
10	A=D   
11	D=D+1    
12	M=-1    
13	@10   
14	M=M-1     
15	M;JNE  
16	@24576  
17	D=M  
18	@16  
19	D;JNE   
20	@8192    
21	D=A   
22	@26     
23	M=D  
24	@16384  
25	D=A  
26	A=D  
27	D=D+1  
28	M=0  
29	@26  
30	M=M-1  
31	M;JNE  
32	@0  
33	0;JMP  
/////按英文輸入任意鍵可填滿，鍵盤和螢幕的互動    
////memory screen map 區間16384-24575 KEYBOARD為24576  
<img src=Fill.png>  
<img src=Fill1.png>  