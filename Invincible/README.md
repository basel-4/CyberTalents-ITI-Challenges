# Invincible

| Field | Details |
| :--- | :--- |
| **Platform** | CyberTalents |
| **Category** | Enumeration |
| **Difficulty** | Medium |

---

## Challenge Description

> Challenge: This challenge introduces the basics of OSINT. The threat intelligence team has noticed suspicious behavior from the user soremanzo. Can you trace the account and discover what they are hiding?

---

## Solution

1. **Username enumeration:** Used the OSINT Framework to pick a username lookup tool—specifically NameCheckup—to track where `soremanzo` is registered across platforms. That returned a hit on Disqus.
2. **Inspect the live profile:** Checked `https://disqus.com/by/soremanzo/`. The live About bio indicates the flag had already been removed, leaving behind a hint:
   > Not all what you need will be on your way back
3. **Check historical snapshots:** That phrasing ("on your way back") points directly to the Wayback Machine. Plugged the Disqus profile URL into the archive and pulled up the capture from May 5, 2021, which still had the original flag stored before it got wiped.

---

## Flag

<details>
<summary>🚩 Reveal Flag</summary>

```text
FLAG{4rch1v3_Usu4LLy_C0nt41n_Us3fuL_1nf0rm4t10n}
```

</details>
