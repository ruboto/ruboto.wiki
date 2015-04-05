Ruboto is released as a RubyGem.  We plan to release minor level versions when JRuby or Android have a minor release or we have a new killer feature, and patch level versions whenever JRuby or Android have a patch level release or we have important bug fixes.  Usually there is a release every month.

## Plan a release

### Milestone and Issues

Create a [GitHub Milestone](https://github.com/ruboto/ruboto/milestones) with the name of the release version and set the planned release date.  Issues in the issue tracker should be marked with the upcoming version as Milestone.  This will help in writing the release doc.  Add a placeholder issue called "Release M.m.p gem" as a placeholder to keep the milestone open until the gem is released.

## Before release

### Check contributions

Check the GitHub Pull Requests to see if there are changes to pull from forks.

### Issues

All issues for the upcoming version should be closed or moved to a later version before release is performed.

### TODO/FIXME markers
All TODO/FIXME should be reviewed and either removed, fixed, or postponed.

### Automated tests
All the automated tests should be green.  Tests are run with `rake test`, `./run_tests.sh` or `./matrix_tests.sh`.  
A matrix build has been set up at https://travis-ci.org/ruboto/ruboto
[![Build Status](https://travis-ci.org/ruboto/ruboto.png?branch=master)](https://travis-ci.org/ruboto/ruboto)

The old matrix build was at http://ci.jruby.org/view/Ruboto/

### Update the milestone description
**Before generating the release docs update the general description and date of the release.**

Example:  https://github.com/ruboto/ruboto/issues/milestones/16/edit

The milestone description will be inserted in the release docs.

### Release Candidate
To enable testing of the release, we often create a release candidate.  This is a proper gem marked as a pre-release with version M.m.p.rc.x where x starts at 0.

Example: 0.3.0.rc.0

You can generate a release candidate announcement with

    rake release_docs

Announce the release candidate at least on the [Ruboto mailing list](http://groups.google.com/group/ruboto).


### Tutorials
All the [tutorials](Tutorials-and-examples) should be tested with the release candidate before final release.  At the top of each tutorial, the tester should make a note of the version with which the tutorial has been tested.


## Release
The gem is released to rubygems.org ( https://rubygems.org/gems/ruboto ) with

    rake release


## Post release announcement

The **release** task automatically posts the **release blog post** on http://ruboto.org/news.html

The release announcement should include the short description of Ruboto, the list of features and bugfixes in this release, and how to install and use Ruboto.

You can generate a text version of the release doc with the ```release_docs```rake task.
```
rake release_docs
```

Input your GitHub user name, password, and the GitHub milestone number.

Release announcement should be posted on

* [Ruboto mailing list](https://groups.google.com/forum/#!newtopic/ruboto)
* [JRuby mailing list](mailto:user@jruby.codehaus.org?subject=[ANN] Ruboto M.m.p released!)
* Ruby lang mailing list?
* [reddit](http://www.reddit.com/r/ruby/submit?title=Ruboto+%28JRuby+on+Android%29+x.x.x+released!+Adds+support+for+Android+4.1.&url=http://ruboto.org/2013/05/11/Ruboto-x.x.x-release-doc.html) (make sure you submit a **public** link like the release blog post)
* Twitter [@MrRuboto](https://twitter.com/#!/MrRuboto) link to the release blog post.  Tag with ```#ruboto```.



### Related apps

These apps should be released based on the new Ruboto release if there are relevant changes to **Ruboto** or **JRuby**.

* RubotoIRB
* RubotoCore
* RubotoBenchmarkClient