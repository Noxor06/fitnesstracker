
# Record Architecture Decisions

## Status

> Proposed

## Context

> With inconsistent time efforts into the project, there needs to be a centralized record to keep track of all decisions along the project, to be able to look up and reason architecture decisions from the past. This is not only connected to the long term project scope, but also the vertical development process, which needs to have a centralized source of truth for architecture decisions.

## Decision

Any long term decision has to be documented in the appropriate format defined in 0000-template and include the title, status, content and consquences of the decision. 
These are all valid Statuses:
- Proposed: The Decision is only a draft and needs to be reviewed at a later point or using AI assistance and can be moved to one of the two Statuses: Accepted or Declined
- Accepted: The ADR is reviewed and needs to be applied at any relevent architecture implementation point. From here the ADR can only move to Cancelled under critical circumstances, for example if there is a blocker later on caused by an ADR
- Declined: The ADR was reviewed and the dcision was made to not implement the ADR as a long term decision, for example because of later realizations or because of an AI-assisted review. If the decision is made later on to have a second try the ADR could be moved to Proposed again.
- Cancled: Because of a later known limitation, the ADR was cancled after it was already accepted. From here on the ADR could be moved to proposed again, if the ADR becomes relevant again

## Consequences

- Looking up old decisions is easier, because they are documented including reasoning, so the project can keep complient to architecture decisions in the past
- Every ADR needs to be thoroughly thought out, since canceling accepted ADR is not foreseen and only an emergency switch, if there are blocker in the future
- After every Architecture decision, that is valid for the whole project, there needs to be an entry in this folder, if any are forgotten, the possibility of incosistency in architecture may arise
