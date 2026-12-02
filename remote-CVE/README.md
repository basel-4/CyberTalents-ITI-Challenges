# remote-CVE

| Field | Details |
| :--- | :--- |
| **Platform** | CyberTalents |
| **Category** | Vulnerability Assessment |
| **Difficulty** | Easy |

---

## Challenge Description

> Challenge: Which CVE could be used against the web application running on the target?
>
> Hint: The vulnerability allows unauthenticated remote code execution (RCE).
>
> Flag format: CVE-xxxx-xxxx

---

## Solution

Opened the target in the browser—it's a login page—and ran Wappalyzer to see what's under the hood. It flagged the site as running Drupal 7.

With Drupal 7 and an unauthenticated RCE hint in mind, I looked up known pre-auth RCE flaws for that version and landed on Drupalgeddon 2. Grabbed the CVE ID tied to that bug to match the `CVE-xxxx-xxxx` format.

---

## Flag

<details>
<summary>🚩 Reveal Flag</summary>

```text
CVE-2018-7600
```

</details>
