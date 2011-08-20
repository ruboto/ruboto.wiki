## Our goal

We want to access an SQLite database using ActiveRecord.

## Prerequisites

* You should have completed the [[Tutorial: Getting started with Ruboto]].
* Internet access to download gems.

This tutorial has been tested with the following setups:

ruboto|jruby-jars| ActiveRecord | ARJDBC | Device          | Tester |
------|----------|--------------|--------|-----------------|--------|
0.3.3 |   1.6.3  |     3.0.8    |  1.1.1 | Acer Iconia 500 |[donv](https://github.com/donv)|


## Create your project

```
ruboto gen app --package org.ruboto.example.sqlite_ar
cd sqlite_ar
```

## Setup emulator

Skip this if you already have an emulator running or a device connected.

Create an emulator image called "Android_3.0".

```
android -s create avd -f -n Android_3.0 -t android-11
```

Now start your emulator with

```
rake emulator
```

## Enable script updates

Skip this if you use the emulator.  It is only needed when developing on an actual device.

Edit **AndroidManifest.xml**.  Add the following line just after the **uses-sdk** tag:

```
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

## Add the gems to your Gemfile

Generate a gemfile

```
bundle init
```

Rename **Gemfile** to **Gemfile.apk** and edit it to this

```
source "http://rubygems.org"

gem 'activerecord'
gem 'activerecord-jdbc-adapter'
gem 'activerecord-jdbcsqlite3-adapter'
gem 'sqldroid'
```

Build, install, and start the application:

```
rake update_scripts:restart
```

## Configure load path

Create a new file **assets/scripts/config.rb**, and add the following:

```ruby
require 'fileutils'

PROJECT_DIR = File.expand_path('..', File.dirname(__FILE__))
SRC_DIR = "#{PROJECT_DIR}/scripts"
DATA_DIR = "#{PROJECT_DIR}/data"

FileUtils.mkdir_p(DATA_DIR)

with_large_stack(:name => 'load active support'){require 'active_support'}
with_large_stack{require 'active_support/dependencies'}
$: << SRC_DIR
ActiveSupport::Dependencies.autoload_paths << SRC_DIR
```

Then add this line just below the top of **assets/scripts/sqlite_ar_activity.rb**:

```
require File.expand_path('config', File.dirname(__FILE__))
```

Do a full build and install the application:

```
rake update_scripts:restart
```


## Configure database

Create a new file **assets/scripts/android_logger.rb**

```ruby
class AndroidLogger
  def self.debug(*args)
    # Java::android.util.Log.d *args
    puts *args
  end
    
  def self.debug?
    true
  end

  def self.info(*args)
    # Java::android.util.Log.i *args
    puts *args
  end

  def self.warn(*args)
    # Java::android.util.Log.w *args
    puts *args
  end

  def self.error(*args)
    # Java::android.util.Log.e *args
    args.each do |m|
      if m.is_a? Exception
        puts m.message
        puts m.backtrace.join("\n")
      end
      puts m
    end
  end
end
```

Create a new file **assets/scripts/database.rb**

```ruby
require 'active_record'

ENVIRONMENT = 'production'
DB_DIR = "#{DATA_DIR}/sqlite-#{ENVIRONMENT}"
ActiveRecord::Base.logger = AndroidLogger

connection_options = {
  :adapter => 'jdbcsqlite3',
  :driver   => 'org.sqldroid.SQLDroidDriver',
  :url      => "jdbc:sqldroid:#{DB_DIR}",
  :database => DB_DIR,
  :pool     => 30,
  :timeout => 25000,
}

ActiveRecord::Base.configurations = {
  ENVIRONMENT => connection_options,
}

ActiveRecord::Base.establish_connection(ActiveRecord::Base.configurations[ENVIRONMENT])
```

Load the file at the end of **assets/scripts/config.rb**

```ruby
with_large_stack{require 'database'}
```

## Add migrations

Create a new file **assets/scripts/migrate.rb**

```ruby
MIGRATION_PATH = File.expand_path("#{SRC_DIR}/migrate")
migrator = ActiveRecord::Migrator.new(:up, MIGRATION_PATH)
if migrator.pending_migrations.size > 0
  migrator.migrate
end
```

Load the file at the end of **assets/scripts/config.rb**

```ruby
with_large_stack{require 'migrate'}
```

Create a new file in **assets/scripts/migrate/001_create_people.rb**

```ruby
class CreatePeople < ActiveRecord::Migration
  def self.up
    create_table :people do |t|
      t.string :name, :limit => 32, :null => false
      t.date :birthdate
      t.timestamps
    end
    add_index :people, :name, :unique => true
  end

  def self.down
    drop_table :people
  end
end
```

Do a full build and install the application:

```
rake update_scripts:restart
```

This will take a while.



## Add data and display table

Create a new file **assets/scripts/person.rb**

```ruby
class Person < ActiveRecord::Base
  validates_presence_of :name
  validates_uniqueness_of :name
end
```

Edit **assets/scripts/sqlite_ar_activity.rb** to

```ruby
require 'ruboto'
require File.expand_path('config.rb', File.dirname(__FILE__))

ruboto_import_widgets :LinearLayout, :ListView

$activity.handle_create do |bundle|
  setTitle 'People'

  setup_content do
    linear_layout :orientation => LinearLayout::VERTICAL do
      with_large_stack{@people = Person.all}
      @list_view = list_view :list => @people.map{|s| s.name}
    end
  end
  
  with_large_stack do
    Person.delete_all
    Person.create :name => 'Charles Oliver Nutter'
    Person.create :name => 'Jan Berkel'
    Person.create :name => 'Scott Moyer'
    Person.create :name => 'Daniel Jackoway'
    Person.create :name => 'Uwe Kubosch'
    Person.create :name => 'Roberto Gonzalez'
  end
end
```

Update the scripts and restart the application:

```
rake update_scripts:restart
```

You should now see a list of people on your screen.
