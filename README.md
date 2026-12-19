<img width="100%" src="./art/station.svg" alt="Asmit Rawat · Computer Science and Engineering, class of 2028 · Systems and developer tools">

I’m **Asmit**, a B.Tech computer science student. I build offline tools for Windows and write software that helps me understand what went wrong, from a broken README link to a surprisingly expensive CI run.

**On my workbench** · I’m designing a Rust downloader that can repair a damaged file one chunk at a time. [Try the puzzle below ↓](#recover-the-night-sky)

### Selected work

| Project | What you can try |
| :--- | :--- |
| **[Rust Toolkit](https://github.com/Asmitrawat4078/rust-toolkit)** | Check a README, turn an agent log into a [timeline](https://github.com/Asmitrawat4078/rust-toolkit/tree/main/tools/trace-lens), or explore sensor readings. [Windows test results ↗](https://github.com/Asmitrawat4078/rust-toolkit/blob/main/docs/windows-test-results.txt) |
| **[Agent Cost Audit](https://github.com/Asmitrawat4078/agent-cost-audit)** | Find GitHub Actions settings that run an AI review on every push and see the estimated cost. |
| **[APIx](https://github.com/Asmitrawat4078/apix-airfare-index)** | Explore how an airfare index for India changes with observation dates and route coverage. Research prototype built with FastAPI. |
| **[Tournament Manager](https://github.com/Asmitrawat4078/Sports-Tournament-Management)** | Give the C scheduler an odd number of teams and see how it assigns byes across rounds. |

### Recover the night sky

The observatory sent an **8 MiB** image in eight equal parts. The hash of **part 4** is wrong. The other seven match. You have **1 MiB** of data left.

<img width="100%" src="./art/transmission.svg" alt="Eight parts, numbered 1 through 8. Part 4 is corrupted.">

**Which HTTP range would you request?** Open a choice to see what happens.

<details>
<summary><strong>A</strong> &nbsp; <code>bytes=4194304-5242879</code></summary>

That retrieves part 5. Byte offsets start at zero, so three full parts come before part 4. Try again.

</details>

<details>
<summary><strong>B</strong> &nbsp; <code>bytes=3145728-4194303</code></summary>

**Signal restored.** The server returns `206 Partial Content` with the exact range. You verify the chunk against the trusted manifest, replace it and check the full image hash. Only 1 MiB of file data crossed the link.

<img width="100%" src="./art/recovered.svg" alt="The recovered image shows a green aurora reflected in a mountain lake.">

</details>

<details>
<summary><strong>C</strong> &nbsp; <code>bytes=3145728-4194304</code></summary>

One byte over budget. HTTP includes both endpoints, so this request also takes the first byte of part 5.

</details>

<details>
<summary>Hint · How to count bytes</summary>

One MiB is 1,048,576 bytes. The first part starts at byte 0 and ends at byte 1,048,575.

</details>

---

I’m also working on **Jarvis**, a local-first Windows assistant for notes and OCR.  
[Portfolio source](https://github.com/Asmitrawat4078/portfolio-website) · [All repositories](https://github.com/Asmitrawat4078?tab=repositories)
