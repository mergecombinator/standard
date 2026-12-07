# Pursuit Addendum

**Version 1.0-draft**

*Part of The Merge Standard, published by Merge Combinator, LLC under the
Creative Commons Attribution 4.0 International license. Proposed changes are
received at github.com/mergecombinator/standard. This Pursuit Addendum is
made under a Team Agreement and is governed by it. It grants no equity and
states no price.*

*Draft, not sent to any party, pending counsel review.*

---

This Pursuit Addendum No. **{{addendum_number}}** (this "Addendum") is entered
into as of **{{effective_date}}** between **{{first_party_name}}** (the "First
Party") and **{{counterparty_name}}** (the "Second Party") under the Team
Agreement between them dated **{{team_agreement_date}}** (the "Team
Agreement"). Capitalized terms have the meanings given in the Team Agreement.
This Addendum may not amend the text of the Team Agreement.

## 1. Named Opportunity

**Named Opportunity:** {{opportunity_name}}

**Buyer:** {{buyer}}

**Solicitation or notice number:** {{solicitation_number}}

**Problem Owner:** {{problem_owner}}

## 2. Prime

**Contract Path:** {{contract_path}}

**Prime:** {{prime_party}}

**Reason, under Section 4 of the Team Agreement:** {{prime_reason}}

## 3. Scope

Each Party's Scope for the Named Opportunity is stated below in plain words.

**First Party:** {{scope_first_party}}

**Second Party:** {{scope_second_party}}

Each Party prices only its own Scope under Section 3 of the Team Agreement.
This Addendum states no price.

## 4. Customer Relationship and Notice

**Contact Owner:** {{contact_owner}}

**Notice period under Section 6 of the Team Agreement:** {{notice_days}} days

**Sections 6 and 7 of the Team Agreement continue for this Named Opportunity
if the Team Agreement terminates before this Addendum ends:**
{{continues_after_termination}}

## 5. End

This Addendum ends on the earliest of the events in Section 13 of the Team
Agreement: the Buyer's award of a contract for the Named Opportunity, the
Buyer's notice that the Parties' Proposal was unsuccessful or its cancellation
of the Named Opportunity, either Party's written notice that it will not
submit or support a Proposal, and the following end date:
**{{end_date}}**.

---

**{{signature_first_party}}**

Name {{mc_signer_name}}  Title {{mc_signer_title}}

Signature {{mc_signature}}  Date {{mc_sign_date}}

**{{signature_second_party}}**

Name {{cp_signer_name}}  Title {{cp_signer_title}}

Signature {{cp_signature}}  Date {{cp_sign_date}}

---

## Merge fields (for Sign)

Every blank in this document is a named token, `{{like_this}}`. The tokens below
are the complete set. Nothing else in the text changes when a copy is filled in.

| Field | Type | Notes |
|---|---|---|
| `addendum_number` | text | Sequential under the Team Agreement, starting at 1 |
| `effective_date` | date | Effective date of this Addendum. On or after `team_agreement_date` |
| `first_party_name` | text | Legal name of the First Party, as in the Team Agreement. Sign defaults this to Merge Combinator, LLC |
| `counterparty_name` | text | Legal name of the Second Party, as in the Team Agreement |
| `team_agreement_date` | date | Effective Date of the Team Agreement |
| `opportunity_name` | text | One line. The name the Buyer uses for the requirement, where it has one |
| `buyer` | text | The awarding agency or customer, down to the contracting office where known |
| `solicitation_number` | text | The notice, solicitation, or topic number. "None issued" if there is none |
| `problem_owner` | text | Name, organization, and role of the person or organization that holds the requirement |
| `contract_path` | long text | Two lines. The existing contract, vehicle, authority, or eligibility, identified by number where it has one |
| `prime_party` | text | The legal name of the First Party or the Second Party |
| `prime_reason` | long text | Two lines. The rank of the Contract Path under Section 4 of the Team Agreement, the other Party's best path if any, and the compliance basis |
| `scope_first_party` | long text | Up to four lines. Work, products, and services, in plain words. No prices |
| `scope_second_party` | long text | Up to four lines. Work, products, and services, in plain words. No prices |
| `contact_owner` | text | The legal name of the First Party or the Second Party |
| `notice_days` | number | Days of advance written notice. Enter 0 for notice before acting with no lead time, as in Pursue Agreement Section 6 |
| `continues_after_termination` | text | "Yes" or "No" |
| `end_date` | date | Outside date for this Addendum if no earlier event occurs |
| `signature_first_party` | text | Heads the First Party's signature lines. The First Party's legal name, as in `first_party_name` |
| `signature_second_party` | text | Heads the Second Party's signature lines. The Second Party's legal name, as in `counterparty_name` |
| `mc_signature` | text | Typed name, filled when the First Party signs |
| `mc_signer_name` | text | Filled when the First Party signs |
| `mc_signer_title` | text | Filled when the First Party signs |
| `mc_sign_date` | date | Filled when the First Party signs |
| `cp_signature` | text | Typed name, filled when the Second Party signs |
| `cp_signer_name` | text | Filled when the Second Party signs |
| `cp_signer_title` | text | Filled when the Second Party signs |
| `cp_sign_date` | date | Filled when the Second Party signs |

## Changelog

- **1.0-draft** (2026-12-06) First draft. One page per Named Opportunity under
  the Team Agreement: the opportunity, Buyer, and Problem Owner; the Contract
  Path, the Prime, and the reason; each Party's Scope with no price; the
  Contact Owner; the notice period; continuation if the Team Agreement
  terminates; and the end date. Not sent to any party. Pending counsel review.
