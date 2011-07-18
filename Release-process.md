ruboto-core is released as a RubyGem.
## Before release

### Issues
Issues in the issue tracker should be marked with the upcoming version as "Milestone".  This will help in writing the release doc.

### Automated tests
All the automated tests should be green.  Tests are run with `./run_tests.sh` or `rake test`.  A matrix build has been set up at http://ci.jruby.org/view/Ruboto/

### Release Candidate
To enable testing of the release, we should create a release candidate.  This can be a proper gem marked as a pre-release, or just a gem uploaded to the GitHub download area.

### Tutorials
All the tutorials should be tested with the release candidate before final release.  At the top of each tutorial, the tester should make a note of the version with which the tutorial has been tested.

## Building the gem
The gem is built with
`rake gem` or simply `rake`.

## Release
The gem is released to rubygems.org ( https://rubygems.org/gems/ruboto-core ) with
`rake release`

## Post release announcement
Release announcement should be posted on

* ruboto mailing list
* JRuby mailing list?
* Ruby lang mailing list?
