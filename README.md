<div align="center">
    <p align="center">
        <a href="https://wikipedia.org/wiki/Strace">
          <img width="7%" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/Strace_logo.svg" />
        </a>
    </p>

```mermaid
timeline
    title Evolution of strace (1991–2026)

    1991 : Initial development
         : Paul Kranenburg
         : System-call tracing for SunOS

    1992 : First public release
         : Linux port by Branko Lankester

    1994 : strace 3.0
         : Support for additional Unix systems
         : SVR4 and Solaris

    1996 : New maintenance period
         : Wichert Akkerman
         : Architecture support expansion

    2002 : Roland McGrath maintenance
         : Additional Linux architectures
         : Improved syscall decoding

    2009 : Dmitry Levin maintenance
         : Modernization and development
         : Expanded architecture support

    2012 : strace 4.7
         : Non-Linux code removed
         : Linux-focused development

    2019 : strace 5.x
         : Linux-aligned versioning
         : Enhanced syscall decoding
         : seccomp-BPF tracing optimization

    2020 : strace 5.x improvements
         : Better syscall summaries
         : Modern Linux API support

    2022 : strace 6.0
         : New major version series

    2026 : strace 7.3
         : Expanded syscall decoding
         : Namespace tracing improvements
         : Modern kernel interface support
```

# Awesome [Strace](https://man7.org/linux/man-pages/man1/strace.1.html) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
</div>

[![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://elixir.bootlin.com/linux/v6.17/source)
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://youtube.com/playlist?list=PLQHl4nt9k8NE&si=9tC_P5jQojw7y5P5)
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/r/debugging/new/)
> [!IMPORTANT]
[Strace](https://github.com/strace/strace) is a diagnostic, debugging and instructional [userspace](https://wikipedia.org/wiki/User_space_and_kernel_space) utility for Linux.  It is used to monitor and tamper with interactions between processes and the Linux kernel, which include **system calls**, **signal deliveries**, and **changes of process state**.
<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
mindmap
  root((strace))

    Process Tracing
      New Process
      Attach Existing PID
      Follow Forks
      Trace Threads

    Syscall Monitoring
      File Operations
      Process Operations
      Memory Operations
      Network Operations
      IPC Operations
      Signals

    Output Analysis
      Arguments
      Return Values
      Error Codes
      Timing
      Statistics

    Reverse Engineering
      Program Behavior
      API Discovery
      Runtime Analysis

    Malware Analysis
      IOC Discovery
      C2 Activity
      Dropped Files
      Persistence Analysis

    Performance Analysis
      Slow Syscalls
      I/O Bottlenecks
      Failed Operations

    Security Monitoring
      File Access
      Privilege Escalation
      Process Injection
      Reconnaissance

    Ecosystem
      ptrace
      ltrace
      gdb
      Frida
      eBPF
```
## 📖 Contents
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

> [!TIP]
> Most used commands
```bash
strace -f
strace -p PID
strace -o trace.log
strace -c
strace -tt
strace -T
strace -s 1024
strace -e trace=file
strace -e trace=network
strace -e trace=process
```

##

### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-strace/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-strace-)
