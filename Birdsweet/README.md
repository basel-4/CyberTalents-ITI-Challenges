# Birdsweet

| Field | Details |
| :--- | :--- |
| **Platform** | CyberTalents |
| **Category** | burp suite  |
| **Difficulty** | Medium |

---

## Overview

The target page blocks access unless the client pretends to use a custom "birdsweet" browser, then points to a broken-looking button tied to an `id` parameter that hides encoded data behind one specific ID.

---

## Reconnaissance & Approach

Hit the site first and saw the message claiming it only works with the "birdsweet" browser. Since `User-Agent` is controlled on the client side, I shifted to intercepting the request, spoofing that header, checking how the button sends its `id` parameter, and fuzzing the range instead of clicking around manually.

---

## Exploitation / Solution Steps

1. **Spoof the `User-Agent` header:** Caught the request, sent it over to Repeater, and switched the `User-Agent` header to `birdsweet`:

   ```http
   User-Agent: birdsweet
   ```

   That got past the gate and brought up another message saying the button should lead to the flag, though it seemed broken.

2. **Check the button's `id` request:** Looked at the page source and saw the button hits `/` with an `id` query parameter, starting out like:

   ```http
   GET /?id=1 HTTP/1.1
   ```

   `id=1` just came back saying there was no flag there, so checking values by hand wasn't going to cut it.

3. **Fuzz IDs from 0 to 100:** Sent the request to Intruder, set `id` as the payload marker, ran a number payload from `0` to `100`, and sorted/filtered by response length. `id=26` stood out from the rest.

4. **Decode the response payload:** The response for `id=26` had encoded data—turned the hex output into ASCII first, then ran the resulting Base64 through CyberChef to decode it.

---

## Remediation / Key Takeaway

Client-supplied headers like `User-Agent` should never be treated as a real access control, and numeric object/resource IDs should have proper authorization and validation instead of exposing sensitive or hidden data across sequential values.

---

## Flag

<details>
<summary>🚩 Reveal Flag</summary>

```text
Flag{QCFATjNDUFg5ZHhIK0ZHU0d3WHhYSFNiNE5jU0FNVUJDWDIxWkFkOWtjMkZhVlJNZlpnMGhuQjJSNWtJaXpFamcyeUkyNzRZTjZHTnJrRlEvNktOSHpWMFE9PTFjMmQ5MmZkODMzZmU2MGI=}
```

</details>
