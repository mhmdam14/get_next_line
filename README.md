# Get Next Line

Get Next Line (GNL) is a 42 project where I implemented a function to read files **line by line**.  
This project helped me strengthen my understanding of pointers, buffers, and dynamic memory management in C.

---

## 🛠️ Features

- Reads a file **one line at a time**  
- Handles **multiple file descriptors** simultaneously  
- Efficient memory allocation and management  
- Works with any file size and line length  

---

## ⚡ Usage

Include the `.c` and `.h` files in your project:

```c
#include "get_next_line.h"
#include <stdio.h>

int main(void)
{
    int fd = open("example.txt", O_RDONLY);
    char *line;

    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }

    close(fd);
    return 0;
}
gcc your_program.c get_next_line.c get_next_line_utils.c -o your_program
./your_program