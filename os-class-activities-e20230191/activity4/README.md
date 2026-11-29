# Class Activity 4 — Shared File API

- **Student Name:** Nhel Sokunthika
- **Student ID:** e20230191
- **Partner Name:** Nhean Sonita
- **Partner Student ID:** e20231177
- **Server Machine Owner:** Nhel Sokunthika
- **Server IP Address:** 127.0.0.1 (localhost). 

---

## Task 1: C++ Before Mutex

![C++ before mutex](screenshots/cpp_before_mutex.png)

- Expected score after 20 total client requests: 20
- Actual score: [write your result, e.g. 7]
- What happened: The server created one thread per client, but nothing protected `shared_score.txt`. Several threads read the same old score, waited 200 ms, then each wrote back the same "old + 1" value. Their updates overwrote one another, so some increments were lost and the final score was lower than 20. This is a race condition.

---

## Task 2: C++ After Mutex

![C++ after mutex](screenshots/cpp_after_mutex.png)

- Expected score after 20 total client requests: 20
- Actual score: [write your result, should be 20]
- What changed after adding mutex: `std::lock_guard<std::mutex>` makes the read, sleep, increment and write steps run as one unit, one thread at a time. No update is lost, the server prints the scores in order from 1 to 20, and the final score is always 20.

---

## Task 3: Java Before Synchronized

![Java before synchronized](screenshots/java_before_synchronized.png)

- Expected score after 20 total client requests: 20
- Actual score: [write your result, e.g. 6]
- What happened: The Java server also starts a new thread for each client, and `updateScore` was not synchronized. Multiple threads read the same value from the file, so they wrote back the same result and lost updates. The final score was lower than 20.

---

## Task 4: Java After Synchronized

![Java after synchronized](screenshots/java_after_synchronized.png)

- Expected score after 20 total client requests: 20
- Actual score: [write your result, should be 20]
- What changed after adding synchronized: Adding the `synchronized` keyword to `updateScore` lets only one thread run the method at a time. The read-modify-write sequence can no longer be interleaved, so the final score is always 20.

---

## Questions

1. **Why should clients send requests to the server instead of writing the file directly?**
   If every client writes the file itself, many separate programs can touch it at the same time and it is very hard to control them. With a server, only one program touches the file, and the clients just send requests. This gives one central place to apply protection such as a mutex.

2. **Why does the server still have a race condition before mutex or synchronized?**
   The server creates a separate thread for each client, so many threads run `update_score` at the same moment. Each thread reads the score, waits, then writes score + 1. Without a lock, two or more threads can read the same value and overwrite each other's result, so the file ends up with a lost update.

3. **In the C++ fixed version, what does `std::lock_guard<std::mutex>` protect?**
   It protects the critical section in `update_score`: reading `shared_score.txt`, incrementing the score and writing it back. A thread must hold `file_mutex` to enter this section, and the lock is released automatically when the function ends.

4. **In the Java fixed version, what does `synchronized` protect?**
   It protects the whole `updateScore` method, which reads the file, increments the score and writes it back. Because the method is `static synchronized`, it locks on the class, so only one thread at a time can run it.

5. **Why is the final score expected to be 20 when Student A sends 10 requests and Student B sends 10 requests?**
   Each request adds exactly 1 to the score, which starts at 0. There are 10 + 10 = 20 requests in total, so if no update is lost, the final score is 20.

6. **What could happen if two separate servers update the same file at the same time?**
   A mutex or `synchronized` only protects threads inside one program. Two separate servers have separate locks and do not know about each other, so they can both read the same value and overwrite each other's writes. This causes lost updates or a corrupted file. A solution would need a lock that works across processes, such as file locking, or a single server that owns the file.

---

## Reflection

In C++ I used `std::mutex` with `std::lock_guard`, which locks and unlocks explicitly through an object and releases the lock automatically when it goes out of scope. In Java I used the `synchronized` keyword on the method, which is shorter and built into the language. Both achieve the same goal: only one thread can run the critical section at a time. This activity taught me that when several threads share a resource such as a file, an operation that looks simple (read, add 1, write) can break when threads interleave, and that the shared update must be protected so only one thread can do it at a time. It also showed me that race conditions depend on timing, so the unsafe version does not fail on every run, which makes them easy to miss and important to prevent by design.
