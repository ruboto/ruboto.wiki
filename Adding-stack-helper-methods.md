h1. Idea one

```ruby
# Options:
#   :stack_size
#   :when_done   - block performed on the calling thread
#   :when_failed - block performed on the calling thread
#   :wait        - wait for the block to complete
def do_in_thread(args = {}, &block) 
  handler = Java::android.os.Handler.new if args[:when_done] or args[:when_failed] 
  thread_proc = Proc.new do 
    begin 
      block.call 
      handler.post(args[:when_done]) if args[:when_done] 
    rescue 
      handler.post(args[:when_failed]) if args[:when_failed] 
    end 
  end 
  if args[:stack_size] 
    t = java.lang.Thread.new(nil, thread_proc, nil,  args[:stack_size]) 
  else 
    t = java.lang.Thread.new(nil, thread_proc) 
  end
  t.join if args[:wait]
  t
end
```

h3. Usage
```ruby
# Run some code with large stack and get the result
result1 = nil
do_in_thread(:wait => true){result1 = some_library_call}
do_in_thread{result1 = some_library_call}.join

# Run some code with large stack and get the result.  Specify stack size.
result2 = nil
with_large_stack(256){result2 = some_other_library_call}
do_in_thread(:stack_size => 256, :wait => true){result2 = some_other_library_call}
do_in_thread(:stack_size => 256){result1 = some_library_call}.join

# Run some code in the background with large stack
result3 = nil
do_in_thread(:stack_size => 256) do
  stuff_requiring_large_stack
  result3 = 42
end

# Run some code in the background with large stack then update the calling thread with the result.
result4 = nil
do_in_thread(:stack_size => 256, :when_done => proc{result4 = 42}) do
  stuff_requiring_large_stack
end
```

h2. Idea two
```ruby
class Object 
  def with_large_stack(stack_size_kb = 64, &block) 
    result = nil 
    t = Thread.with_large_stack(&proc{result = block.call}) 
    t.join 
    result 
  end 
end 
class Thread 
  def self.with_large_stack(stack_size_kb = 128, &block) 
    t = java.lang.Thread.new(nil, block, "block with large stack", 
stack_size_kb * 1024) 
    t.start 
    t 
  end 
end
```

h3. Usage

```ruby
# Run some code with large stack and get the result
result1 = nil
with_large_stack{result1 = some_library_call}

# Run some code with large stack and get the result.  Specify stack size.
result2 = nil
with_large_stack(256){result2 = some_other_library_call}

# Run some code in the background with large stack
result3 = nil
Thread.with_large_stack do
  stuff_requiring_large_stack
  result3 = 42
end

# Run some code in the background with large stack then update the calling thread with the result.
result3 = nil
Thread.with_large_stack do
  stuff_requiring_large_stack
  run_on_ui_thread{result3 = 42}
end
```
