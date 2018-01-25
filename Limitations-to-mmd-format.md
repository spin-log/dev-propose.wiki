Take for example the following section, written in `.md` and `.mmd` - note how the syntax of `,,` imposes a maximum nesting level - arguably good, since overly nested writing more often than not is indicative of overspecification, but ultimately it's kind of limiting for a format intended for technical writing.

```markdown
tasks that could be worth automating include:

- adding a URL to the list
  - optional argument to specify a date
    - else default to adding to the current day
      - create default day if doesn't already exist
  - optional argument to specify as 'read' (checked box: `[x]`)
    - else default to unread (unchecked box: `[ ]`)
- retrieving a URL from the list
```

```mmd
-tasks that could be worth automating include:
-:adding a URL to the list
-..optional argument to specify a date
-..else default to adding to the current day
-..create default day if doesn't already exist
-,,optional argument to specify as 'read' (checked box: `[x]`)
-..else default to unread (unchecked box: `[ ]`)
-,:retrieving a URL from the list
```

- (example [via](https://github.com/spin-log/dev-propose/wiki/Python-library-to-work-with-spin%E2%A0%B6log))

I would propose treating it similarly to `#` at this point - each subsequent `,` added to the symbol should indicate a further level back up the nesting hierarchy.