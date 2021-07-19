This page demostrates the concurrent and sync of multi-thread/process using Python notebook.

* [Multithreading in Python | Set 1](https://www.geeksforgeeks.org/multithreading-python-set-1/)
* [Multithreading in Python | Set 2 (Synchronization)](https://www.geeksforgeeks.org/multithreading-in-python-set-2-synchronization/?ref=rp)
* [Synchronization by using Semaphore in Python](https://www.geeksforgeeks.org/synchronization-by-using-semaphore-in-python/?ref=rp)

  Choose and let students input the code in the classroom and gain practice.


* [Multiprocessing in Python | Set 1 (Introduction)](https://www.geeksforgeeks.org/multiprocessing-python-set-1/)
* multiprocessing of fork in python, run following code in python instead of notebook;

```
# Python code to create child process 
import os
  
def parent_child():
    n = os.fork()
  
    # n greater than 0  means parent process
    if n > 0:
        print(n)
        print("Parent process and id is : ", os.getpid())
  
    # n equals to 0 means child process
    else:
        print(n)
        print("Child process and id is : ", os.getpid())
# Driver code
parent_child()
```

* multithread with semaphore, one thread print left, another print right ,one by one. using two semaphores, and initialize one to 1, another 0.
```
import threading
import time

def thread_left(s1,s2):
    for _ in range(10):
        s1.acquire()
        print("left")
        s2.release()
        time.sleep(1)


def thread_right(s1,s2):
    for _ in range(10):
        s2.acquire()
        print("right")
        s1.release()
        time.sleep(1)



def main_task():
    s1 = threading.Semaphore(1)
    s2 = threading.Semaphore(0)

    t1 = threading.Thread(target=thread_left, args=(s1,s2,))
    t2 = threading.Thread(target=thread_right, args=(s1,s2,))

    t1.start()
    t2.start()

    t1.join()
    t2.join()

if __name__ == "__main__":
    main_task()
```

* [Multiprocessing in Python | Set 2 (Communication between processes)](https://www.geeksforgeeks.org/multiprocessing-python-set-2/?ref=rp)