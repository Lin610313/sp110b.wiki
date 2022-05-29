# hello fork
```
user@DESKTOP-96FRN6B MSYS /d/ccc/course/sp2/os/fork/01-hello
$ gcc fork1.c -o fork1

user@DESKTOP-96FRN6B MSYS /d/ccc/course/sp2/os/fork/01-hello
$ ./fork1
11124 : Hello world!
13728 : Hello world!
14492 : Hello world!
10256 : Hello world!

user@DESKTOP-96FRN6B MSYS /d/ccc/course/sp2/os/fork/01-hello
$ ./fork1
2616  : Hello world!
32    : Hello world!
3896  : Hello world!
6580  : Hello world!

```

## 计算机系统漫游
```
Computer Systems: A Programmer’s Perspective,是计算机导论课程的教材,已被全世界范围内的200多所大学用作教材，两位教授分别是 [Randal E. Bryant]和 [David R. O’Hallaron]，该书的简体中文版名称是《深入理解计算机系統》,它糅合了计算机组成与体系结构，操作系统，链接与装载，程序优化，现代存储器，网络等基础知识，大部分时候，其中的每一章（甚至是一小节）都可以再次扩展成一本书来讲授，因此对于计算机初学者或者非CS专业出身的人来说，它会告诉你，要想成为一名优秀的程序员，你必须理解哪些计算机底层原理，或者说在你今后的自学过程中，应该重点学习哪些课程，换句话说，这是一本难得的可以当作计算机专业权威入门指南的书籍，或者说其中的内容可能会伴随你的整个程序员职业生涯。
```
## 高效 Web 伺服器開發
```
探討 seHTTPd 的設計和實作議題，涵蓋並行處理、I/O 模型、epoll、React pattern，和 Web 伺服器在事件驅動架構的考量。
```
## TCP 伺服器的實作挑戰
```
TCP 伺服器的流程是先 listen於某個 port，呼叫 accept 等待客戶端的連線，等客戶端連線後會返回一個 fd (file descriptor)，自指定 fd 進行 read，以 TCP echo 來說，對應的處置方式即 write 同樣的資料到該 fd，然後重新 accept
```
```
/* Enter an infinite loop to respond to client requests */
    while (1) {
        /* Wait for a connection, then accept() it */
        if ((conn_s = accept(list_s, NULL, NULL)) < 0) exit(EXIT_FAILURE);

        /* Retrieve an input line from the connected socket */
        for (size_t n = 1; n < MAX_LINE - 1; n++) {
            ssize_t rc;
            char c;
            if ((rc = read(conn_s, &c, 1)) == 1) {
                *buffer++ = c;
                if (c == '\n') break;
            } else if (rc == 0) break;
            else {
                if (errno == EINTR) continue;
                break;
            }
        }
        *buffer = 0;

        /* simply write it back to the same socket */
        size_t nleft = strlen(buffer);
        while (nleft > 0) {
            ssize_t nwritten;
            if ((nwritten = write(conn_s, buffer, nleft)) <= 0) {
                if (errno == EINTR) nwritten = 0;
                break;
            }
            nleft -= nwritten;
            buffer += nwritten;
        }

        /*  Close the connected socket  */
        if (close(conn_s) < 0) exit(EXIT_FAILURE);
    }
```
## I/O 事件模型
```
半雙工 (half-duplex): 允許二台裝置之間的雙向資料傳輸，但不能同時進行
因此同一時間只允許一裝置傳送資料，若另一裝置要傳送資料，需等原來傳送資料的裝置傳送完成後再處理

全雙工 (full-duplex): 允許二台裝置間同時進行雙向資料傳輸


```