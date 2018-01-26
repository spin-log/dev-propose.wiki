I want to be able to search within the spin-systems set of organisations' repositories, but obviously can't provide this to GitHub:
- perhaps could supply a set of repos via the API to a search function, but doubt it
- if all the repos are being pushed from local copies, then searching is just a matter of knowing where they reside

To focus on the latter, this seems to dovetail with the qu-in project I already outlined

## Example

- I want to find where I saved the URL 'https://unsupervisedmethods.com/nips-accepted-papers-stats-26f124843aa0'
- I know it's probably in a wiki, and not `web-log`
- searching GitHub will probably bring this up, but other URLs will be less fortunate if e.g. it's for a university website, or some other URL found in lots of scraped content repos (also it's just slow to constantly go to GitHub search)
- this time, [it does show up](https://github.com/search?langOverride=&q=https%3A%2F%2Funsupervisedmethods.com%2Fnips-accepted-papers-stats-26f124843aa0&repo=&start_value=1&type=Wikis): but regardless, an index of all URLs in use would be very useful.

- spin ⠶ arb ⠶ [in](https://github.com/spin-arb/in/) hosts indexings
  - locations of repos on the local machine, mapped to the set of spin-systems projects [remote]
  - this would be a good place to 
- spin ⠶ arb ⠶ [id](https://github.com/spin-arb/in/) hosts identity mappings
  - e.g. of all the components of the projects, their tree structure, standardising ⠶-address notation
  - would be nice if you wouldn't have to write links manually, just do `[[spin ⠶ arb ⠶ in]]` or `[[qu ⠶ β]]` and have it figure out what was being indicated (I already do this as a form of shorthand in writing notes, so would be good to have this logic followed by a program)