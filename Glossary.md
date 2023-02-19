# Supported Words

### `DUP`
`( a -- a a )`

*Duplicates the cell on top of the data stack.*

### `DROP`
`( a b -- b )`

*Removes the cell on top of the data stack.*

### `2DROP`
`( a b c d -- a b )`

*Removes two cells from the top of the data stack.*

### `NIP`
`( a b c -- a c )`

*Removes the second cell from the top of the data stack.*

### `>R`
`( a -- R: a )`

*Removes the cell from the top of the data stack and pushes it onto the return stack.*

### `R>`
`( R: a -- a )`

*Removes the cell from the top of the return stack and pushes it onto the data stack.*

### `SWAP`
`( a b -- b a )`

*Swaps the order of the two cells on top of the data stack.*

### `OVER`
`( a b -- a b a )`

*Duplicates the second cell from the top of the data stack.*

### `YONDER`
`( a b c -- a b c a )`

*Duplicates the third cell from the top of the data stack.*

### `@`
`( address -- a )`

*Fetches the cell stored at* `address` *and pushes it onto the data stack.*

### `C@`
`( address -- b )`

*Fetches the byte stored at* `address` *and pushes it onto the data stack.*<sup>[*](#byte-conversion)</sup>

### `!`
`( a address -- )`

*Stores the cell* `a` *at* `address`*.*

### `C!`
`( a address -- )`

*Converts* `a` *into a byte and then stores it at* `address`*.*

### `+`
`( a b -- c )`

*Adds the two cells on top of the data stack and pushes back the result.*

### `-`
`( a b -- c )`

*Subtracts the two cells on top of the data stack and pushes back the result.*

### `&`
`( a b -- c )`

*Bitwise ANDs the two cells on top of the data stack and pushes back the result.*

### `|`
`( a b -- c )`

*Bitwise ORs the two cells on top of the data stack and pushes back the result.*

### `^`
`( a b -- c )`

*Bitwise XORs the two cells on top of the data stack and pushes back the result.*

### `NEG`
`( a -- b )`

*Bitwise NOTs the cell on top of the data stack.*

### `HERE`
`( -- address )`

*Pushes the address of the HERE pointer variable onto the data stack.*

### `,`
`( a -- )`

*Stores* `a` *at the address pointed to by* `HERE` *and increments* `HERE` *by the size of a cell.*

### `C,`
`( a -- )`

*Converts* `a` *into a byte and then stores it at the address pointed to by* `HERE`*.* `HERE` *is then incremented by the size of one byte.*

### `CELLS`
`( a -- b )`

*Converts* `a` *from a count of cells into a count of bytes.*

### Byte Conversion
*Maintains stack cell alignment by converting the fetched byte to a cell.*
