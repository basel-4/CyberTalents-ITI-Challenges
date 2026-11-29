# Open Doors

| Field | Details |
| :--- | :--- |
| **Platform** | CyberTalents |
| **Category** | Scanning |
| **Difficulty** | Basic |

---

## Challenge Description

> Challenge: Identify how many ports below 100 are open on the target.
>
> Flag format: md5(ports) — the MD5 hash of the number of open ports.

---

## Solution

Scanned TCP ports `0` through `100` on the target with Nmap using `-p0-100` to scope the range and `-T5` to keep the scan fast:

```bash
nmap <ip> -p0-100 -T5
```

The output showed two open ports—`22/tcp` and `80/tcp`—giving a count of `2`. Pay attention to the format requirement: it asks for the MD5 hash of the total number of open ports (`2`), not the port numbers themselves or a list of ports. Once you compute the MD5 of `2`, that gives the final flag.
*(Note: Replace `<ip>` with your target IP.)*

---

## Flag

<details>
<summary>🚩 Reveal Flag</summary>

```text
c81e728d9d4c2f636f067f89cc14862c
```

</details>
