1.Memory.hdl  
    CHIP Memory {  
        IN in[16], load, address[15];  
        OUT out[16];  
    ////RAM16本身是一個小型記憶體   
        PARTS:  
		   Not(in=address[14], out=N14);
		   And(a=N14, b=load, out=Mload);  ///屬於RAM16K的load
		   And(a=address[14], b=load, out=Sload);
		
		   RAM16K(in=in, load=Mload, address=address[0..13], out=outM);
		   Screen(in=in, load=Sload, address=address[0..12], out=outS);
		   Keyboard(out=outK);
		
		   Mux16(a=outM, b=outSK, sel=address[14], out=out);
		   Mux16(a=outS, b=outK, sel=address[13], out=outSK);
    }  
	  
2.Computer.hdl   
