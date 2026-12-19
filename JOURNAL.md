[← Asmit Rawat](https://github.com/Asmitrawat4078) · [Website](https://portfolio-website-tan-ten-14.vercel.app/) · [Projects](PROJECTS.md)

# Journal

## Repairing one bad chunk

19 December 2026 · Chunkrepair · Rust

One flipped bit spoiled an 8 MiB file. The file was still the right size and every byte after the error was intact. A downloader that resumed at the end would have missed the problem entirely.

The first experiment split the file into eight 1 MiB chunks and saved the SHA-256 hash of each one from a trusted copy. Only the fourth chunk failed verification.

```http
Range: bytes=3145728-4194303
```

The upper bound looks odd because HTTP includes the final byte. Starting at 3 MiB and stopping just before 4 MiB gets exactly 1,048,576 bytes.

The Rust experiment replaced that chunk in memory and verified the whole file. The second scan needed zero replacement bytes. A separate Python test requested the same range from a local HTTP server and compared the result byte for byte with the original.

The next step is a Rust client that handles real files and safely rejects a server that sends the entire file in response to a range request.

[HTTP byte ranges](https://www.rfc-editor.org/rfc/rfc9110.html#section-14) · [The download recovery problem](https://github.com/huggingface/huggingface_hub/issues/4060)
