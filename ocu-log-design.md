- while I'm happy (so far?) with only noting down the author and DOI of scientific papers, I've been saving tweets for ML papers
- many of these tweets indicate the authors of a given paper, or claim authorship
- many of these tweets also indicate a conference, and/or code repo
- these tweets could be stored alongside the links, but difficult to see what most efficient/concise format is
- could have a `tw` list alongside the link list but then unclear how to connect them
  - a proper table would be more appropriate, but not sure this is a sufficiently user accessible (cf. machine accessible) task (i.e. complexity of repeatedly doing so makes it likely a user [me] would fall out of the habit of keeping it maintained)
- could have `tw` entities as parent list nodes (but unsure if ideal to mix resources like this? 😕 )
- could somewhat standardise this by having resources be checkboxed (unlike `tw`) in log
- pretty apparent to me that `tw` metadata is somewhat incident/throwaway/will likely be [/made] redundant

update - thought I hadn't made this decision, turns out I did

- paper is main event
  - `tw` link is a subnode, gets a `via` tag
  - repo link is also a subnode, gets a `code` tag
- see https://github.com/naiveoculus/ocu-log/wiki/18⠶Jan

- notably, use of quadrille delimiters makes it apparent this is not for mobile entry, and preferably not for manual entry at all (but manual would be fine)
  - authorYY format makes papers accessible (though duplicates may arise, obviously prefer identifiers)

## programmatic write/access

(TBC)

see also: https://twitter.com/markus_with_k/status/958267788442955776