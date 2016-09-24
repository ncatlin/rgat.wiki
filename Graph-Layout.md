The current node layout scheme (see positionVert in [trace_handler.cpp](https://github.com/ncatlin/rgat/blob/master/tracevis/trace_handler.cpp)) is basically just the first layout I tried that seemed relatively tidy. 

There are almost certainly much clearer ways of doing it.

Lets look at a simple assembly HelloWorld

```
global _main
    extern  _GetStdHandle@4
    extern  _WriteFile@20
    extern  _ExitProcess@4

    section .text
_main:
    ; DWORD  bytes;    
    mov     ebp, esp
    sub     esp, 4
	jmp stuff
	
writestd:
    ; hStdOut = GetstdHandle( STD_OUTPUT_HANDLE)
    push    -11
    call    _GetStdHandle@4
    mov     ebx, eax    

    ; WriteFile( hstdOut, message, length(message), &bytes, 0);
    push    0
    lea     eax, [ebp-4]
    push    eax
    push    (message_end - message)
    push    message
    push    ebx
    call    _WriteFile@20
	ret
	
stuff:
	call writestd
	call writestd
	
    ; ExitProcess(0)
    push    0
    call    _ExitProcess@4

    ; never here
    hlt
message:
    db      'Hello, World', 10
message_end:
```