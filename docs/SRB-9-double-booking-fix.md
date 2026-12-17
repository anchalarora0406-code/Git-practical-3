# SRB-9 Prevent double-booking

JIRA: SRB-9 (bug, blocks SRB-4)

Fix: save a booking only if no other booking exists for the same room and time slot, using a database unique constraint and a transaction.
The second student gets the message "This slot is already taken".
