# tubba-odometry- contributor guidance

Check wheel contact through spring travel, both clearance limits and encoder direction. Recalculate distance per tick from wheel diameter and resolution with units. Match drawings and exports to the same pod.

## Working agreement

- Check the branch and local diff first. Start with the relevant source and nearby tests. Preserve unrelated edits.
- Define the expected result and run the smallest check that demonstrates it. For a documentation change, verify paths and links. Expand testing when shared behavior changes.
- Report what changed, the check and its result, and any unverified behavior. For unfinished work, leave the next step and the revision tested. Keep secrets and private handoffs out of version control.
