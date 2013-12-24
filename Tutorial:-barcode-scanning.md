## Our goal

We want to scan barcodes and display their content.

We will be using ZXing:

* http://code.google.com/p/zxing/
* http://code.google.com/p/android-zxinglib/

## Prerequisites

* You should have completed the [[Getting started with Ruboto]].
* You need a device with camera connected with USB debugging.
* Internet access to download the jar.

This tutorial has been tested with the following setups:

  ruboto  |RubotoCore| ZXing | Device              | Android|Android SDK| Tester                        |
----------|----------|-------|---------------------|--------|-----------|-------------------------------|
   1.0.0  |   0.5.6  | 2.3.0 |Samsung Galaxy S3    |  4.1.2 |    22.3   |[donv](https://github.com/donv)|


## Setup environment

```
ruboto setup -t 15
```

## Create your project

```
ruboto gen app -t 15 --package org.ruboto.example.barcode_scanning
cd barcode_scanning
```

## Add the ZXing core jar to your project

Download https://android-zxinglib.googlecode.com/files/android-zxinglib-1.0.zip, unpack it and copy ```android-zxinglib-1.0/ZXingLib/libs/core.jar``` to the ```libs``` directory in your project.

## Add the primary activity

Edit *src/barcode_scanning_activity.rb* to this:

```ruby
require 'ruboto/widget'
require 'ruboto/util/toast'

ruboto_import_widgets :Button, :LinearLayout, :TextView

# http://code.google.com/p/zxing/
# http://code.google.com/p/android-zxinglib/
import 'jim.h.common.android.lib.zxing.config.ZXingLibConfig'
import 'jim.h.common.android.lib.zxing.integrator.IntentIntegrator'
import 'jim.h.common.android.lib.zxing.integrator.IntentResult'

class BarcodeScanningActivity
  def onCreate(bundle)
    super
    set_title 'Domo arigato, Mr Ruboto!'

    @zxing_config = ZXingLibConfig.new
    @use_flash = true

    self.content_view =
        linear_layout :orientation => :vertical do
          @text_view = text_view :text => 'What hath Matz wrought?', :id => 42, 
                                 :layout => {:width => :match_parent},
                                 :gravity => :center, :text_size => 48.0
          button :text => 'Barcode scan', :layout => {:width => :match_parent},
                 :on_click_listener => proc { scan_barcode }
        end
  rescue Exception
    puts "Exception creating activity: #{$!}"
    puts $!.backtrace.join("\n")
  end

  def onCreateOptionsMenu(menu)
    puts 'onCreateOptionsMenu'
    @save_button = menu.add('Save').set_enabled(false).setOnMenuItemClickListener do
      save
      true
    end
    @save_button.show_as_action = android.view.MenuItem::SHOW_AS_ACTION_IF_ROOM

    menu.add('Update poles').setOnMenuItemClickListener do
      get_poles_from_server
      true
    end
    
    menu.add('Send poles').setOnMenuItemClickListener do
      send_poles_to_server
      true
    end
    
    menu.add('Use flash').set_checkable(true).set_checked(@use_flash).setOnMenuItemClickListener do |mi|
      mi.set_checked(@use_flash = !@use_flash)
      true
    end

    menu.add('Exit').setOnMenuItemClickListener do
      @exit_requested = true
      finish
      true
    end

    true
  end

  def onActivityResult(request_code, result_code, data)
    puts 'onActivityResult'
    super
    if request_code == IntentIntegrator::REQUEST_CODE
      scan_result = IntentIntegrator.parseActivityResult(request_code, result_code, data)
      return unless scan_result

      if scan_content = scan_result.contents
        run_on_ui_thread { @lcu_text.text = scan_content }
      end
    elsif request_code == RadioScanActivity::REQUEST_CODE && result_code == RadioScanActivity::OK
      mac = data.getStringExtra("mac")
      run_on_ui_thread { @lcu_text.text = mac }
    end
  end

  private

  def scan_barcode
    @zxing_config.useFlash = @use_flash
    IntentIntegrator.initiateScan(self, @zxing_config)
  end

end
```

## Go!

Update the scripts and restart the application:

```
rake update_scripts:restart
```

You should see a progress dialog and then a button that will start the barcode scanning.

Enjoy!
