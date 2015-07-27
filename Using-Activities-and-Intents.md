Activities and Intents are two of the main components of an Android application. Activities generally correspond to a single screen on your device. Intents are fired to indicate what you want to do next (e.g., open another Activity). This page will explore the basics of using Activities and Intents in the context of a Ruboto app. 

## Prerequisites

* [[Setting Up a Ruboto Development Environment]]
* [[Creating Your First Ruboto Application]]

## Intent Basics

You will need to use an Intent to start one of your own Activities, but you can also utilize Activities that are shared from other applications:

### Opening 3rd-Party Apps (Called in the context of an Activity)

* Camera

    ```ruby
    startActivity(
      android.content.Intent.new(
        android.provider.MediaStore::ACTION_IMAGE_CAPTURE))
    ```

* Browser (similar to above, but using java_import)

    ```ruby
    java_import "android.content.Intent"
    java_import "android.net.Uri"

    startActivity(Intent.new(Intent::ACTION_VIEW, Uri.parse("http://ruboto.org")))
    ```

* Map

    ```ruby
    java_import "android.content.Intent"
    java_import "android.net.Uri"

    startActivity(Intent.new(Intent::ACTION_VIEW, Uri.parse("geo:0,0?q=google+headquarters")))
    ```

###Opening Internal Activities

As you can see above, Intents work as normal within Android applications. Ruboto uses a few short-cut methods to manage the start up of Ruboto Activities. These methods handle the Intents required without you having to create them explicitly. See below...  

## Activity Basics

* All Activities in Android need to be registered in an application's AndroidManifest.

* ```ruboto gen app``` creates two primary Activities and registers them in the AndroidManifest:

    * RubotoActivity: a subclass of Activity with special hooks for calling code within the JRuby script container.

    * _YourAppActivity_: the main launcher Activity for your app. It is a subclass of RubotoActivity (inheriting the ability to call into your script) and also handles start-up tasks (e.g., splash screen and initializing the script container).

* You can create other RubotoActivity subclasses through ```ruboto gen class``` or use the generic RubotoActivity. 

* Reuse RubotoActivity where possible to avoid the need to recompile your app.

* The main reason to generate your own subclass of RubotoActivity is to specify some custom settings in the Manifest.

* There are two ways to relate Ruby code with your Activities:
    * Create a Ruby class and relate it to a new activity using the start_ruboto_activity method 
    * Call start_ruboto_activity method with a Ruby block

### Class-based Activities 

For most Activities, you'll create a Ruby class. RubotoActivity will find that class and create an instance of it to associate it with Java instance.

```ruby
class MyActivity
  def on_create(bundle)
    super
    set_content_view(text_view(:text => "Hello, World"))
  end
end

# To start MyActivity, call the following method from the context of an Activity.
start_ruboto_activity "MyActivity"
```

Note:
 
* This Ruby instance will forward missing method calls to the Java instance.

* The Java instance will handle checking to see if "on" methods (e.g., onCreate, onResume) are handled by the Ruby instance.

* The Java instance can also differentiate between calls made to "on" methods from Java and from Ruby. This allows the Java instance to handle calls to super from Ruby.

* You can use the Ruby instance in most cases where you need the Java instance, but there are some Java methods that will need direct access to the Java instance. In those cases, pass the @ruboto_java_instance variable.

    ```
    # Need to pass the Activity context when directly creating a Widget
    TextView.new(@ruboto_java_instance)
    ```
  
### Block-based Activities

* Call start_ruboto_activity with a block

    ```ruby
    # start_ruboto_activity is a method on Activity, so it must be called in that context
    start_ruboto_activity do
      def on_create(bundle)
        super
        ## Set up the activity
      end

      ## Other unique activity code
    end
    ```

* Behind the scenes, there is very little difference between a block-based activity and a class-based activity. The start_ruboto_activity method just generates a custom class from the block.

* One reason to use a block-based activity is that it is slightly simpler for for the creation of small activities (e.g., displaying a list to pick from).

* Another reason to use block-based activities is for ease of creating an activity that needs outside information (e.g., an array of strings to display in a list and a block to call with the selected string). 

* Sample:

    ```ruby
    # Called in the context of an Activity

    def pick_from_list(title, list, &block)
      ruboto_import_widgets :ListView

      start_ruboto_activity do
        @@list = list
        @@result_block = block

        def on_create(bundle)
          super
          setTitle title
          setContentView(
            list_view(:list => @@list, 
                      :on_item_click_listener => (proc{|av, v, p, i| @@result_block(v.text.to_s)}))
          )
        end
      end
    end

    def pick_option
      pick_from_list("Options List", %w(Option1 Option2 Option3)) do |o|
        puts "You picked: #{o}"
      end
    end
    ```

### Additional start_ruboto_activity Options

* :java_class => Specifies the Java Class to use for the activity (default: `RubotoActivity`). You may need to specify the fully-qualified Java class name (eg. `Java::ComExampleMyActivity` for the Java class `MyActivity` in the package `com.example`).

* :script => Specifies the script file to use. By default, if Ruboto can't find the class in the current code, it will look for a snake-case script (e.g., my_activity.rb).

* :theme => To specify a theme for your activity.

* :extras => To pass additional information to the new activity.

* Instead of start_ruboto_activity, you can use start_ruboto_dialog when you need a transparent or semi-transparent Activity. In this case, the theme is set in the AndroidManifest (allowing it to work). This basically forces :java_class => RubotoDialog.
