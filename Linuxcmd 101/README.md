# Linuxcmd 101

| *Field* | *Details* |
| :--- | :--- |
| **Platform** | CyberTalents |
| **Category** | Bash |
| **Difficulty** | Medium |

---

## Overview

This challenge focuses on essential Linux command-line skills where each step provides a clue or password leading to the next archive, directory, or encoded value until reaching the final flag.

---

## Reconnaissance & Approach

Each stage in the chain reveals a password, file reference, or encoded string needed for the next step—starting with extracting the initial `tar.gz` archive, inspecting hidden or special files, filtering text, cracking a zip archive, and decoding layered encodings (Base64 and ROT13).

---

## Exploitation / Solution Steps

1. **Extract the initial archive:** Extract `linux_chal.tar.gz` and locate a file named `Cat`:

   ```bash
   tar -xvzf linux_chal.tar.gz
   ```

2. **Inspect `Cat` and read the hidden file:** View `Cat` to find a hidden file named `./pass`, then read `./pass` to obtain the password for the compressed archive:

   ```bash
   cd Cat
   ls -la
   cat ./pass
   ```

3. **Extract the archive and enter `exec`:** Unzip the archive using `unzip` and navigate into the `exec` directory:

   ```bash
   unzip <file_name>
   cd exec
   ```

4. **Read the `-` file and enter `ascii`:** Display the file named `-` using `cat ./-` to find the password, extract the archive, and enter the `ascii` directory:

   ```bash
   cat ./-
   unzip <file_name>
   cd ascii
   ```

5. **Inspect ASCII text and enter `size37`:** Identify `f6` as the only ASCII text file, read the password inside it, extract the archive, and enter the `size37` directory:

   ```bash
   file *
   unzip <file_name>
   cd size37
   ```

6. **Read `test5` and enter `next`:** Obtain the password from `test5`, extract the archive, and navigate into the `next` directory:

   ```bash
   cat test5
   unzip <file_name>
   cd next
   ```

7. **Filter with `grep` and enter `NumberOne`:** Instead of brute-forcing, filter `nexttocybertalents` with `grep` for `cybertalents` and take part of the resulting line as the password (`orderby1337`), then extract the archive and enter `NumberOne`:

   ```bash
   cat nexttocybertalents | grep cybertalents
   unzip <file_name>
   cd NumberOne
   ```

8. **Brute-force `decodeme1.zip` with `fcrackzip` and enter `decodeme1`:** Use `fcrackzip` with wordlist `one` to crack `decodeme1.zip`, extract it, and enter the `decodeme1` directory:

   ```bash
   fcrackzip -u -D -p one decodeme1.zip
   unzip decodeme1.zip
   cd decodeme1
   ```

9. **Decode Base64 from `pass` and enter `decodeme2`:** View `pass` (noted as a decoy/encoded password), decode the Base64 string, extract the archive, and enter the `decodeme2` directory:

   ```bash
   
   unzip <file_name>
   cd decodeme2
   ```

10. **Read `flag.txt` and decode ROT13:** View `flag.txt` to find the encoded string, then apply ROT13 decoding to recover the final flag:

```bash
echo "synt{f1zcyr_yvahk_101}" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

```markdown
```

---

## Remediation / Key Takeaway

Practice chaining basic Linux utilities (`tar`, `unzip`, `cat`, `grep`, `fcrackzip`, Base64, and ROT13) to inspect files—including hidden files (`./pass`), special filenames (`./-`), and layered encodings—efficiently from the command line.

---

## Flag

<details>
<summary>🚩 Reveal Flag</summary>

```text
flag{s1mple_*********}
```

</details>
    
