# Feature design

Locate the approved specification using the project's tracker and document conventions. If the search yields no approved match, tell the owner and ask which feature or agreed requirements to use. If several specs could match, ask which one governs.

Read the spec alongside the relevant code, tests, and documentation. Trace a representative case from the current entry point to its result. Compare approaches on the same inputs and constraints, including where they enforce existing rules and what the caller observes on failure. For example, compare CSV export options on one filtered dataset with the same access checks, then trace a read failure after streaming starts. Check whether each option can deliver the failure behavior the spec promises.
