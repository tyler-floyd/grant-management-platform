# Rejected Reports return to draft, no revision history

When an admin rejects a submitted Report, it returns to draft status with a required rejection comment. The agency edits it and resubmits. The full status machine is: draft → submitted → approved, with rejected being a transition back to draft rather than a terminal state.

A revision-per-rejection approach (preserving each submission attempt as a read-only snapshot) was considered. It was rejected as over-engineered for the common case — an agency made an error, the admin notes what to fix, the agency corrects and resubmits. If a full paper trail of every submission attempt becomes a compliance requirement, a revision model can be added, but the current status field approach does not accommodate it without a schema change.
