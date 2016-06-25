# CODE STYLE
- Indentation is with tabs [ standard length - 8 ]
- No more than 3 tabs to start a line, at that point a separate function is needed.
- Every function starts with a shortened project name: JL_Lib = "jl"
	- Then is followed by an underscore and file name minus "JL": "jl_mem"
	- After that there's another underscore and then the function name : "jl_mem_clr"
- Internal library functions end in "__" ( double underscore )
- Functions available to the library user have nothing appended to them.
- Each file represents a subsystem.  JLmem.c represents memory management.
- General layout of a file:
```c
/*
 * JL_lib
 * Copyright (c) 2015 Jeron A. Lau 
*/
/** \file
 * examplefile.c
 *	example description
**/

// Includes.

// Prototypes & Constants.

/** @cond **/

// Where all the static functions go.

/** @endcond **/

// Where all the global functions go - the ones that
// The person who programs has access to.

/** @cond **/

// Where all the Exported To Other Module functions go
// The ones the programmer doesn't have access to but
// can't be static.

/** @endcond **/

/***   #End of File   ***/
```
Function naming:
__Whenever there's an object being modified by functions use:__

| Term | Meaning |
| ------------- |-------------| 
| new |	create the object. |
| old |	delete the object. |
| set |	set the object's data. |
| get |	get the object's data |
| use |	start using the object. |
| off |	stop using the object. |
| rsz |	resize or redraw the object. |
| rdr |	redraw the object |
| drw |	draw the object on the screen. |
| rnl |	run the object's loop. |
| ist |	get whether it's initialized/active. |
__Subsystems Functions:__

| Term | Meaning |
| ------------- |-------------| 
| init | run when subsystem is initialized. |
| loop | run every frame. |
| resz | run when window is resized. |
| kill | run when subsystem is ready to be shutdown. |