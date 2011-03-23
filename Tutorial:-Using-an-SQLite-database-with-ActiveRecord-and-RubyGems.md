h2. Our goal

We want to access an SQLite database using ActiveRecord.

h2. Prerequisites

You should have completed the "Getting started" tutorial.

This tutorial has been tested with the following setups:
* ruboto-core-0.0.4, jruby-jars-1.6.0, and android emulator with api-level 7.

h2. Create your project
> jruby -S ruboto gen app --package org.ruboto.example.sqlite_ar
> cd sqlite_ar

h2. Add the gems directory with gems
<pre><code>mkdir -p assets/vendor/gems/1.8
jruby -S gem install --install-dir assets/vendor/gems/1.8 activerecord-jdbcsqlite3-adapter</code></pre>

h2. Configure RubyGems to use our gems directory

Create a new file *assets/scripts/config.rb*, and add the following:
```ruby
require 'fileutils'
require 'socket'

class Thread
  def self.with_large_stack(stack_size_kb = 128, &block)
    t = java.lang.Thread.new(nil, nil, "runWithLargeStack", k * 1024) do
      begin
        block.call
      rescue
        puts $!.message
        puts $!.backtrace.join("\n")
        raise $!
      end
    end
    t.start
    t
  end
end

PROJECT_DIR = File.expand_path('..', File.dirname(__FILE__))
SRC_DIR = "#{PROJECT_DIR}/scripts"
DATA_DIR = "#{PROJECT_DIR}/data"
GEM_DIR = "#{PROJECT_DIR}/scripts/gems/1.8"
ENV['GEM_PATH'] = GEM_DIR

FileUtils.mkdir_p(DATA_DIR)

Thread.with_large_stack{require 'rubygems'}.join
Thread.with_large_stack{require 'active_support'}.join
require 'active_support/dependencies'
$: << SRC_DIR
ActiveSupport::Dependencies.autoload_paths << SRC_DIR
```

Then add this line just below the top of *assets/scripts/sqlite_ar.rb*:
<pre><code>require 'config'</code></pre>

h2. 