Design: Automated SaltStack Duplicate Minion ID Remediation
===========================================================

1\. Problem Statement: The "Auth Storm"
---------------------------------------

In a SaltStack environment, when a minion attempts to authenticate with an ID that is already **Accepted** on the Master but provides a different public key (common in VM cloning), it creates a conflict state:

*   **Key Mismatch:** The Master identifies that the incoming key for `minion-01` does not match the stored key for `minion-01`.
*   **Event Generation:** The Master denies the authentication and publishes a `salt/auth` event with `act: denied` and `result: False`.
*   **Premature termination:** By default, the "Denied" minion (the clone) would received a rejection from master and exit completely from salt-minion.service. This leads the machine to a unresponsive state because salt-master simply cannot talk to a dead minion.


2\. Remediation Architecture
----------------------------

The solution uses an event-driven architecture to identify the collision and proactively move the "Accepted" minion to a unique identity, vacating the original ID for the newcomer.

### A. Detection Layer (Reactor)

The Reactor monitors the Master’s event bus. It acts as a filter to ensure remediation only occurs on "naked" IDs.

*   **Logic:** It triggers only on `denied` events.
*   **Verifier:** Currently it does not have a verifier because I assume ID duplication is the only cause to denied key when I first implemented the solution. However, the other occasion of a public key mismatch could be the result of minion's old keys being deleted locally. Upon trying to connect to master with a new key, it will trigger the same event because it'd be denied. Luckily, the orchestrate runner runs regardless and deletes the old key on the master. Therefore, whenever minion retries again, it will connect. Of course, this is in theory and there are solution to verify if a denied event is actually an ID Duplication.  

### B. Coordination Layer (Orchestrate Runner)

The Orchestrator manages the transition. It is designed to be **atomic**; it performs the cleanup even if the minion does not report success, as renaming inherently disrupts the communication channel.

1.  **Detached Shell Execution:** The Orchestrator sends a `cmd.run` command to the **currently accepted** minion. This ensures that even when the Salt Minion service is killed during the restart, the shell script continues to run in the OS background.
2.  **Hardware-Deterministic Naming:** The script uses the local `/etc/machine-id` to generate a unique suffix (e.g., `m1-a8b2`). This ensures the new ID is unique to that specific hardware and remains consistent.
3.  **Local PKI Wipe:** The script wipes local keys (`minion.pem`/`minion.pub`) to force the generation of a unique cryptographic identity. This is optional for most case but a crucial security risk if it's a VM clone because the they both have the exact same key. Removing and regenerating a set of keys at restart is recommended to distinguish between these machines and prevent impersonating. 
4.  **Master Key Deletion:** After a 2-second buffer, the Orchestrator deletes the old ID from the Master's PKI store. This clears both the "Accepted" record and the "Denied" bottleneck.


3\. Justification of Design
---------------------------

*   **Process Independence:** A more salt-y solution would be running the command using `salt-call service.restart` instead of running a subshell bash script `systemctl restart salt-minion`. In this case, to guarantee completion of all the commands, utilising a detached subshell bypasses the limitation where a restarting runner action after renaming is unable to locate the correct minion.
*   **Unconditional Cleanup:** Removing `require` statements between the rename and the key deletion ensures that the Master's "memory" is wiped even if the minion's network socket drops during the rename.


4\. Resilience Configuration
----------------------------

To ensure the "Denied" minion survives the window while the Orchestrator is working, the minion configuration must be adjusted to override default fatal-error behaviours.

### Minion Configuration (`/etc/salt/minion.d/master.conf`)

These settings prevent the minion from giving up after the initial rejection:

```
# Force the minion to keep trying even if the Master rejects the key
reject_retry: True

# The wait time between retry attempts after a rejection.
# Set to 60s to allow the Orchestrator to finish renaming the other minion.
acceptance_wait_time: 60
```

**Why `acceptance_wait_time`?**

Without a wait time, the rejected minion would retry immediately and repeatedly. This creates a "Job Queue Storm" where the Reactor fires multiple remediation jobs for the same ID before the first job has finished. By enforcing a 60-second wait, we allow the Orchestrator to cleanly finish renaming the original minion before the second minion attempts to connect again.

_Note: A systemd watchdog (Restart=always) is also recommended to ensure the service recovers from unexpected exits._


5\. Summary of Flow
-------------------

1.  **Minion B** (Clone) triggers a `denied` event.
2.  **Reactor** filters the event and fires the **Orchestrator**.
3.  **Orchestrator** tells **Minion A** (Original) to rename itself to `id-machineid`.
4.  **Minion A** writes its new ID, wipes local keys, and restarts in a detached background process.
5.  **Master** deletes the old `id` key records.
6.  **Minion B** (waiting via `acceptance_wait_time`) retries its connection.
7.  **Result:** Both minions appear as new, unaccepted keys with unique, hardware-linked IDs.
