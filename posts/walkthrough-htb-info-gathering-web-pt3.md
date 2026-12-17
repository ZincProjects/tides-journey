Part 3 of HTB Academy's **Information Gathering - Web Edition**, section 3 \u2014 **Utilising WHOIS**. [Part 2](/post?slug=walkthrough-htb-info-gathering-web-pt2) was *what* WHOIS is; this one is *what you do with it*. Three scenarios make the value concrete, then we actually run the tool and read a record line by line. (As always, the exercise answers are withheld \u2014 method only.)

## Three scenarios where WHOIS earns its keep

The abstract "it reveals personnel and infrastructure" clicks when you see it applied:

**1. Phishing investigation.** An email gateway flags a suspicious message to staff, supposedly from the company's bank. An analyst runs WHOIS on the linked domain and sees three things stacked together:

- **Registration date** \u2014 the domain was registered *just a few days ago*.
- **Registrant** \u2014 hidden behind a privacy service.
- **Name servers** \u2014 belong to a known *bulletproof hosting* provider used for malicious activity.

No single one is damning, but **together** they scream phishing. Recent + hidden + shady hosting = block the domain and warn staff.

**2. Malware / C2 analysis.** A researcher pulls WHOIS on the command-and-control domain a malware strain phones home to. The record shows a registrant using a *free, anonymous email*, an address in a country with high cybercrime prevalence, and a registrar known for lax abuse policies. Conclusion: a bulletproof-hosted C2 \u2014 and now there's a hosting provider to notify.

**3. Threat-intelligence report.** A firm tracks a threat-actor group across many domains from past campaigns. The WHOIS patterns tell a story: domains registered in **clusters** right before major attacks, registrants using **aliases and fake identities**, and the domains **sharing name servers** \u2014 pointing at common infrastructure. That's attribution-grade intelligence, built entirely from passive lookups.

The throughline: **one WHOIS record is a data point; the pattern across fields (and across domains) is the intelligence.**

![Reading a WHOIS record as a threat signal: a legitimate domain shows an old creation date, a real named organisation, and locked status codes; a suspicious one shows a just-registered date, a privacy-hidden or free-email registrant, and bulletproof/suspicious name servers \u2014 no single field decides it, the stack of them does.](/posts/img/whois-threat-signal.svg)

## Actually running it

First, make sure the tool is installed \u2014 it's in the standard Linux package managers:

```
sudo apt update
sudo apt install whois -y
```

Then just point it at a domain. Taking the module's example, `whois facebook.com` returns a long record; the parts that matter group into four:

1. **Domain registration** \u2014 Registrar (RegistrarSafe, LLC), Creation Date **1997-03-29**, Expiry **2033-03-30**. A domain that's been live for ~30 years with an expiry a decade out *reads as legitimate* \u2014 longevity is a trust signal.
2. **Domain owner** \u2014 Registrant/Admin/Tech Organization: **Meta Platforms, Inc.**, contact "Domain Admin". The named corporate owner matches expectation.
3. **Domain status** \u2014 `clientDeleteProhibited`, `clientTransferProhibited`, `clientUpdateProhibited` and the `server*` equivalents. These are **locks**: the domain can't be deleted, transferred or altered without extra steps, on both the registrar (client) and registry (server) side. Strong protection = a serious, well-run domain.
4. **Name servers** \u2014 `A.NS.FACEBOOK.COM` through `D.NS.FACEBOOK.COM`. Self-hosted, consistent naming \u2014 again, what you'd expect from a large, legitimate operator.

Flip every one of those and you get the phishing profile from scenario 1: brand-new date, hidden owner, no status locks, name servers on some bulletproof host.

> **Honest note \u2014 what you'll actually see, and keeping it ethical.** Two things worth flagging. First, privacy redaction (from [Part 2](/post?slug=walkthrough-htb-info-gathering-web-pt2)) is everywhere: on a lot of real domains the "contact email" you get back is a **registrar privacy proxy** (something like an `@...proxy` or registrar-hosted address), not a real inbox \u2014 don't mistake the proxy for a person. Second, WHOIS exposes real contact details on domains that *aren't* behind privacy, and it's genuinely useful for phishing-target research. Only run this against domains you're **authorised** to assess (your own, or an in-scope bug-bounty target). Same rule as the whole recon module: passive doesn't mean consequence-free.

## The exercise \u2014 method, answers withheld

The section's questions have you run WHOIS against real in-scope domains and read a specific field out of the record:

- **Q1 \u2014 paypal.com's registrar IANA ID.** Run `whois paypal.com`, find the **`Registrar IANA ID:`** line. (It's the numeric ID that identifies which ICANN-accredited registrar manages the domain \u2014 every registrar has one.) *Reading the field is the skill; I'm not posting the number.*
- **Q2 \u2014 tesla.com's admin contact email** (tesla.com is in Tesla's bug-bounty scope). Run `whois tesla.com`, find the **`Admin Email:`** / tech-contact line. *Note it'll be a privacy-proxy address, not a person \u2014 which is itself the lesson. Answer withheld.*

The point isn't the two values \u2014 it's learning to *scan a WHOIS record for the one field a question asks about*, and to recognise when that field is a privacy proxy rather than real data.

## Key takeaways

1. **One record = a data point; the pattern = intelligence.** Recent registration + hidden registrant + suspicious name servers is the classic malicious stack.
2. Install with `sudo apt install whois`, then `whois <domain>`.
3. Read a record in four blocks: **registration** (registrar + dates), **owner** (org + contacts), **status** (the `*Prohibited` locks), **name servers**.
4. **Longevity + real org + status locks = legit; brand-new + hidden + bulletproof hosting = red flag.**
5. Expect **privacy proxies** in contact fields; don't mistake them for people. Only query **authorised / in-scope** domains.

**Next:** on through the passive techniques \u2014 DNS and digging for subdomains.

\u2014 Tides
