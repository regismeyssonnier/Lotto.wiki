This is the code who search the **5 numbers** + **1 star number**.

The function **is_in** searchs if the number is already selected.


```assembly

    is_in:
    	enter 0, 0
    
    	mov r8b, [rbp+32]
    	mov r9b, [rbp+24]
    	mov r10, [rbp+16]
    	mov rax, 0
    
    	mov rbx, 0
    
    lp:
    	cmp byte[r10+rbx], r8b
    	jne inclp
    	cmp byte[r10+rbx+1], r9b
    	jne inclp
    	je end_is_in1
    	
    inclp:
    	add rbx, 2
    	cmp rbx, r12
    	jge end_is_in0
    	jmp lp
    		
    end_is_in0:
    	mov rax, 0
    	jmp end_is_in2
    
    end_is_in1:
    	mov rax, 1
    
    end_is_in2:
    	
    
    	leave
    	ret
    
    ;-------------------------------------

    get_numbers:
    	enter 0, 0
    	
    	mov rsi, [rbp+32]
    	mov rdi, [rbp+24]
    	mov rdx, [rbp+16]
    
    	mov rcx, 0
    	mov rbx, 0
    tchns:	
    	cmp byte[rsi+rcx], 0x30
    	je ones
    	cmp byte[rsi+rcx], 0x31
    	jg inc_tchns
    	cmp byte[rsi+rcx+1], 0x30
    	jg inc_tchns
    	jmp addns
    	
    ones:
    	cmp byte[rsi+rcx+1], 0x31
    	jl inc_tchns
    
    addns:
    	mov r10, 0
    	mov r10b, byte[rsi+rcx]
    	push r10
    	mov r10, 0
    	mov r10b, byte[rsi+rcx+1]
    	push r10
    	mov r10, r13
    	add r10, 10
    	push r10
    	call is_in
    	cmp rax, 1
    	je inc_tchns
    
    	mov r10b, byte[rsi+rcx]
    	mov byte[rdi+rdx], r10b
    	mov r10b, byte[rsi+rcx+1]
    	mov byte[rdi+rdx+1], r10b
    	
    	jmp end_tchns
    	
    inc_tchns:
    	add rcx, 2
    	cmp rcx, 4096
    	je end_tchns
    	jmp tchns	
    
    end_tchns:
    
    	leave
    	ret
    ;------------------------------------

    get_number:
    	enter 0, 0
    	
    	mov rsi, [rbp+32]
    	mov rdi, [rbp+24]
    	mov rdx, [rbp+16]
    
    	mov rcx, 0
    	mov rbx, 0
    tchn:	
    	cmp byte[rsi+rcx], 0x30
    	je one
    	cmp byte[rsi+rcx], 0x34
    	jle addn
    	jg inc_tchn
    	;cmp byte[rsi+rcx+1], 0x30
    	;jg inc_tchn
    	
    one:
    	cmp byte[rsi+rcx+1], 0x31
    	jl inc_tchn

    addn:
    	mov r10, 0
    	mov r10b, byte[rsi+rcx]
    	push r10
    	mov r10, 0
    	mov r10b, byte[rsi+rcx+1]
    	push r10
    	push r13
    	call is_in
    	cmp rax, 1
    	je inc_tchn
    
    	mov r10b, byte[rsi+rcx]
    	mov byte[rdi+rdx], r10b
    	mov r10b, byte[rsi+rcx+1]
    	mov byte[rdi+rdx+1], r10b
    	
    	jmp end_tchn
    	
    inc_tchn:
    	add rcx, 2
    	cmp rcx, 4096
    	je end_tchn
    	jmp tchn	

    end_tchn:
    
    	leave
    	ret
    
    ;-----------------------------
    get_5:
    	enter 0, 0
    
    sgr:
    	push r15
    	push 4096
    	push 1;2048
    	call getrandom
    
    	
    	cmp rax, -1
    	je error
    
    	
    start:
    
    	mov rcx, 0
    	mov rbx, 0
    chn:
    	cmp byte[r15+rcx], 0x30
    	jl inc_chn
    	cmp byte[r15+rcx], 0x39
    	jg inc_chn
    	mov sil, byte[r15+rcx]
    	mov byte[r14+rbx], sil
    	inc rbx	
    	cmp rbx, 4096
    	je end_chn
    inc_chn:
    	inc rcx
    	cmp rcx, 4096
    	je end_chn
    	jmp chn
    end_chn:
    
    	push r14
    	push r13
    	push r12
    	call get_number
    	

    	add r12, 2
    	cmp r12, 10
    	jl sgr
    
    	leave
    	ret
    
    ;--------------------------------
    get_STAR:
    
    	enter 0, 0
    
    sgrs:
    	push r15
    	push 4096
    	push 1;2048
    	call getrandom

	
    	cmp rax, -1
    	je error
    
    starts:
    
    	mov rcx, 0
    	mov rbx, 0
    chns:
    	cmp byte[r15+rcx], 0x30
    	jl inc_chns
    	cmp byte[r15+rcx], 0x39
    	jg inc_chns
    	mov sil, byte[r15+rcx]
    	mov byte[r14+rbx], sil
    	inc rbx	
    	cmp rbx, 4096
    	je end_chns
    inc_chns:
    	inc rcx
    	cmp rcx, 4096
    	je end_chns
    	jmp chns
    end_chns:

    	
    	push r14
    	push r13
    	push r12
    	call get_numbers
    	
    
    	add r12, 2
    	cmp r12, 12
    	jl sgrs
    
    	leave
    	ret