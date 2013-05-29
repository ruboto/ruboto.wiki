Place to discuss the goals and design options of the Ruboto API.

# Goals: 

1. Open up the entire Android API to Ruby
1. Keep the Android part of the experience similar to the Android/Java side (take advantage of Android documentation and samples)
1. Use standard Ruby components wherever possible to make the experience natural for Ruby programmers
1. Minimize Java code (i.e., not forced to generate and compile too many Java classes just to make Ruby code work) 
1. Design code to work in both Ruboto IRB and Ruboto Core (as few changes as possible), so code can be prototyped in IRB and then deployed through Core.
1. When the Android API is sufficiently cumbersome, add an optional wrapper that is more Ruby-like.

