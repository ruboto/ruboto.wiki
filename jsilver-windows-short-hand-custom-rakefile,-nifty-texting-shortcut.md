```ruby
# hope you're using HAXM

task :boot do
  puts "booting"
  `emulator -avd Android_4.1 -partition-size 200 -no-audio -no-boot-anim`
end

task :off do
  puts "shutdown"
  `taskkill /IM emulator-x86.exe`
end

task :send do
  puts 'sending scripts'
  `rake update_scripts:restart`
end

task :subl do
  `sublime_text .`
end

task :log do
  exec('adb logcat')
end

task :manager do
  `android`
end

task :send_text do
  # black magic
  text = ARGV.last
  require 'socket'
  ts = TCPSocket.open('localhost', 5554)
  unless ts.closed?
    ts.puts("sms send 4204206969 #{text}")
  end
  # supplementary magic
  task text.to_sym do ; end
end

task :build do
  # `rake install:clean start`
  Rake::Task['install'].invoke('clean start')
end
```