## Q1
Issues record the approved reason and scope for a change before work begins. Pull requests link the code changes to those Issues and enforce peer review before merging into `main`. Together, they provide full traceability from request to release, preventing unauthorized changes.

## Q2
The conflict in Part 4 happened because two branches edited the same lines in the same file independently. Teams can reduce conflicts by keeping tasks small and modular so developers rarely edit overlapping lines. Regularly pulling updates from `main` into feature branches also catches discrepancies early.

## Q3
Merging straight into `main` bypasses peer review, allowing unverified or broken code into the main baseline. It also loses the centralized review history, approval records, and discussion explaining why the change was accepted. Without pull requests, teams lose accountability and clear audit trails when troubleshooting bugs.