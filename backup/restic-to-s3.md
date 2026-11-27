# Restic to object storage

Nightly, encrypted client side, short retention.

    restic -r s3:https://... backup /srv /etc
    restic -r s3:https://... forget --keep-daily 7 --keep-weekly 4 --prune

Prune weekly rather than nightly, it is the expensive part.

Restore drills go on the calendar monthly. An untested backup is a rumour.
