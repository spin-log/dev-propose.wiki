to clarify a point:

- I'm using wikis on GitHub for _access to version control_ and _to instantly view and use_ the web page it makes
  - I'm not using wikis on GitHub so as to get ever more involved in manual editing processes
    - i.e. only insofar as it's efficient, and for use on my phone
    - N.B. that phone use of GitHub wikis is no doubt inefficient, cf. a laptop keyboard
      - (phone use should generally be deprioritised imo)
- since I'm using so many wikis, it becomes increasingly ridiculous to have no local copy, and moreover to not use more sophisticated editors than a £^$£&$ing `<textarea>`
- all wikis should move to `~/spin/w/`

- as a first use case, I need to process the reading list from DL2Read:

1. parse header list (or headers)
2. read HTML tables (R definitely has new web scraping packages to make this easy? httr is it?)
3. get papers + paper PDF + presentation PDF
    - also get paper arXiv ID/NIPS ID etc. if applicable
    - this will lead to the task of making a general way to annotate a scholarly resource from its URL
4. output all these readings into a download process (if you think you're tough enough!)