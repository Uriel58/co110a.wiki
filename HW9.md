1.Memory.hdl  

	Not(in=address[14], out=N14);  
	And(a=N14, b=load, out=Mload);  ///屬於memory的load  
	And(a=address[14], b=load, out=Sload);  ///屬於Screen的load  
		
	RAM16K(in=in, load=Mload, address=address[0..13], out=outM);  
	Screen(in=in, load=Sload, address=address[0..12], out=outS);  
	Keyboard(out=outK);  
		
	Mux16(a=outS, b=outK, sel=address[13], out=outSK);
        Mux16(a=outM, b=outSK, sel=address[14], out=out);  
	  
2.Computer.hdl   
