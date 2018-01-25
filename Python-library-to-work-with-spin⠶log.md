tasks that could be worth automating include:
- adding a URL to the list
  - optional argument to specify a date
    - else default to adding to the current day
      - create default day if doesn't already exist
  - optional argument to specify as 'read' (checked box: `[x]`)
    - else default to unread (unchecked box: `[ ]`)
- retrieving a URL from the list

(etc.)

Better again - store an SQLite database on AWS and run checks against this rather than a git repo