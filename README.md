# Quantum Vault Deadlock Lab Report
**Student ID:** IDTB110195

---

## Level 1 — Virtual Vault Provisioning
![Checkpoint 1](screenshots/checkpoint1.png)

### Explanation
The df -h output proves both virtual disk images were successfully attached
to loopback devices loop34 and loop35 and mounted as real file systems.
This confirms the OS allocated kernel resources to treat these regular files
as physical block devices, making them accessible as directories.

---

## Level 2 — The Naive Sync
No screenshot required for this level.

---

## Level 3 — The Local Deadlock
![Checkpoint 2.1 - Terminal 1 Frozen](screenshots/checkpoint2.1.png)
![Checkpoint 2.2 - Terminal 2 Frozen](screenshots/checkpoint2.2.png)
![Checkpoint 2.3 - ps aux output](screenshots/checkpoint2.3.png)

### Explanation
The scripts froze because of a Circular Wait deadlock. sync_up locked
Vault Alpha first then waited for Vault Beta. At the same time sync_down
locked Vault Beta first then waited for Vault Alpha. Since neither script
would release its held lock until it acquired the other, both processes
waited forever — a classic deadlock condition.

---

## Level 4 — Site-to-Site Sync (Multiplayer Deadlock)
![Checkpoint 3](screenshots/checkpoint3.png)

### Explanation
Both user accounts froze simultaneously because each script locked its own
local vault and then waited for the other user's vault lock which was already
held. This simulates a distributed denial of service because two separate
systems become completely unresponsive and unable to process any requests
or release any resources until forcefully terminated.

---

## Level 5 — Global Resource Ordering (The Patch)
![Checkpoint 4](screenshots/checkpoint4.png)

### Explanation
By enforcing a strict global lock order (Alpha before Beta for all processes),
the Circular Wait condition was broken. Player B now waits for Alpha before
touching Beta so it cannot form a cycle with Player A. Player A acquires both
locks, completes the sync, and releases them. Player B then safely acquires
both locks in sequence and completes its sync.

---

## Level 6 — Deadlock Recovery (Timeout Patch)
![Checkpoint 5](screenshots/checkpoint5.png)

### Explanation
The timeout strategy keeps the server healthy by preventing processes from
freezing indefinitely. Instead of hanging forever and consuming system
resources, the script detects it cannot acquire the lock within 5 seconds,
aborts cleanly, and frees memory. This keeps the server responsive and
allows other processes to continue running normally.

---

## Level 7 — Safe Ejection (Teardown)
![Checkpoint 6](screenshots/checkpoint6.png)

### Explanation
Proper teardown is critical for system stability because unmounting file
systems before destroying virtual drives ensures all pending writes are
flushed to disk preventing data corruption. Detaching loop devices also
frees kernel resources — leaving orphaned loop devices wastes memory and
can cause errors if the same loop numbers are reused by other processes
or users on the shared server.

