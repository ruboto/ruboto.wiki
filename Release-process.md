Ruboto is released as a RubyGem.  We plan to release minor level versions when JRuby or Android have a minor release, or we have a new killer feature, and patch level versions whenever JRuby or Android have a patch level release or we have important bug fixes.

## Before release

### Check contributions

Check the GitHub Pull Requests to see if there are changes to pull from forks.

### Issues
Issues in the issue tracker should be marked with the upcoming version as "Milestone".  This will help in writing the release doc.  Add a dummy issue called "Release M.m.p gem" as a placeholder to keep the milestone open until the gem is released.  All issues for the upcoming version should be closed or moved to a later version before release is performed.

### TODO/FIXME markers
All TODO/FIXME should be reviewed and either removed, fixed, or postponed.

### Automated tests
All the automated tests should be green.  Tests are run with `./run_tests.sh` or `rake test`.  A matrix build has been set up at http://ci.jruby.org/view/Ruboto/

### Release doc

Create a wiki page for the release doc of the release and link to it from [[Release-docs]].  You can generate a text version of the release doc with the following line (insert your GitHub user name the milestone number):

```Ruby
require 'rubygems'
require 'highline/import'
user = ask('login   : ') {|q| q.echo = true}
pass = ask('password: ') {|q| q.echo = '*'}
milestone = ask('milestone: ', Integer) {|q| q.echo = true}
require 'uri'
require 'net/http'
require 'net/https'
require 'openssl'
require 'yaml'
uri = URI(%Q{https://api.github.com/repos/ruboto/ruboto/issues?milestone=#{milestone}&state=closed&per_page=1000})
req = Net::HTTP::Get.new(uri.request_uri)
req.basic_auth user, pass
https = Net::HTTP.new(uri.host, uri.port)
https.use_ssl = true
https.verify_mode = OpenSSL::SSL::VERIFY_NONE
res = https.start do |http|
  http.request(req)
end
YAML.load(res.body).sort_by{|i| i['number']}.map{|i| %Q{* Issue ##{i['number']} #{i['labels'].map{|l| %Q{[#{l['name']}]}}.sort.join(' ')} #{i['title']}}}.each{|i| puts i}
```

### Release Candidate
To enable testing of the release, we should create a release candidate.  This is a proper gem marked as a pre-release with version M.m.p.rc.x where x starts at 0.

Example: 0.3.0.rc.0

Announce the release candidate at least on the mailing list:

```
Subject: Ruboto 0.7.0 release candidate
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

    https://github.com/ruboto/ruboto/issues?sort=created&direction=desc&state=open 
```


### Tutorials
All the tutorials should be tested with the release candidate before final release.  At the top of each tutorial, the tester should make a note of the version with which the tutorial has been tested.

## Building the gem
The gem is built with
`rake gem` or simply `rake`.

## Release
The gem is released to rubygems.org ( https://rubygems.org/gems/ruboto ) with
`rake release`

## Post release announcement
Release announcement should be posted on

* [ruboto mailing list](http://groups.google.com/group/ruboto)
* [JRuby mailing list](mailto:user@jruby.codehaus.org?subject=[ANN] Ruboto M.m.p released!)
* Ruby lang mailing list?
* http://www.reddit.com/r/ruby/ (make sure you submit a **public** link like the wiki release doc)
* Twitter [@MrRuboto](https://twitter.com/#!/MrRuboto) link to the wiki release doc

The release announcement should include the short description of Ruboto, the list of features and bugfixes in this release, and how to install and use Ruboto.

```
Subject: [ANN] Ruboto M.m.p released!

The Ruboto team is proud to announce the release of Ruboto M.m.p.

Ruboto is a framework for writing full Android apps in Ruby. It includes support libraries and generators for creating projects, classes, tests, and more.

---- INSERT RELEASE DOC BELOW HERE ----
New in this version:

Features:

* Support for Android 3.1 api level 12

Bugfixes:

You can find a complete list of issues here:

https://github.com/ruboto/ruboto/issues?state=closed&milestone=1

---- INSERT RELEASE DOC ABOVE HERE ----

Installation:

To use Ruboto, you need to install a Java JDK, the Android SDK, Apache ANT, and a Ruby implementation.  Then do (possibly as root)

gem install ruboto


To create a project do

ruboto gen app --package <your.package.name>


You can find an introductory tutorial at https://github.com/ruboto/ruboto/wiki/Getting-started-with-Ruboto

If you have any problems or questions, come see us at http://ruboto.org/

Enjoy!

```
