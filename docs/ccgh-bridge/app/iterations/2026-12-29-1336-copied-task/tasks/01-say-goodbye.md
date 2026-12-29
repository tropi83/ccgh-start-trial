---
title: Say goodbye
order: 1
issue: null
github:
  state: null
  pr: null
  merged_at: null
  synced_at: null
---

# Say goodbye

Add a second line to the text file of this repository. It is the only task, so that the launch has one issue to create.

**Files**

- Modify: `hello.txt`

**Interfaces**

- Consumes: `hello.txt`, one line, `Hello, reader.`
- Produces: `hello.txt`, whose last line is `Goodbye, reader.`

- [ ] **Write the failing test**

```bash
tail -1 hello.txt | grep -qx "Goodbye, reader."
```

- [ ] **Run it to verify it fails**

- [ ] **Write the implementation**

- [ ] **Run the tests to verify they pass**

- [ ] **Commit**
