# Benchmark Findings

| Workload | Throughput | Sample / Latency | Bottleneck |
| :--- | :--- | :--- | :--- |
| Porcelain `git add` + `git commit` per commit | **58.8 commits/sec** | 50 commits in `0.851s` | Process spawn + index/lock overhead |
| `git fast-import` commit stream | **29,234 commits/sec** | 10,000 commits in `0.342s` | Single-process object hashing & zlib |
| Sequential `git push` → local bare remote | **17.90 pushes/sec** | 54 ok, 0 failed in `3.016s` (`min=0.035s`, `avg=0.039s`, `max=0.043s`) | Local `git-receive-pack` + ref update |
| Sequential `git push` → GitHub HTTPS (`origin`) | **0.56 pushes/sec** | 6 ok, 0 failed in `10.683s` (`min=1.716s`, `avg=1.763s`, `max=1.853s`) | Network RTT, TLS, GitHub ref-update latency |
