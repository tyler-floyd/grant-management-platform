# Recipients are scoped to an Agency, not to the Government Entity

Recipients could have been shared at the Government Entity level to enable aggregate "how much has this household received across all agencies?" reporting. We chose Agency-scoped instead: each Agency owns and manages its own Recipient list, and two Agencies cannot share a Recipient record.

The cross-Vertical allocation use case (a Public Services Program declaring money against a Single Family Recipient) works within a single Agency's Programs — an Agency that runs programs across multiple Verticals can cross-reference its own Recipients. The Government Entity cannot de-duplicate or aggregate Recipients across Agencies without an external process.

Chosen because it keeps access control simple (you only ever see your own Agency's Recipients) and avoids the ownership/editing complexity of a shared pool. If cross-agency aggregate reporting becomes a requirement later, it would need to be handled as a reporting layer on top, not a change to the core ownership model.
