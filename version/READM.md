# version

| Field | Details |
| :--- | :--- |
| **Platform** | CyberTalents |
| **Category** | Scanning |
| **Difficulty** | Easy |

---

## Challenge Description

> Challenge: Identify the version of the web server running on the target.
>
> Flag format: Xxxxxxy.y.yy (example: Nginx3.4.11)

---

## Solution

Ran an Nmap scan across all TCP ports using `-p-` to avoid missing anything, `-sV` to fingerprint service versions on open ports, and `-T5` to speed up the scan:

```bash
nmap <target_ip> -p- -T5 -sV
```
The options used are:

- `-p-` — scan all TCP ports.
- `-T5` — use Nmap's fastest timing template.
- `-sV` — probe open ports to identify service versions.

  
Port 80 came back running Apache HTTP Server, with its banner showing the version number alongside OS/platform details like `(UNIX)`. Grabbed just the server name and version string without extra banner labels, matching the `Xxxxxxy.y.yy` pattern.
*(Note: Replace `<target_ip>` with the actual target address, and double-check the exact version output from your own scan.)*

---

## Flag

<details>
<summary>🚩 Reveal Flag</summary>

```text
Apache2.4.29
```

</details>
