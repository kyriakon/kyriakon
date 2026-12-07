# kyriakon — shared vocabulary

Cross-cutting terms used consistently across `kyriakon-infra`, `kyriakon-site`, and any
future `kyriakon-*` repo. Repo-local terms (implementation-specific, not meaningful
outside one repo) live in that repo's own `CONTEXT.md` instead — e.g.
`kyriakon-infra/CONTEXT.md` for infra-only vocabulary.

## Language

**Shell-less user**:
The standard account tier across the whole platform. No interactive shell. Mail via
IMAP/SMTP, static/gemini site hosting via `sftp` upload, `pass` git repos via
`git-shell`. This is the platform's core safety property — it's what keeps support
burden, resource contention, and moderation load bounded without needing pubnix-style
shell moderation tooling.
_Avoid_: shell user, pubnix user

**Individual tier**:
The MVP pricing tier — flat £20/yr, `user@kyriakon.net` address, shared infrastructure,
generous default quotas.
_Avoid_: standard tier, base tier

**Own-domain tier**:
A pricing tier at £40/yr for parishes, monasteries and small businesses wanting
`secretary@theirparish.org` on their own domain — same shared infrastructure and
isolated mailboxes as the individual tier, up to ten addresses, sold from the release with
its provisioning automated before it (`kyriakon-infra` #188, #190). Does not include
kyriakon.net hosting the parish's DNS zone — see the project proposal, §6.13.
_Avoid_: custom domain tier, parish tier

**Managed instance tier**:
A pricing tier at £150/yr, listed on the site with its price and ordered by hand rather
than built for the early release: a fully separate VPS rather than shared infrastructure
(`kyriakon-infra` #188).
_Avoid_: dedicated tier, enterprise tier

**Dogfooding**:
Specifically: running Oliver's own email on the platform (Phase 1 of the phased plan in
the project proposal) before any other user's mail touches it. Not a generic synonym
for "testing" — dogfooding refers to this specific first-real-mailbox step.
_Avoid_: testing, trial run

**Audit us**:
The platform's core trust posture: all non-secret infrastructure configuration is
published publicly on GitHub rather than asserted as trustworthy. Shorthand used
throughout the proposal and docs for "verifiable, not just claimed."
_Avoid_: transparency (too generic — this term refers specifically to the
publish-the-config practice, not transparency in general)

**Zero-access mail**:
Mail whose stored form the platform cannot decrypt: it holds only the user's public key
and encrypts on ingress, so a disclosure order yields ciphertext and no key. Protects
message content (subject, body, headers), not correspondence metadata — the stronger
property than `encrypted at rest`, where an admin can still decrypt.
_Avoid_: zero-knowledge mail (overstates — the server still sees the envelope and
in-flight plaintext)

**Recovery phrase**:
The user-held, passphrase-protected offline backup of a mail private key — the only path
back from a lost device or key. Never held by the platform; losing both key and phrase is
permanent mail loss.
_Avoid_: password reset, reset phrase

**Operator**:
The office responsible for Kyriakon's operations and the person appointed to it,
with authority to direct delegated technical work.
_Avoid_: owner, administrator (when referring to the office)

**Operator host**:
The always-on machine the operator runs for his own work, distinct from the mail box. It
holds his own mail private key, which makes it the only machine where message content is
processed. See ADR 0002.
_Avoid_: client (already means the PGP-capable mail application), personal machine, laptop

**Custodian**:
A body, not an individual, that holds a copy of the platform's encrypted repository and a
snapshot, and never a key and never live mail. Chosen for continuity and for a proven ability to
act, so an archdiocese or a monastery with a stable connection rather than a parish council.
_Avoid_: data escrow, backup host, mirror, federation

**Secondary site**:
The machine a restored copy runs on after the primary is lost, created from the snapshot and the
custodian's copy rather than standing. Distinct from the primary, which is the mail box, and from
the offline SSD copy, which sits with the operator.
_Avoid_: failover, standby, replica, node, federation

**Triage model**:
The local model on the operator host that sorts inbound mail and account applications into
folders and priority. It sorts only: it never sends, deletes, or approves anything.
_Avoid_: classifier, decision model, System One model, Jev

**Reading adversary**:
An authority that wants the content of mail: the wiretap, the disclosure order, the compelled
operator. Defended against cryptographically, by the platform holding no ability to decrypt, so it
is the one threat class where the defence is verifiable by inspection.
_Avoid_: state actor (ambiguous, see "suppression adversary"), government threat actor, nation-level
threat actor

**Suppression adversary**:
An authority that wants the platform gone, unreachable, or its operators silenced, rather than
wanting to read a particular mailbox. It attacks choke points rather than content, so cryptography
does not answer it and jurisdiction diversity is what does. Physical coercion of the operator stays
out of scope for both classes.
_Avoid_: state actor (ambiguous, see "reading adversary"), surveillance (that is the reading case),
censorship (names the mechanism, not the actor)

**Prepaid rail**:
Any payment that does not pass through the card processor: cash by post, cash in hand, or a Monero
subaddress. Credited by the operator, tagged with the rail it arrived on, so the processor is one of
several ways to extend a date rather than the system of record (ADR 0008).
_Avoid_: offline payment, manual payment (names the mechanism, not the rail), crypto (one of the three)

**Paid-until date**:
The authoritative expiry of a member's access, held on the platform's own machine. A successful
payment extends it; a processor event only reports that a card payment succeeded, and a subscription
in arrears never shortens a date the member has already paid for.
_Avoid_: renewal date, expiry date (ambiguous — both the member's access and the processor's
subscription have one)

**Lapsed**:
The account state after a payment deadline passes without renewal. Mail still arrives and stays
readable, and everything already published stays up, while sending, uploading and git pushes stop.
A bounded grace window follows, and it ends in deletion, so the state is not an indefinite free tier.
_Avoid_: read-only (the proposal's older name, which promised less access than the state gives),
expired, suspended

**Suspended**:
The account state during enforcement under the acceptable use policy. Outbound mail stops at once and
the published site and capsule go dark, while inbound mail keeps being accepted and the member can
still reach the account page to see the reason and respond.
_Avoid_: locked, banned, deactivated

**Closing**:
The seven-day window between a member requesting deletion, or being refunded, and the deletion
running. The account works normally throughout, delivery continues, and the closure can be cancelled
from the account page.
_Avoid_: pending deletion, cancellation (that term belongs to the consumer's statutory right)

**Privacy Covenant**:
Kyriakon's binding undertaking concerning the protection and handling of
**Protected material**, distinct from its informational privacy notice.
_Avoid_: privacy policy (ambiguous with the notice)

**Protected material**:
Non-public material entrusted to Kyriakon, together with protected personal
information and associated metadata.
_Avoid_: private mail (too narrow)

**Protected person**:
A person entitled to invoke specified **Privacy Covenant** protections:
contracting members, authorised organisational mailbox users, applicants,
and Press authors and contracting customers.
_Avoid_: data subject (a wider statutory category), SCIO member

**Lawful compulsion**:
A legally binding requirement applicable to Kyriakon, limited to its lawful
scope, including duties imposed directly by statute.
_Avoid_: lawful request (permission alone is insufficient)


**Sub-operator**:
A person exercising delegated operational authority under the **Operator**.
_Avoid_: co-owner, independent operator

**Supervising Bishop**:
The canonically authorised Orthodox bishop exercising Kyriakon's reserved
ecclesiastical authority.
_Avoid_: patron, honorary adviser

**Founder seat**:
The protected trustee seat whose eligible holder can nominate a successor
subject to confirmation by the **Supervising Bishop**.
_Avoid_: ownership share, hereditary seat

**SCIO member**:
A constitutional member of Kyriakon's charity, distinct from a service user.
_Avoid_: customer, account holder

**Reserved decision**:
A decision requiring approval under Kyriakon's governance arrangements rather
than ordinary **Operator** discretion.
_Avoid_: routine operational decision

**Successor operator**:
A person authorised to assume the office of **Operator**.
_Avoid_: Custodian

**Service retirement**:
Permanent discontinuation of a particular service, distinct from individual
account closure or dissolution of the charity.
_Avoid_: Closing, suspension

**Continuity provision**:
Financial provision for maintaining or orderly discontinuing services and
meeting associated obligations.
_Avoid_: ring-fenced fund (unless legally established)

**Division**:
An operational part of Kyriakon sharing the legal identity of the SCIO.
_Avoid_: subsidiary, separate charity

**Payment subledger**:
The authoritative record of member payments and associated service entitlement,
distinct from the **General ledger**.
_Avoid_: statutory accounts

**General ledger**:
The authoritative financial accounting record of the charity.
_Avoid_: Payment subledger

**Historical project cost**:
An evidenced cost of establishing Kyriakon before the SCIO's formation,
distinct from an approved liability of the charity.
_Avoid_: founder debt (unless separately established)

**Publishing agreement**:
An agreement governing the Press's publication of a contributor's work.
_Avoid_: copyright assignment (unless expressly agreed)

**Supported membership**:
A **Member account** provided free or at a reduced price under Kyriakon's
charitable access arrangements.
_Avoid_p.write_texember, donor-sponsored individual

**Standard membership**:
A **Member account** provided at the ordinary service price.
_Avoid_: SCIO membership

**Support another member**:
A voluntary gift towards pooled charitable access, separate from payment for
a **Member account**.
_Avoid_: individual sponsorship, subscription payment
