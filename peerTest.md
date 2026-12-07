# Attack Report

**David Heap and Michelle Sweeney**

## Self Attack

Unfortunately I was not able to self attack before the scheduled time. Maybe it will make it easier on Michelle, but I'm going to do my best to attack hers.

I do remember that there were vulnerabilities we found where the customer can change the price and that you can log in without a password into the backend. I'm going to try to replicate these errors on Michelle's site and try a couple others.

If she takes down my site then I do have critical errors — I know that at least some are high level.

---

## Peer Attack

**Target:** `https://pizza.cybertron.click/`
**Date:** 12/7/26

| # | Category | Severity | Result |
|---|----------|:--------:|--------|
| 1 | Security Misconfiguration | 0 | Tried several passwords including `admin` and empty — didn't get in. |
| 2 | Insecure Design | 0 | Tried to change my pizza price in the browser. Couldn't force it to `0` or negative; the UI appears to pull the correct price or clean my changes. Even though I couldn't get it to pull up client side, I was still able to get some successful responses in burp suite for a negative number. I thought this was something until I saw that the response came back with the correct price instead of my altered one. Good job! |
| 3 | Broken Access Control | 0 | Can't access any other URL — not forwarding me anywhere or letting me see them. |
| 4 | Security Misconfiguration | 0 | Tried to register as an `admin` instead of a `diner` via Burp Suite Repeater — nothing worked. |
| 5 | Injection | 0 | Couldn't inject SQL into the register or login fields; input was sanitized really well. |
