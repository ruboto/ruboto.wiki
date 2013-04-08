Ruboto is released as a RubyGem.  We plan to release minor level versions when JRuby or Android have a minor release, or we have a new killer feature, and patch level versions whenever JRuby or Android have a patch level release or we have important bug fixes.

## Before release

### Check contributions

Check the GitHub Pull Requests to see if there are changes to pull from forks.

### Issues
Issues in the issue tracker should be marked with the upcoming version as "Milestone".  This will help in writing the release doc.  Add a dummy issue called "Release M.m.p gem" as a placeholder to keep the milestone open until the gem is released.  All issues for the upcoming version should be closed or moved to a later version before release is performed.

### TODO/FIXME markers
All TODO/FIXME should be reviewed and either removed, fixed, or postponed.

### Automated tests
All the automated tests should be green.  Tests are run with `rake test`, `./run_tests.sh` or `./matrix_tests.sh`.  
A matrix build has been set up at https://travis-ci.org/ruboto/ruboto
[![Build Status](https://travis-ci.org/ruboto/ruboto.png?branch=master)](https://travis-ci.org/ruboto/ruboto)

The old matrix build was at http://ci.jruby.org/view/Ruboto/


### Release doc

Create a wiki page for the release doc of the release and link to it from [[Release-docs]].  You can generate a text version of the release doc with the ```release_docs```rake task.  **Before generating the release docs update the general description and date of the release.**  Example:  https://github.com/ruboto/ruboto/issues/milestones/16/edit

```
rake release_docs
```

Input your GitHub user name, password, and the GitHub milestone number.


### Release Candidate
To enable testing of the release, we should create a release candidate.  This is a proper gem marked as a pre-release with version M.m.p.rc.x where x starts at 0.

Example: 0.3.0.rc.0

Announce the release candidate at least on the [Ruboto mailing list](http://groups.google.com/group/ruboto):

```
Subject: [ANN] Ruboto 0.7.0 release candidate
```

```
Hi all! 

With the new feature of class-based generation of Activity, Service, and BrodcastReceiver classes, it is time for a new release.

As always we need your help and feedback to ensure the quality of the release.  Please install the release candidate using 

    [sudo] gem install ruboto --pre

and test your apps after updating with 

    ruboto update app 

If you have an app released for public consumption, please let us know.  Our developer program seeks to help developers getting started using Ruboto, and ensure good quality across Ruboto releases.  Currently we are supporting the apps listed here:

    https://github.com/ruboto/ruboto/wiki/Promoted-apps 

If you are just starting with Ruboto, but still want to contribute, please select and complete one of the tutorials and mark it with the version of Ruboto you used. 

    https://github.com/ruboto/ruboto/wiki/Tutorials-and-examples 

If you find a bug or have a suggestion, please file an issue in the issue tracker: 

    https://github.com/ruboto/ruboto/issues

--
The Ruboto Team
http://ruboto.org/
```


### Tutorials
All the [tutorials](Tutorials-and-examples) should be tested with the release candidate before final release.  At the top of each tutorial, the tester should make a note of the version with which the tutorial has been tested.

## Building the gem
The gem is built with
`rake gem` or simply `rake`.

## Release
The gem is released to rubygems.org ( https://rubygems.org/gems/ruboto ) with
`rake release`

### Related apps

These apps should be released based on the new Ruboto release if there are relevant changes to **Ruboto** or **JRuby**.

* RubotoIRB
* RubotoCore
* RubotoBenchmarkClient

## Post release announcement

The release announcement should include the short description of Ruboto, the list of features and bugfixes in this release, and how to install and use Ruboto.

You can generate release docs with

    rake release_docs

Input your GitHub user name, password, and the GitHub milestone number.

Release announcement should be posted on

* [Ruboto mailing list](http://groups.google.com/group/ruboto)
* [JRuby mailing list](mailto:user@jruby.codehaus.org?subject=[ANN] Ruboto M.m.p released!)
* Ruby lang mailing list?
* [reddit](http://www.reddit.com/r/ruby/submit?title=Ruboto+%28JRuby+on+Android%29+x.x.x+released!+Adds+support+for+Android+4.1.&url=https://github.com/ruboto/ruboto/wiki/Ruboto-x.x.x-release-doc) (make sure you submit a **public** link like the wiki release doc)
* Twitter [@MrRuboto](https://twitter.com/#!/MrRuboto) link to the wiki release doc
* Add a blog post in ruboto.github.com