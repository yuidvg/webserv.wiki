**Nonblocking I/O多重化を理解する為までのステップ**
>
> 1. ソケットと通信。
> 2. ブロッキングとノンブロッキングの違いを理解。 
> 3. ノンブロッキングのI/O多重化
> 4. ソケットと通信した状態でノンブロッキングのI/O多重化

### 1. ソケットと通信
[【C言語】ソケット通信について解説](https://daeudaeu.com/socket/) <br>
[【C言語】簡単な「HTTPサーバー」を作る](https://daeudaeu.com/c-http-server/)

### 2. ブロッキングとノンブロッキングの違いを理解。 
**Blocking**
```c++
#include <iostream>
#include <unistd.h>
#include <cstring>

int main() {
    int pipefd[2];
    pipe(pipefd);

    // デフォルトはブロッキングモード

    pid_t pid = fork();
    if (pid == 0) {
        sleep(3);
        const char *message = "Hello from child!";
        write(pipefd[1], message, strlen(message) + 1);
        close(pipefd[0]);
        close(pipefd[1]);
        exit(0);
    } else {
        char buffer[1024];
        ssize_t bytesRead;

        std::cout << "Waiting for data..." << std::endl;
        
        bytesRead = read(pipefd[0], buffer, sizeof(buffer));
        if (bytesRead > 0) {
            std::cout << "Received: " << buffer << std::endl;
        } else {
            std::cerr << "Read error" << std::endl;
        }

        close(pipefd[0]);
        close(pipefd[1]);
    }

    return 0;
}
```
**non-Blocking**
```c++
#include <iostream>
#include <unistd.h>
#include <fcntl.h>
#include <cerrno>

int main() {
    int pipefd[2];
    pipe(pipefd);

    // ノンブロッキングの設定
    int flags = fcntl(pipefd[0], F_GETFL, 0);
    fcntl(pipefd[0], F_SETFL, flags | O_NONBLOCK);

    pid_t pid = fork();
    if (pid == 0) {
        sleep(3);
        const char *message = "Hello from child!";
        write(pipefd[1], message, strlen(message) + 1);
        close(pipefd[0]);
        close(pipefd[1]);
        exit(0);
    } else {
        char buffer[1024];
        ssize_t bytesRead;

        while (true) {
            bytesRead = read(pipefd[0], buffer, sizeof(buffer));
            if (bytesRead > 0) {
                std::cout << "Received: " << buffer << std::endl;
                break;
            } else if (bytesRead == -1 && (errno == EAGAIN || errno == EWOULDBLOCK)) {
                std::cout << "No data yet. Trying again in 1 second..." << std::endl;
                sleep(1);
            } else {
                break;
            }
        }

        close(pipefd[0]);
        close(pipefd[1]);
    }

    return 0;
}
```
### 3. ノンブロッキングのI/O多重化
```c++
#include <iostream>
#include <unistd.h>
#include <fcntl.h>
#include <cerrno>
#include <sys/select.h>
#include <cstring>

int main() {
    int pipefd[2];
    pipe(pipefd);

    // ノンブロッキングの設定
    int flags = fcntl(pipefd[0], F_GETFL, 0);
    fcntl(pipefd[0], F_SETFL, flags | O_NONBLOCK);

    pid_t pid = fork();
    if (pid == 0) {
        sleep(3);
        const char *message = "Hello from child!";
        write(pipefd[1], message, strlen(message) + 1);
        close(pipefd[0]);
        close(pipefd[1]);
        exit(0);
    } else {
        fd_set readfds;
        FD_ZERO(&readfds);
        FD_SET(pipefd[0], &readfds);

        int result = select(pipefd[0] + 1, &readfds, NULL, NULL, NULL);
        if (result > 0 && FD_ISSET(pipefd[0], &readfds)) {
            char buffer[1024];
            ssize_t bytesRead = read(pipefd[0], buffer, sizeof(buffer));
            if (bytesRead > 0) {
                buffer[bytesRead] = '\0';
                std::cout << "Received: " << buffer << std::endl;
            } else {
                std::cerr << "Read error" << std::endl;
            }
        }

        close(pipefd[0]);
        close(pipefd[1]);
    }

    return 0;
}
```
### 4. ソケットと通信した状態でノンブロッキングのI/O多重化
[非ブロッキング入出力および select()](https://www.ibm.com/docs/ja/i/7.1?topic=designs-example-nonblocking-io-select)


