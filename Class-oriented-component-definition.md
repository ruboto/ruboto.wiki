## Utopia
This page seeks to define the API for defining Activities, Services, BroadcastReceivers and other callback objects without regarding implementation limitations in the first phase.  That will come later.


## Activity
```ruby
require 'ruboto/activity'

class My Activity
  def on_create
    ...
  end

  def on_resume
    ...
  end

  ...
end
```


## Service
```ruby
require 'ruboto/service'

class MyService < RubotoService
  def on_create
    ...
  end

  def on_start_command
    ...
  end

  ...
end
```


## BroadCastReceiver
```ruby
require 'ruboto/broadcast_receiver'

class MyBroadcastReceiver < RubotoBroadcastReceiver
  def on_create
    ...
  end

  def on_receive
    ...
  end

  ...
end
```


## Callbacks

```ruby
require 'ruboto/callback'

class MyCallBack < RubotoCallback
  callbacks_for android.opengl.GLSurfaceView.Renderer

  def on_some_event
    ...
  end

  def on_some_other_event
    ...
  end

  ...
end
```
