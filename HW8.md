CPU.hdl  
CHIP CPU {  

    IN  inM[16],instruction[16],reset;           

    OUT outM[16],writeM,addressM[15],pc[15];          

    PARTS:  
    Or16(a=false, b=instruction, out[15]=isC,  
    out[12]=a, out[11]=c1, out[10]=c2, out[9]=c3, out[8]=c4, out[7]=c5, out[6]=c6,   
    out[5]=d1, out[4]=d2, out[3]=d3, out[2]=j1, out[1]=j2, out[0]=j3);  
    ///14 13不用  C1-6 d1-3 j1-3 表示  
    Not(in=isC, out=isA);              
    And(a=isC, b=d1, out=AluToA);     
    Or(a=isA, b=AluToA, out=Aload);  
     
    Mux16(a=instruction, b=ALUout, sel=isC, out=Ain);  

    ARegister(in=Ain, load=Aload, out=Aout, out[0..14]=addressM);     
    ///只有 isA OR isC&&d1傳到Register  
     
    And(a=isC, b=d2, out=Dload);  
    DRegister(in=ALUout, load=Dload, out=Dout);   
    ////跟ARegister類似   
    
    Mux16(a=Aout, b=inM, sel=a, out=AorM);  
    ALU(x=Dout, y=AorM, zx=c1, nx=c2, zy=c3, ny=c4, f=c5, no=c6, out=ALUout, out=outM, zr=zr, ng=ng);  
    ///真正的ALU  
    
    Or(a=ng, b=zr, out=ngzr);  ////JLE    
    Not(in=ngzr, out=gt);     ////JGT前身               
    And(a=ng, b=j1, out=passLT);    ////JLT      
    And(a=zr, b=j2, out=passEQ);    ////JEQ        
    And(a=gt, b=j3, out=passGT);    ////JGT        
    Or(a=passLT, b=passEQ, out=passLE); ///JLE  
    Or(a=passLE, b=passGT, out=pass);  ////大小等於合併  
    And(a=isC, b=pass, out=PCload);   ////變成PC的load      
    PC(in=Aout, load=PCload, inc=true, reset=reset, out[0..14]=pc);   ////真正的PC  

    
    And(a=isC, b=d3, out=writeM);   
    /////writeM的輸出  
}  
 
    

<img src=CPU.jpg>
