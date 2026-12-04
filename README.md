# Linux-IPC-Semaphores
Ex05-Linux IPC-Semaphores

# AIM:
To Write a C program that implements a producer-consumer system with two processes using Semaphores.

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - Sempahores

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## Write a C program that implements a producer-consumer system with two processes using Semaphores.
```

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/ipc.h>
#include <sys/sem.h>
#include <sys/wait.h>

int main() {
    int semid;
    key_t key = ftok("progfile", 65);

    semid = semget(key, 1, 0666 | IPC_CREAT);

    semctl(semid, 0, SETVAL, 1);

    if (fork() == 0) {
        // Producer
        printf("Producer is producing data\n");
        semctl(semid, 0, SETVAL, 0);
        printf("Producer finished\n");
    }
    else {
        wait(NULL);
        // Consumer
        printf("Consumer is consuming data\n");
        semctl(semid, 0, SETVAL, 1);
        printf("Consumer finished\n");
    }

    semctl(semid, 0, IPC_RMID);
    return 0;
}

```
## OUTPUT
$ gcc sem.c -o sem

$ ./sem
```
Producer is producing data
Producer finished
Consumer is consuming data
Consumer finished
```
$ ipcs
```
------ Semaphore Arrays --------
key        semid      owner      perms      nsems
```
# RESULT:
The program is executed successfully.
