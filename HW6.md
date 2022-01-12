1.RAM64(16-bit / 64-register memory)  
CHIP RAM64 {  
    IN in[16], load, address[6];   
    OUT out[16];    
 
    PARTS:
    DMux8Way(in=load, sel=address[3..5], a=L0, b=L1, c=L2, d=L3, e=L4, f=L5, g=L6, h=L7);    
    
    RAM8(in=in,  load=L0, address=address[0..2], out=o0);   
    RAM8(in=in,  load=L1, address=address[0..2], out=o1);   
    RAM8(in=in,  load=L2, address=address[0..2], out=o2);       
    RAM8(in=in,  load=L3, address=address[0..2], out=o3);   
    RAM8(in=in,  load=L4, address=address[0..2], out=o4);   
    RAM8(in=in,  load=L5, address=address[0..2], out=o5);    
    RAM8(in=in,  load=L6, address=address[0..2], out=o6);    
    RAM8(in=in,  load=L7, address=address[0..2], out=o7);    

    Mux8Way16(a=o0, b=o1, c=o2, d=o3, e=o4, f=o5, g=o6, h=o7, sel=address[3..5], out=out);    
}
<img src=RAM64.jpg>     
2.RAM512(16-bit / 512-register memory)  
CHIP RAM512 {  
    IN in[16], load, address[9];  
    OUT out[16];  

    PARTS:  
    DMux8Way(in=load, sel=address[6..8], a=L0, b=L1, c=L2, d=L3, e=L4, f=L5, g=L6, h=L7);  
    
    RAM64(in=in,  load=L0, address=address[0..5], out=o0);  
    RAM64(in=in,  load=L1, address=address[0..5], out=o1);  
    RAM64(in=in,  load=L2, address=address[0..5], out=o2);  
    RAM64(in=in,  load=L3, address=address[0..5], out=o3);   
    RAM64(in=in,  load=L4, address=address[0..5], out=o4);   
    RAM64(in=in,  load=L5, address=address[0..5], out=o5);  
    RAM64(in=in,  load=L6, address=address[0..5], out=o6);    
    RAM64(in=in,  load=L7, address=address[0..5], out=o7);  

    Mux8Way16(a=o0, b=o1, c=o2, d=o3, e=o4, f=o5, g=o6, h=o7, sel=address[6..8], out=out);   
}
<img src=RAM512.jpg>    
3.RAM4K(16-bit / 4096-register memory)    
CHIP RAM4K {  
    IN in[16], load, address[12];  
    OUT out[16];  

    PARTS:  
    DMux8Way(in=load, sel=address[9..11], a=L0, b=L1, c=L2, d=L3, e=L4, f=L5, g=L6, h=L7);  
    
    RAM512(in=in,  load=L0, address=address[0..8], out=o0);   
    RAM512(in=in,  load=L1, address=address[0..8], out=o1);  
    RAM512(in=in,  load=L2, address=address[0..8], out=o2);  
    RAM512(in=in,  load=L3, address=address[0..8], out=o3);  
    RAM512(in=in,  load=L4, address=address[0..8], out=o4);  
    RAM512(in=in,  load=L5, address=address[0..8], out=o5);  
    RAM512(in=in,  load=L6, address=address[0..8], out=o6);  
    RAM512(in=in,  load=L7, address=address[0..8], out=o7);  

    Mux8Way16(a=o0, b=o1, c=o2, d=o3, e=o4, f=o5, g=o6, h=o7, sel=address[9..11], out=out);  
}   
<img src=RAM4K.jpg>    
4.RAM16K(16-bit / 16384-register memory)  
CHIP RAM16K {  
    IN in[16], load, address[14];  
    OUT out[16];  

    PARTS:  
    DMux4Way(in=load, sel=address[12..13], a=L0, b=L1, c=L2, d=L3);  
    
    RAM4K(in=in,  load=L0, address=address[0..11], out=o0);  
    RAM4K(in=in,  load=L1, address=address[0..11], out=o1);  
    RAM4K(in=in,  load=L2, address=address[0..11], out=o2);  
    RAM4K(in=in,  load=L3, address=address[0..11], out=o3);  

    Mux4Way16(a=o0, b=o1, c=o2, d=o3, sel=address[12..13], out=out);  
}  
<img src=RAM16K.jpg>     
1-4都是類似的東西    
5.PC(16-bit program counter)  
CHIP PC {  
    IN in[16],load,inc,reset;  
    OUT out[16];  

    PARTS:  
    
    Register(in=if3, load=true, out=o, out=out);    
    Inc16(in=o, out=oInc);    
    
    Mux16(a=o,   b=oInc,  sel=inc,   out=if1); //////inc = 0-->不變  
    Mux16(a=if1, b=in,    sel=load,  out=if2); ////////load = 1 跑inc  
    Mux16(a=if2, b=false,  sel=reset, out=if3);  /////執行reset時變0
}

<img src=PC.jpg>    