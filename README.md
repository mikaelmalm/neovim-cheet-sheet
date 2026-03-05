# Neovim Cheat Sheet

A quick reference for Normal Mode motions and commands.

## Keyboard Layout

|   Key   | Lowercase (Normal) | Uppercase (Shift) |
| :-----: | :----------------- | :---------------- |
|  **`**  | -                  | -                 |
| **1-0** | Numbers            | -                 |
|  **-**  | -                  | -                 |
|  **=**  | -                  | -                 |
|  **q**  | Record Macro       | Ex mode           |
|  **w**  | Next word          | Next WORD         |
|  **e**  | End of word        | End of WORD       |
|  **r**  | Replace char       | Replace mode      |
|  **t**  | Till char          | Till char back    |
|  **y**  | Yank               | Yank line         |
|  **u**  | Undo               | Undo line         |
|  **i**  | Insert before      | Insert at start   |
|  **o**  | Open below         | Open above        |
|  **p**  | Paste after        | Paste before      |
|  **[**  | Misc               | Prev para (`{`)   |
|  **]**  | Misc               | Next para (`}`)   |
|  **a**  | Append after       | Append at end     |
|  **s**  | Subst char         | Subst line        |
|  **d**  | Delete             | Delete to end     |
|  **f**  | Find char          | Find char back    |
|  **g**  | Extra cmds         | Go to EOF         |
|  **h**  | Left               | Top of screen     |
|  **j**  | Down               | Join lines        |
|  **k**  | Up                 | Help              |
|  **l**  | Right              | Bot of screen     |
|  **;**  | -                  | -                 |
|  **'**  | -                  | -                 |
|  **z**  | Fold/scroll        | Quit (ZZ/ZQ)      |
|  **x**  | Delete char        | Delete back       |
|  **c**  | Change             | Change to end     |
|  **v**  | Visual             | Vis Line          |
|  **b**  | Back word          | Back WORD         |
|  **n**  | Next match         | Prev match        |
|  **m**  | Set mark           | Mid of screen     |
|  **,**  | Repeat F/f back    | Un-indent (`<`)   |
|  **.**  | Repeat edit        | Indent (`>`)      |
|  **/**  | Search             | Search back (`?`) |

## Symbols & Special

- `^` : Go to start of line (non-blank)
- `$` : Go to end of line
- `0` : Go to start of line
- `%` : Go to matching pair (e.g., brackets)
- `*` : Search word under cursor
- `#` : Search word under cursor backwards
- `~` : Toggle case of character
- `@` : Play macro (e.g., `@q`)

## CTRL Commands

- `Ctrl+d` : Scroll half page down
- `Ctrl+u` : Scroll half page up
- `Ctrl+f` : Scroll full page down
- `Ctrl+b` : Scroll full page up
- `Ctrl+w` : Window commands (e.g., `Ctrl+w h` to move left)
- `Ctrl+v` : Visual block mode
- `Ctrl+o` : Go to older cursor position
- `Ctrl+i` : Go to newer cursor position
- `Ctrl+r` : Redo

## Command Line (`:`)

- `:w` : Save file
- `:q` : Quit
- `:wq` / `:x` : Save and quit
- `:q!` : Quit without saving (force)
- `:e <file>` : Edit a file
- `:%s/old/new/g` : Search and replace globally
- `:sp` : Split window horizontally
- `:vsp` : Split window vertically

## General Notes

- **Motions:** Use numbers before motions (e.g., `3w` to move 3 words).
- **Operators:** Combine operators with motions (e.g., `d3w` deletes 3 words, `c$` changes to end of line).
- **Text Objects:** Used with operators (e.g., `diw` deletes inner word, `ci"` changes inside quotes).
- **Registers:** Access registers with `"` (e.g., `"ay` yanks into register 'a').
