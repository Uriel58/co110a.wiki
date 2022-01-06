1.Memory.hdl  
    CHIP Memory {  
        IN in[16], load, address[15];  
        OUT out[16];  
    ////RAM16本身是一個小型記憶體   
        PARTS:  
		   Not(in=address[14], out=N14);
		   And(a=N14, b=load, out=Mload);  ///屬於RAM16K的load
		   And(a=address[14], b=load, out=Sload);///屬於Screen的load
		
		   RAM16K(in=in, load=Mload, address=address[0..13], out=outM);  /////memory的前身  
		   Screen(in=in, load=Sload, address=address[0..12], out=outS);  /////螢幕的完整控制  
		   Keyboard(out=outK);  ///鍵盤按K來控制
		
		   Mux16(a=outM, b=outSK, sel=address[14], out=out);
		   Mux16(a=outS, b=outK, sel=address[13], out=outSK);
                   ////把三個連接起來
    }  
<img src=Memory.jpg>  	  
2.Computer.hdl   







<img src=Computer.jpg>  	
