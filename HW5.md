1.Bit  
CHIP Bit {  
    IN in,load;  
    OUT out;  

    PARTS:  
       Mux(b=in,a=o,sel=load,out=Muxab);   
       DFF(in=Muxab,out=o,out=out);   
}   
<img src=Bit.jpg>  
2.Register(16-bit)  
CHIP Register {   
    IN in[16], load;   
    OUT out[16];  

    PARTS:  
    Bit(in=in[15], load=load, out=out[15]); 
    Bit(in=in[14], load=load, out=out[14]);   
    Bit(in=in[13], load=load, out=out[13]);  
    Bit(in=in[12], load=load, out=out[12]);    
    Bit(in=in[11], load=load, out=out[11]);        
    Bit(in=in[10], load=load, out=out[10]);       
    Bit(in=in[9],  load=load, out=out[9]);    
    Bit(in=in[8],  load=load, out=out[8]);    
    Bit(in=in[7],  load=load, out=out[7]);  
    Bit(in=in[6],  load=load, out=out[6]);     
    Bit(in=in[5],  load=load, out=out[5]); 
    Bit(in=in[4],  load=load, out=out[4]);    
    Bit(in=in[3],  load=load, out=out[3]);    
    Bit(in=in[2],  load=load, out=out[2]);   
    Bit(in=in[1],  load=load, out=out[1]);     
    Bit(in=in[0],  load=load, out=out[0]);  
}  
<img src=Register.jpg>  
3.RAM8(16-bit / 8-register memory)   
CHIP RAM8 {
    IN in[16], load, address[3];   
    OUT out[16];  

    PARTS:    
    DMux8Way(in=load, sel=address, a=L0, b=L1, c=L2, d=L3, e=L4, f=L5, g=L6, h=L7);   
    
    Register(in=in, load=L0, out=r0);   
    Register(in=in, load=L1, out=r1);     
    Register(in=in, load=L2, out=r2);      
    Register(in=in, load=L3, out=r3);       
    Register(in=in, load=L4, out=r4);        
    Register(in=in, load=L5, out=r5);      
    Register(in=in, load=L6, out=r6);      
    Register(in=in, load=L7, out=r7);      
    
    Mux8Way16(a=r0, b=r1, c=r2, d=r3, e=r4, f=r5, g=r6, h=r7, sel=address, out=out);   
}   
<img src=RAM8.jpg>