This page will explore the basics of using activities and intents in the context of a Ruboto app. Following the basics, you'll find an example using three activities for a camera app.

## Prerequisites

* [[Setting Up a Ruboto Development Environment]]
* [[Creating Your First Ruboto Application]]
* _To follow the camera example:_ A connected Android device with display and camera.

## *New Activity Usage

* Important Note!  The sections below this document the old style of writing an Activity.
* We have awesome new ways to use activities and intents and the best way to read about them is in Ruboto's test for them here: [ruboto/test/activity/navigation_activity.rb](https://github.com/ruboto/ruboto/blob/master/test/activity/navigation_activity.rb).

## Activity Basics

* All Activities in Android need to be registered in an applications AndroidManifest.

* ```ruboto gen app``` creates two primary Activities and registers them in the AndroidManifest:

    * RubotoActivity: a subclass of Activity with special hooks for calling code within the JRuby script container.

    * _YourAppActivity_: the main launcher Activity for your app. It is a subclass of RubotoActivity (inheriting the ability to call into your script) and also handles start-up tasks (e.g., splash screen and initializing the script container).

* You can create other RubotoActivity subclasses through ```ruboto gen class``` or use the generic RubotoActivity. 

* Reuse RubotoActivity where possible to avoid the need to recompile your app.

* The main reason to generate your own subclass of RubotoActivity is to specify some custom settings in the Manifest.

* There are two ways to relate Ruby code with your Activities:
    * Create a Ruby class and relate it to a new activity using the start_ruboto_activity method 
    * Call start_ruboto_activity method with a Ruby block

## Class-based Activities 

## Block-based Activities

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