# The Restricted Sessions

| Field | Details |
| :--- | :--- |
| **Platform** | CyberTalents |
| **Category** |  |
| **Difficulty** | Medium |

---

## Challenge Description

> Challenge: The flag is restricted to logged-in users only. Can you become one of them?

---

## Solution

Checked the client-side script on the main page and saw it calls `getcurrentuserinfo.php` with `PHPSESSID` to pull user details. Sending a dummy `PHPSESSID` kicked back a message pointing straight to `data/session_store.txt`, where other session entries were listed.

Testing those session IDs on the main page showed a second `UserInfo` parameter was expected and rejected random values. Sending a `POST` request to `getcurrentuserinfo.php` with a stored `PHPSESSID` in the body returned the matching username, letting me use that session data on the main page to view the restricted flag.

---

## Flag

<details>
<summary>🚩 Reveal Flag</summary>

```text
sessionareawesomebutifitsecure
```

</details>
