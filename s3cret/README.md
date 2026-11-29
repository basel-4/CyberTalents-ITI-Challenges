# s3cret

| Field | Details |
| :--- | :--- |
| **Platform** | CyberTalents |
| **Category** | Command |
| **Difficulty** | Easy |

---

## Challenge Description

> Challenge: I need to remove a file called s3cret in my home directory. Which command should I use?

---

## Solution

The task asks for the command to delete a file named `s3cret` located inside the current user's home folder.

In Linux shells, `rm` deletes files, and `~` expands to the active user's home directory path. Pointing `rm` to `~` followed by `/s3cret` targets that file directly without spelling out `/home/<username>/s3cret`.

---

## Flag

<details>
<summary>🚩 Reveal Flag</summary>

```text
rm ~/s3cret
