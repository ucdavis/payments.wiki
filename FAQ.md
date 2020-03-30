# Invoice stuck in Processing
An invoice gets set to processing from paid with the money movement job. There was one invoice which was set to processing, but the fees transactions were not created in sloth for some reason, so every time the job ran to move to completed it couldn't find the fee transactions.
Fix is to confirm the missing transactions in sloth, set back to Paid status with SSMS, and let the job run.
Confirm transactions are created in sloth.

Note, the status in sloth is scheduled and I believe that a job in sloth then moves the money in KFS and updates the status in sloth.

The money movement job in Payments should then look for the completed fees transactions and then set the status in Payments to Completed
