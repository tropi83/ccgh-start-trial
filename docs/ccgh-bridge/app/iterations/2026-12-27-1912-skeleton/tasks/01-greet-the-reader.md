---
title: Greet the reader
order: 1
issue: 3
github:
  state: closed
  pr: 5
  merged_at: 2026-12-27T20:21:40Z
  synced_at: 2026-12-27T20:40:31.706Z
---

# Greet the reader

Add the product of this repository, a text file of one line. It is a task of its own so that the
checks are chosen once there is something to check.

**Files**

- Create: `hello.txt`

**Interfaces**

- Consumes: nothing.
- Produces: `hello.txt`, one line, `Hello, reader.`

- [ ] **Write the failing test**

```bash
grep -qx "Hello, reader." hello.txt
```

- [ ] **Run it to verify it fails**

Expected: `grep` finds no such file and exits 2.

- [ ] **Write the implementation**

`hello.txt`:

```text
Hello, reader.
```

- [ ] **Run the tests to verify they pass**

The same command exits 0.

- [ ] **Commit**

```bash
git add hello.txt
```

```bash
git commit -m "Greet the reader"
```
