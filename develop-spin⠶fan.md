While writing the January 2018 entry on the [dev-review](https://github.com/spin-log/dev-review/wiki/18⠶Jan) wiki, in explaining [for documentation purposes] the function of `spin`⠶`log`, I realised there was actually a second, and supposed to be connected `log` as well as under `reeds`, which 

> In the general projects I use as a sort of memory palace (some parts of which have proven more robust over time than others), I have a couple of main projects - "[spin.systems](http://spin.systems/)" (abbrev. `spin`) and "queck" (abbrev. `qu`). _spin.systems_ came about towards the end of my time at university, as I was reading into optics, graphics, and physics alongside some advanced mathematical topics in algebra and machine learning, and the overwhelming amount of information seemed to call for a creative approach to organisation. _queck_ started off as a planned concept for a writing application, and turned into a broader project of reconsidering organisation/conceptual compartmentalisation. They're each quite conceptually dense, but they've provided a satisfying constancy over the last couple of years, and I see them as ultimately far more sustainable, nourishing, and enabling than my previous workflow equivalents in spreadsheets and proprietary, unnecessarily self-limiting notemaking environments.

`log` is a subproject of _spin.systems_ with a couple of meanings — the more developed (also more recently thought up, and more literal) one is simply that it is 'responsible for' all logs under `spin` [and `queck`, with which `spin` 'interacts']. The other is the name of a slightly complicated modular arrangement under `spin` ⠶ `fan`, in which `arc` and `log` are subdirectories (I initiated the repos on GitHub but still haven't pushed the changes made in the past 2 years).

```sh
louis ~/spin/fan $ ls *
arc:
atom     braille  ciel  dat.mmt  federated  liquid       noto     reed
atomism  bubble   cyc   ed       forage     mmdl.module  poetics  tort

log:
mat  space
```

While `arc` has a number of components now -- little projects I came up with while studying combinatorics and visual group theory, a few analyses of literary works, and a tool for 'braille' encoding ([similar to this](https://web.archive.org/web/20150512020549/http://kek.2fh.co/dots/)) -- this `log` hasn't seen much development. The idea I had for it was to house the output of processing dictionaries etc. (which have steadily been added to `qu` ⠶ `app` ⠶ `dat` ⠶ `cyl` ⠶ `dicts`) using the combinatorial processors in `arc` (`arc` is a 'synonym'/shortname for `appendens`, a project devoted to mathematics), and for it to do so with a numerical addressing of the namespaces involved (the management of which would fall to `spin` ⠶ `s`)

- see: [[develop spin⠶s]]

(TBC!)

### proposal

- what if the `space` under `log` (in `spin`⠶`fan`⠶`log`) represented the namespace,
  - so there'd be `reed` with its set of logs, `dev` with its set of logs, and then any other part of the system (i.e. remote org. 'part') that needed logs could have them stored in one place (i.e. locally, under the `log` dir, with multiple namespaces)
- the problem with this is that it seems to represent duplication (but *actually* the wikis aren't downloaded and don't sit normally with the project, so it is maybe to have them here?)
- this is still amenable to the dictionary/numerical processing idea (maybe? hmmmmm)
- it seems to make sense if you imagine the `mat` directory 'exfiltrates' the content of all logs together, e.g. on specific topics?
- unsure about this implementation but going ahead with this for the `dev` namespace (now abbreviated as `space`)

### early implementation note

- after adding a script to clone the `dev` [name]space under `log`, there are now git repos under the git repo.
- it might be wise to add these to the gitignore (in fact, all except src? or does src need to be moved?)
- I'd suggest only the processed results of the namespace should be versioned