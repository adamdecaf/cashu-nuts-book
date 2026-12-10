# Source snapshot

This book was built from the following commit of [cashubtc/nuts](https://github.com/cashubtc/nuts). If something here disagrees with upstream, upstream wins.

```
commit be719fba0d1d687a9dbe64e4ef8d56774b04f899
Author: Rob Woodgate <robwoodgate@users.noreply.github.com>
Date:   Wed Dec 9 14:45:11 2026 +0000

    NUT-10: script-path signatures in leaf key order (#503)
    
    * NUT-10: script-path signatures in leaf key order
    
    A script-path witness lists at most one signature per listed key, in
    the order of the leaf's keys, and every entry has to verify. The
    verifier gets the signature check as its own step.
```
