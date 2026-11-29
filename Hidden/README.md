# hidden

| Field | Details |
| :--- | :--- |
| **Platform** | CyberTalents |
| **Category** | Web Enumeration |
| **Difficulty** | Basic |

---

## Challenge Description

> Challenge: Can you find the hidden directory on the target web application?
>
> Flag format: Submit only the directory name.

---

## Solution

Ran `ffuf` against the target web app using `common.txt` to brute-force directory names at the `FUZZ` position:

```bash
ffuf -u http://<ip/domain>/FUZZ -w /usr/share/wordlists/dirb/common.txt
```

From the results that came back, spotted the hidden path needed to solve the challenge. Following the flag format rule, submitted just the folder name itself—no URL, no slashes.
*(Note: Replace `<ip/domain>` with the target address.)*

---

## Flag

<details>
<summary>🚩 Reveal Flag</summary>

```text
secret
```

</details>
