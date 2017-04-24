## Usage

### Cursor Movement

- ```c
  uart_puts("\033[2J");   // clear screen
  uart_puts("\033[0;0H"); // set cursor to 0,0
  uart_puts("\033[10B");  // move cursor down 10 lines
  uart_puts("\033[5A");   // move cursor up 5 lines
  uart_puts("\r"); // move cursor to the beginning of line
  uart_puts("\n"); // move cursor to next line of the same column
  ```

- ```
  - Position the Cursor:
    \033[<L>;<C>H
       Or
    \033[<L>;<C>f
    puts the cursor at line L and column C.
  - Move the cursor up N lines:
    \033[<N>A
  - Move the cursor down N lines:
    \033[<N>B
  - Move the cursor forward N columns:
    \033[<N>C
  - Move the cursor backward N columns:
    \033[<N>D

  - Clear the screen, move to (0,0):
    \033[2J
  - Erase to end of line:
    \033[K

  - Save cursor position:
    \033[s
  - Restore cursor position:
    \033[u
  ```

## Reference

- [Cursor Movement](http://tldp.org/HOWTO/Bash-Prompt-HOWTO/x361.html)
- [Uart - Stack Overflow](https://electronics.stackexchange.com/questions/8874/is-it-possible-to-send-characters-through-serial-to-go-up-a-line-on-the-console)

