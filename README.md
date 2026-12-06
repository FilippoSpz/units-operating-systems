# Operating Systems

Lab exercises for the Operating Systems course, Computer Engineering, University of Trieste. Each lab lives in its own folder with its original README and full commit history (merged from the former `SO-Lab1` to `SO-Lab5` repositories).

| Folder | What it does | Language |
|---|---|---|
| `lab1` | Address book on a CSV file: view, search, insert and delete entries by email. | Bash |
| `lab2` | Recursively lists a directory and prints inode, type, size, owner and group of each entry. | C |
| `lab3` | Simplified `parallel`: runs a command template once per line of a file, spread across N child processes connected by pipes. | C |
| `lab4` | Car rental manager: view, lock and release cars from a catalog file, with a named POSIX semaphore per car. | C |
| `lab5` | Minimal container: builds a temporary root from a config file (bind mounts and copies) and runs a command in it. | Bash |

## Build and run

Linux or WSL. Run each command from inside the lab folder.

- `lab1`: `chmod +x database.sh`, then `./database.sh view`, `./database.sh search <text>`, `./database.sh insert`, `./database.sh delete <mail>`. It expects `address-book-database.csv` in the current directory.
- `lab2`: `gcc -o directory_viewer Main.c`, then `./directory_viewer <directory>`. The bundled `CMakeLists.txt` refers to `main.c`, so on a case-sensitive filesystem compile with gcc directly.
- `lab3`: `gcc -o parallel main.c`, then `./parallel <params-file> <processes> "<command with %>"`. The `%` is replaced by each line of the params file.
- `lab4`: `gcc -o rental main.c -pthread`, then run `./rental` next to a `catalog.txt` file. Commands: `view`, `lock <id>`, `release <id>`, `quit`.
- `lab5`: needs `bindfs` and `fakechroot`. `chmod +x container.sh`, then `./container.sh conf-file.txt /bin/ls`. Each line of the config file is `<source> <destination>`.
