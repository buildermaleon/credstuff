# CredStuff 🔐

<div align="center">

[![Go](https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat&logo=go)](https://golang.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Credential stuffing tool for security testing**

</div>

## Overview

CredStuff tests username/password combinations against login endpoints to identify valid credentials. For authorized security testing only.

## Features

| Feature | Description |
|---------|-------------|
| ⚡ **Fast** | Concurrent testing |
| 📋 **Wordlist** | Custom credentials |
| 🔄 **Form Support** | Standard login forms |
| 📊 **Results** | Valid credentials |

## Installation

```bash
go install github.com/buildermaleon/credstuff@latest
```

## Quick Start

```bash
# Test credentials
credstuff -t "https://example.com/login" -u users.txt -p passwords.txt
```

## Usage

```
Flags:
  -t, --target string      Target URL (required)
  -u, --users string       Username wordlist (required)
  -p, --passwords string   Password wordlist (required)
  -n, --threads int         Concurrent threads (default 10)
  -v, --verbose            Verbose output
```

## Examples

```bash
$ credstuff -t "https://example.com/login" -u users.txt -p pass.txt
🔐 CredStuff v1.0.0
   Target: https://example.com/login
   Users: 10
   Passwords: 100
   Total: 1000 combinations

   ✅ FOUND: admin:password123
   
📊 Results: 1 valid credentials found
```

## Wordlist Format

users.txt:
```
admin
testuser
john
```

passwords.txt:
```
password123
admin
123456
```

## Legal Warning

⚠️ **For authorized testing only**. Always obtain written permission before testing any system you do not own.

## License

MIT License - see [LICENSE](LICENSE)

---

<div align="center">

Built with 🔥 by [Anvil](https://github.com/buildermaleon)

</div>
