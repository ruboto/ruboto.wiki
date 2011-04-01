You're going to need a UI for that new Activity you've created. The standard method for creating UIs on Android is through an XML file that gets wrapped into a resource in your application at compile time. You could use that same method to add UI to you script-based application, but then you'd lose the dynamism Ruby. Generally you'll want to build your UI through your Ruby script. This is very doable, but making the Android API calls to build a UI gets old fast. ruboto.rb provides a Ruby wrapper around all those Android API calls, providing a simple DSL for generating your UI.

Let's start by looking at the old way of doing things (still works if you want to do it). Our demo UI will be a simple single line EditText with a "Search" Button to it's right. Below we'll add a ListView that we imagine would be filled in by the search.

We'll start by importing in the necessary UI widgets along with ViewGroup to get some layout constants:
```
java_import "android.widget.EditText"
java_import "android.widget.Button"
java_import "android.widget.ListView"
java_import "android.widget.LinearLayout"
java_import "android.view.ViewGroup"
```

Then, at the time the UI elements are needed, we'll make all the Android API calls:
```
# The outer layout will fill the Activity screen
outer_ll = LinearLayout.new($activity)
outer_ll.setOrientation LinearLayout::VERTICAL

# The inner layout will sit at the top of the outer layout
inner_ll = LinearLayout.new($activity)
outer_ll.addView(inner_ll)
params = inner_ll.getLayoutParams
params.width = ViewGroup::LayoutParams::FILL_PARENT
params.height = ViewGroup::LayoutParams::WRAP_CONTENT

# The search EditText will sit to the left of the inner layout
search_et = EditText.new($activity)
search_et.setSingleLine true
search_et.setHint "Enter search criteria"
inner_ll.addView(search_et)
params = search_et.getLayoutParams
params.width = ViewGroup::LayoutParams::FILL_PARENT
params.height = ViewGroup::LayoutParams::WRAP_CONTENT
params.weight = 1.0

# The search Button will sit to the right of the inner layout
search_b = Button.new($activity)
search_b.setText "Search"
search_b.setOnClickListener RubotoOnClickListener.new.handle_click{|view| do_something} 
inner_ll.addView(search_b)
params = search_b.getLayoutParams
params.width = ViewGroup::LayoutParams::WRAP_CONTENT
params.height = ViewGroup::LayoutParams::WRAP_CONTENT

# The results ListView will sit below the inner layout
results_lv = ListView.new($activity)
## Set up the ListView contents
outer_ll.addView(results_lv)
params = results_lv.getLayoutParams
params.width = ViewGroup::LayoutParams::FILL_PARENT
params.height = ViewGroup::LayoutParams::FILL_PARENT
params.weight = 1.0

$activity.setContentView outer_ll
```

You have to admit that the code above is hardly fun to write. There has to be a better way...the Ruboto way. We start by importing the widgets (ViewGroup comes in for free):
```
ruboto_import_widgets :EditText, :Button, :ListView, :LinearLayout
```

setup_content captures a block that will get evaluated (in the context of the activity) during onClick. The results of the block are sent to setContentView automatically:
```
linear_layout(:orientation => :vertical) do
  linear_layout(:layout => {:width= => :fill_parent, :width= => :wrap_content}) do
    edit_text(:single_line => true, :hint => "Enter search criteria", 
                :layout => {:width= => :fill_parent, :width= => :wrap_content, :weight= => 1.0})
    button(:text => "Search",
                :on_click_listener => RubotoOnClickListener.new.handle_click{|view| do_something},
                :layout => {:width= => :wrap_content, :width= => :wrap_content})
  end
  list_view(:layout => {:width= => :fill_parent, :width= => :fill_parent, :weight= => 1.0})
end
```

Better...more soon
