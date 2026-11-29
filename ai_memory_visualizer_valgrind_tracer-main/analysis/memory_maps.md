## Program: `aliasing_example.c`

### Step 1: Entering `main()` and Calling `make_numbers(5)` (Lines 22–30)
* **Stack Frames:**
  * `main()`:
    * `a` = `NULL` (`0x0`)
    * `b` = `NULL` (`0x0`)
    * `n` = `5`
  * `make_numbers(n = 5)` *(pushed onto stack)*:
    * `n` = `5` (copy of `main`'s `n`)
    * `i` = `0` -> iterates `0` to `4`
    * `arr` = `0x1030f5030` (local pointer holding the return value of `malloc`)
* **Heap Allocations:**
  * `0x1030f5030` (**20 bytes**: `5 * sizeof(int)` assuming 4-byte `int`):
    * Initialized to `[0, 11, 22, 33, 44]` (`arr[i] = i * 11`) — **Status:** **Allocated (Active)**.
* **Pointers & Aliases:**
  * Inside `make_numbers()`, `arr` points to `0x1030f5030`.
* **Object Lifetimes:**
  * Local variables `n`, `i`, and `arr` live only inside `make_numbers()`.
  * The 20-byte heap block at `0x1030f5030` has dynamic storage duration and survives `make_numbers()` returning.

---

### Step 2: Returning to `main()` and Creating Alias `b = a` (Lines 30–36)
* **Stack Frames:**
  * `make_numbers()` frame is **popped/destroyed** (its local `arr` variable ceases to exist, though its pointer value was copied to `a`).
  * `main()`:
    * `a` = `0x1030f5030`
    * `b` = `0x1030f5030` (assigned via `b = a` on line 34)
    * `n` = `5`
* **Heap Allocations:**
  * `0x1030f5030` (**20 bytes**): `[0, 11, 22, 33, 44]` — **Status:** **Allocated (Active)**.
* **Pointers & Aliases:**
  * `a` and `b` are **direct aliases** (`a == b == 0x1030f5030`).
  * `a[2]` and `b[2]` access the exact same memory address (`0x1030f5030 + 2 * 4 bytes = 0x1030f5038`), yielding `22`.
* **Object Lifetimes:**
  * The heap array remains valid and owned by `main()` via two distinct pointer variables.

---

### Step 3: Deallocation via `free(a)` (Line 38)
* **Stack Frames:**
  * `main()`:
    * `a` = `0x1030f5030` *(NOT set to `NULL` in code; retains stale address)*
    * `b` = `0x1030f5030` *(unaffected by `free(a)`)*
    * `n` = `5`
* **Heap Allocations:**
  * `0x1030f5030` (**20 bytes**): `[ ?, ?, 5, ?, ? ]` — **Status:** **Freed (Deallocated)**.
  * *Runtime observation:* After `free(a)`, reading `b[2]` prints `5` instead of `22` because the system allocator immediately reclaimed the freed chunk and overwrote bytes at offset `+8` (`b[2]`) with internal free-list metadata.
* **Pointers & Aliases:**
  * Both `a` and `b` are now **dangling pointers**. Neither points to a live object.
* **Object Lifetimes:**
  * The lifetime of the 20-byte heap object **ended at line 38**. Any subsequent dereference is Undefined Behavior (UB).

---

### Step 4: Use-After-Free Read and Write (`b[2]` and `b[3]`) (Lines 42–45)
* **Stack Frames:**
  * `main()`:
    * `a` = `0x1030f5030` (dangling)
    * `b` = `0x1030f5030` (dangling)
    * `n` = `5`
* **Heap Allocations:**
  * `0x1030f5030` (**20 bytes**): `[ ?, ?, 5, 1234, ? ]` — **Status:** **Freed (Corrupted)**.
* **Pointers & Aliases:**
  * `b[2]` (line 42) performs an **Invalid Read of size 4** at `0x1030f5038`.
  * `b[3] = 1234` (line 44) performs an **Invalid Write of size 4** at `0x1030f503c`, overwriting freed heap memory.
  * `b[3]` in `printf` (line 45) performs another **Invalid Read of size 4** at `0x1030f503c`, printing `1234`.

---

### Critical Verification & Corrections (Mental Model vs. Reality)
* **Common Assumption 1:** *"Freeing `a` invalidates `a`, or `b` maintains an independent reference to the array."*
  * **Actual Reality:** `b = a` copies only the 8-byte memory address, not the data and not a reference count. Calling `free(a)` frees the underlying heap block at `0x1030f5030`, turning **both** `a` and `b` into dangling pointers simultaneously. Even if `a = NULL;` had been added after `free(a);`, `b` would still remain a dangling pointer.
* **Common Assumption 2:** *"Reading or writing freed memory immediately causes a Segmentation Fault (`SIGSEGV`)."*
  * **Actual Reality:** The program exited with code `0` without crashing because the virtual memory page containing `0x1030f5030` remained mapped to the process's address space by the allocator. However, the data was silently corrupted (`b[2]` changed from `22` to `5`), and writing `b[3] = 1234` corrupted allocator bookkeeping.

