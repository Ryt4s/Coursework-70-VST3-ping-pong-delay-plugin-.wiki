**Home**

The VST3 plugin developed implements the ping-pong delay effect, a stereo feedback delay bounced back and forth between the right and left channels and has a stereo input and output. The following parameters, which are applied by default on the same channel, are also included; a delay time of (0-3000 milliseconds), feedback (0-0.99), a wet/Dry Mix (0-1.0), and an additional feature of a balanced input.

![](https://raw.githubusercontent.com/Ryt4s/Coursework-70-VST3-ping-pong-delay-plugin-/main/Wiki%20pictures/Picture%201.png)

**Building the plugin**

1.	The VST3 ping-pong delay plugin is developed with the JUCE framework version 6, which can be downloaded from https://juce.com/get-juce, then the program can be run and edited in Visual Studio in windows or Xcode if working on Mac.

![](https://github.com/Ryt4s/Coursework-70-VST3-ping-pong-delay-plugin-/blob/main/Wiki%20pictures/Picture%202.png?raw=true)

**Parameter features**

**Delay Time**

Ping-pong delay effect is a delay effect that an echo is heard on the first channel than to the next opposite channel. This parameter defines the delay time between the two consecutive echoes.


![](https://github.com/Ryt4s/Coursework-70-VST3-ping-pong-delay-plugin-/blob/16eae9a0c16f898d2b46695796187da4397e84bd/Wiki%20pictures/Picture%203.png)

**Feedback**

This parameter defines the amount of feedback from the output back to the effect's input (assigned across the right and left). Is the amount of the transmitted signal fed back through the delay.

**Wet/Dry Mix**

The Wet control defines how much of the transmitted will go through to the output, and the Dry control defines how much of the transm

![](https://github.com/Ryt4s/Coursework-70-VST3-ping-pong-delay-plugin-/blob/main/Wiki%20pictures/Picture%204.png?raw=true)

itted will go through the input.

![](https://github.com/Ryt4s/Coursework-70-VST3-ping-pong-delay-plugin-/blob/16eae9a0c16f898d2b46695796187da4397e84bd/Wiki%20pictures/Picture%204.png)

**Advanced Task Undertaken**

An additional feature of balance input was incorporated into the plugin in the project.

**Balance Input**

This parameter defines the number of inputs feeding into the AudioNode.

![](https://github.com/Ryt4s/Coursework-70-VST3-ping-pong-delay-plugin-/blob/main/Wiki%20pictures/Picture%206.png?raw=true)

**What bugs does your plugin currently have (if any)?**

Currently, there are no bugs in the program; all the functionalities in the program are working well.

**Were you to continue to develop this project, what would be the next step(s)? How would you improve upon or develop the work?"**

Suppose the project were to continue. Some of the additional functionalities to be incorporated in the plugin include; Effect level, Filter Cutoff, and the Filter Q.
