# OCTP Community

This repository is the home for community governance, 
RFCs, and the adopters list.

## Contents

→ [Governance](GOVERNANCE.md) — how decisions get made  
→ [RFCs](rfcs/) — significant proposals and their outcomes  
→ [Adopters](adopters/) — projects using OCTP  

## Discussions

Use GitHub Discussions in this repository for:
- Questions about the spec
- Ideas for future versions
- General community conversation

For bug reports and tool issues → 
[octp-python issues](https://github.com/octp/octp-python/issues)  
For spec changes → 
[spec issues](https://github.com/octp/spec/issues)
```

Commit to main.

---

**Phase 5: Enable Discussions**

Go to `github.com/octp/community` → Settings → Features → Check "Discussions". Click Save.

This is where community conversation happens. Not in issues — issues are for specific actionable things. Discussions are for questions, ideas, and general conversation.

Create the first discussion categories. Go to the Discussions tab → click the pencil icon next to Categories:

Keep the defaults and add:
```
RFC Proposals        — Significant spec change proposals
Show and Tell        — Projects built with OCTP
General              — Everything else
```

---

**Phase 6: Set Up Repository Labels**

You need to do this for both `spec` and `octp-python`. GitHub gives you default labels that are mostly useless. Replace them.

Go to `github.com/octp/octp-python` → Issues tab → Labels → click "New label" for each of these. Do the same for the spec repo.

Create these labels with these exact colours:
```
type: bug              #d73a4a    Something is broken
type: spec             #0075ca    About the specification
type: tooling          #e4e669    About the reference tool  
type: docs             #cfd3d7    Documentation improvement
type: question         #d876e3    Needs an answer
type: RFC              #0052cc    Significant proposal

status: needs-triage   #ededed    Just arrived, not assessed
status: confirmed      #0e8a16    Verified and accepted
status: needs-info     #e4e669    Waiting on more detail
status: wont-fix       #ffffff    Not addressing this

difficulty: good-first-issue    #7057ff    Accessible to newcomers
difficulty: help-wanted         #008672    Anyone can take this

priority: critical     #b60205    Breaking something important
priority: high         #d93f0b    Important but not breaking
priority: low          #fef2c0    Nice to have
