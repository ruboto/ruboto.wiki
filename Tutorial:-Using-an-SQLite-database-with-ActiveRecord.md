## Our goal

We want to access an SQLite database using ActiveRecord.

## Prerequisites

* You should have completed the [[Getting started with Ruboto]].
* Have an emulator running or a device with USB debugging connected.
* The device/emulator must run Android 3.0 (api level android-11) or later.
* Internet access to download gems.

This tutorial has been tested with the following setups:

  ruboto  |RubotoCore| ActiveRecord | ARJDBC | Device              | Android|Android SDK| Tester |
----------|----------|--------------|--------|---------------------|--------|-----------|--------|
  0.6.0   |   0.4.7  |    3.1.6     |  1.2.2 | Samsung Galaxy Pad 2|  4.0.3 |     19    |[donv](https://github.com/donv)|
  0.5.4   |   0.4.7  |    3.1.4     |  1.2.2 | ASUS TF101          |  4.0.3 |     15    |[donv](https://github.com/donv)|
0.4.1.rc.3|   0.4.5  |    3.0.10    |  1.2.0 | ASUS TF101          |   3.2  |           |[donv](https://github.com/donv)|


## Create your project

```
ruboto gen app --package org.ruboto.example.sqlite_ar --target android-11
cd sqlite_ar
```

## Add the gems to your Gemfile

Create a new file **Gemfile.apk**, and add the following:

```
source "http://rubygems.org"

gem 'activerecord', '~>3.1.1'
gem 'activerecord-jdbc-adapter'
gem 'activerecord-jdbcsqlite3-adapter'
gem 'sqldroid'
```

Build, install, and start the application:

```
rake update_scripts:restart
```

## Configure load path

Create a new file **src/config.rb**, and add the following:

```ruby
require 'ruboto/util/stack'
require 'fileutils'

SRC_DIR       = 'file:' + $activity.package_manager.getApplicationInfo($package_name, 0).sourceDir + '!/'
DATA_DIR      = $activity.files_dir.path

with_large_stack(:name => 'load active support'){require 'active_support'}
with_large_stack(:name => 'load dependecies'){require 'active_support/dependencies'}

if sdcard = $activity.get_external_files_dir(nil)
  $: << "#{sdcard.path}/scripts"
  ActiveSupport::Dependencies.autoload_paths << "#{sdcard.path}/scripts"
end

$: << SRC_DIR
ActiveSupport::Dependencies.autoload_paths << SRC_DIR
```

Then add this line just below the top of **src/sqlite_ar_activity.rb**:

```
require 'config'
```

Do a full build and install the application:

```
rake update_scripts:restart
```


## Configure database

Create a new file **src/android_logger.rb**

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

Create a new file **src/database.rb**

```ruby
require 'active_record'
require	'android_logger'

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

Load the file at the end of **src/config.rb**

```ruby
with_large_stack{require 'database'}
```

Do a full build and install the application:

```
rake update_scripts:restart
```

This will take a while.



## Add migrations

Create a new file **src/migrate.rb**

```ruby
MIGRATION_PATH = File.expand_path("#{SRC_DIR}/migrate")
puts "Looking for migration scripts in #{MIGRATION_PATH}"
migrator = ActiveRecord::Migrator.new(:up, MIGRATION_PATH)
if migrator.pending_migrations.size > 0
  puts "Found #{migrator.pending_migrations.size} migrations."
  migrator.migrate
end
```

Load the file at the end of **src/config.rb**

```ruby
with_large_stack{require 'migrate'}
```

Create a new file in **src/migrate/001_create_people.rb**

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

Create a new file **src/person.rb**

```ruby
class Person < ActiveRecord::Base
  validates_presence_of :name
  validates_uniqueness_of :name
end
```

Edit **src/sqlite_ar_activity.rb** to

```ruby
require 'ruboto/widget'
require 'ruboto/util/stack'
require 'config'

ruboto_import_widgets :LinearLayout, :ListView

class SqliteArActivity
  def on_create(bundle)
    setTitle 'People'

    set_content_view = linear_layout :orientation => :vertical do
        with_large_stack{@people = Person.order(:name).all}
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
end
```

Update the scripts and restart the application:

```
rake update_scripts:restart
```

You should now see a list of people on your screen.
