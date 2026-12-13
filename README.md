# Python Security Tools (practice)

Small Python scripts I wrote while learning Python as a beginner, each built around a task a SOC (Security Operations Center) analyst does.
They are learning exercises, not finished tools.

**Status:** on hold. In 2027 my focus moves to building a CI/CD pipeline on AWS and studying for AWS certifications.

## What's inside

| Folder | Script | What it does | Python skills |
|---|---|---|---|
| `day01` | `recon_card.py` | Prints a "target card" (host, IP, open ports, highest CVSS score, in scope or not) | Variables, data types, f-strings, `type()` |
| `day02` | `scope_checker.py` | Asks for an IP and says whether it is in scope to test, then names the service on a port (FTP, SSH, HTTP, HTTPS) and says if it is a well-known port | `input()`, `int()`, `if/elif/else` |
| `day03` | `port_loop.py` | Loops through a list of ports and names each service (including RDP). Then a login check that locks the account after 3 wrong passwords, like the account lockout that Windows records as Event ID 4740 | `for` and `while` loops, lists, counters, `break` |
| `day04` | `log_triage.py` | Counts failed-login IPs in a list and shows the first, last and a newly added entry | Lists, indexing, `len()`, `append()` |
| `day05` | `variables.py` | Basic input and math practice (currency totals) | Numbers and math operators |

## Run a script

```bash
python3 day02/scope_checker.py
```

## Notes

- All IPs are private example addresses, and the password in `port_loop.py` is a demo value. Nothing here connects to a network.
- Security practice is for legal labs only: TryHackMe rooms and my own machines.
