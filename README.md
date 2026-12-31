# arc

<p align="center">
    <em>A structured logging library for Zig.</em>
</p>

<p align="center">
    <a href="build.zig.zon"><img alt="zig" src="https://img.shields.io/badge/zig-0.17.1%2B-blue.svg?style=flat-square"></a>
    <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square"></a>
</p>

<p align="center">
    <a href="examples"><strong>Examples</strong></a>
</p>

<br>

arc provides structured, leveled logging with typed fields and named child loggers. Entries are encoded as JSON or plain text and written to one or more sinks, such as the console and a rotating file. An in-memory observer captures the entries for assertions in a test. The library is a port of [uber-go/zap](https://github.com/uber-go/zap).
