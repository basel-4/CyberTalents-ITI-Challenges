# WPA Crack

| Field | Details |
| :--- | :--- |
| **Platform** | CyberTalents |
| **Category** |  |
| **Difficulty** | Medium |

---

## Challenge Description

> You are conducting a Wi-Fi penetration test. A handshake has been captured, and the objective is to crack the password.
>
> Provided file: dump-01.cap
> Flag format: The recovered password.

---

## Solution

Got `dump-01.cap` with a captured Wi-Fi handshake and ran a dictionary check against it using `aircrack-ng` with `rockyou.txt`:

```bash
aircrack-ng dump-01.cap -w /usr/share/wordlists/rockyou.txt
```

Once `aircrack-ng` finished testing candidates from the wordlist against the handshake, the password came out.

---

## Flag

<details>
<summary>🚩 Reveal Flag</summary>

```text
biscotte
```

</details>
