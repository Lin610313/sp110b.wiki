# SQLite C
## SQLite 數據庫
```
嵌入式關係數據庫引擎

```
## The sqlite3 tool
```
The sqlite3 tool is a terminal based frontend to the SQLite library. It evaluates queries interactively and displays the results in multiple formats. It can also be used within scripts. It has its own set of meta commands including .tables, .load, .databases, or .dump. To get the list of all instructions, we type the .help command.
```
## C99
```
This tutorial uses C99. For GNU C compiler, we need to use the -std=c99 option. For Windows users, the Pelles C IDE is highly recommended. (MSVC does not support C99.)

int rc = sqlite3_open("test.db", &db);
In C99, we can mix declarations with code. In older C programs, we would need to separate this line into two lines.
```