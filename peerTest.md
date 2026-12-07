# Attack Report

**David Heap and Michelle Sweeney**

## Self Attack
### David Heap
Unfortunately I was not able to harden my application despite finding security flaws before the scheduled time. Maybe it will make it easier on Michelle, but I'm going to do my best to attack hers.

### Michelle Sweeney

---

## Peer Attack
### David Heap
**Target:** `https://pizza.cybertron.click/`
**Date:** 12/7/26

| # | Category | Severity | Result |
|---|----------|:--------:|--------|
| 1 | Security Misconfiguration | 0 | Tried several passwords including `admin` and empty — didn't get in. |
| 2 | Insecure Design | 0 | Tried to change my pizza price in the browser. Couldn't force it to `0` or negative; the UI appears to pull the correct price or clean my changes. Even though I couldn't get it to pull up client side, I was still able to get some successful responses in burp suite for a negative number. I thought this was something until I saw that the response came back with the correct price instead of my altered one. Good job! |
| 3 | Broken Access Control | 0 | Can't access any other URL — not forwarding me anywhere or letting me see them. |
| 4 | Security Misconfiguration | 0 | Tried to register as an `admin` instead of a `diner` via Burp Suite Repeater — nothing worked. |
| 5 | Injection | 0 | Couldn't inject SQL into the register or login fields; input was sanitized really well. |

I learned that client-side validation is a convenience for users, not a security control, and that the only way to know what a site actually does is to bypass the browser and test the backend directly. On Michelle's site the browser cleaned my price edits, so it looked secure — but I only found out how the server really behaved by intercepting the order request in Burp Suite and submitting modified prices myself. The responses came back 200 OK, but the price in the response had been changed from what I sent, which told me the server was re-validating and overriding the client value instead of trusting it. Just as important, I learned not to trust a "0" too early: I ran five tests, scored them all as no-finding, and almost concluded the site was secure before testing the API directly showed me what was actually happening. Testing the same action through a different layer is what gave me a real answer instead of an assumption.
