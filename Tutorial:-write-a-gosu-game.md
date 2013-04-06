##  Goal

Write a small game using Gosu.


## Prerequisites

You should have completed the [[Getting started with Ruboto]] tutorial.

This tutorial has been tested with the following setups

| Platform  |  JDK   |Ruby |Ruboto    |Ruboto Core| Device  |API level|Tester|
|-----------|--------|-----|----------|-----------|----------|--------|----------|
|OS X 10.8.3|1.7.0_15|1.9.3|0.11.0.dev|   0.5.3   | Emulator |   10   |[donV](https://github.com/donV)|
|Windows XP SP3|1.6.0_35|1.9.3|0.11.0.dev|   ???   | BlueStacks Emulator |   16   |[ashes999](https://github.com/ashes999)|
|Ubuntu 12.04|6b27-1.12.3|1.8.7|0.10.2|   ???   | Point of View, Mobii 10.1 |   11   |[neochuky](https://github.com/neochuky)|


## Further reading

http://www.libgosu.org


## Create the app and install it

Connect your device or start the emulator.

```
ruboto gen app --package org.ruboto.example.arkanoid
cd arkanoid
rake install start
```

You should see the standard "What hath Matz wrought?" screen.

![A fresh app](https://github.com/ruboto/ruboto/raw/master/examples/screen_shot_fresh_app.png)


## Add the **gosu_android** gem to your app

Create a new file **Gemfile.apk** with the following content

```Ruby
source 'https://rubygems.org/'

gem 'gosu_android'
```


## Add the Arkanoid activity from the [gosu_android](https://github.com/neochuky/gosu-android) repository

Copy the contents of the Arkanoid example from the gosu_android examples directory:

https://github.com/neochuky/gosu-android/blob/master/examples/arkanoid.rb

The contents should replace the content of the **src/arkanoid_activity.rb** file.

For convenience, we have included the file here:

```Ruby
require 'gosu_android'

class GameWindow < Gosu::Window
  def initialize
    super 600, 480, false, 30
    self.caption = "Gosu Arkanoid"
    self.physics_manager.gravity_y = 0
    @score = 0  
    @song = Gosu::Song.new(self, Ruboto::R::raw::chriss_onac_tempo_red)
    @beep = Gosu::Sample.new(self, Ruboto::R::raw::beep)
    @p1x = 0

    @ball = Gosu::Square.new(self, Ruboto::R::drawable::ball, 100, 200, 0, 50, 20, 100, 100)

    @player_x = 300
    @player_y = 473    
    @size = 110
    # 25 is to compesate square size of the ball
    @size2 = @size/2 - 25    
    @player = Gosu::Plane.new(self,Ruboto::R::drawable::bar_hor, [@player_x, @player_y], [@player_x + @size, @player_y],  0)

    #Left plane
    @p1 = Gosu::Plane.new(self, Ruboto::R::drawable::bar, [0, 0], [0, 480], 0)
    #Top plane
    @p2 = Gosu::Plane.new(self, Ruboto::R::drawable::bar, [600, 0], [0, 0], 0)
    #Right plane
    @p3 = Gosu::Plane.new(self,Ruboto::R::drawable::bar, [600, 480], [600, 0], 0)
    
    @blocks = []
    @blocks_position = []
    block_x = 150
    block_y = 120
    img = Ruboto::R::drawable::bar_hor
    2.times do |i|
      3.times do |j|
        @blocks.push Gosu::Plane.new(self, img, [block_x + (@size + 30)*i , block_y + 30*j ], [block_x + (@size + 30)*(i + 1), block_y + 30*j ],  0)
        @blocks_position.push [block_x + (@size + 30)*i, block_y + 30*j]
      end
    end
    
    6.times do |i|
      self.apply_physics @blocks[i]
    end
    
    self.apply_physics @ball
    self.apply_physics @player
    self.apply_physics @p1
    self.apply_physics @p2
    self.apply_physics @p3
    @font = Gosu::Font.new(self, Gosu::default_font_name, 20)
    @song.play true
  end

  def update
    if @ball.center[1] > 480
        @ball.position[1] = 200
        @ball.velocity[1] = -@ball.velocity[0]
        @beep.play      
    end
  end
 
  def object_collided( x, y, other_object ) 
    if(@blocks.include? other_object )      
      @score += 1
      self.stop_physics other_object
      @blocks_position.delete_at(@blocks.index other_object)
      @blocks.delete other_object
    end
    @beep.play
  end 

  def touch_moved(touch)
    touch.y = touch.y - @size2
    @player_x = touch.x
    @player.bottom_limit[0] = @player_x 
    @player.top_limit[0] = @player_x + @size
  end
  
  def draw
    @blocks.each_index do |i|
      @blocks[i].draw(@blocks_position[i][0], @blocks_position[i][1], 0)
    end
    
    @ball.draw
    @player.draw(@player_x, @player_y, 0)
    @font.draw("Score: #{@score}", 10, 10, 3, 1.0, 1.0, 0xffffff00)
  end
 
end

class ArkanoidActivity
  def on_create(bundle)
    super(bundle)
    Gosu::AndroidInitializer.instance.start(self)
    rescue Exception => e
      puts "#{ e } (#{ e.class } #{e.message} #{e.backtrace.inspect} )!"    
  end  
  
  def on_ready
    window = GameWindow.new
    window.show    
    rescue Exception => e
      puts "#{ e } (#{ e.class } #{e.message} #{e.backtrace.inspect} )!"    
  end
end
```



## Add the game resources

Go to https://github.com/neochuky/gosu-android/tree/master/res

Copy the two directories **drawable-nodpi** and **raw** to the **res** directory of your app.


## Try it!

Build, install and run the application

```
rake install start
```

You should now se a simple pad-and-ball game.

Enjoy!