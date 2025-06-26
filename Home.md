# Welcome to the OpenSm-Rebuilt wiki!

## Introduction

When Linden Research, Inc. (Linden Labs) released the source code for the Second Life Viewer under the GPLv2.1 open source license, a group of developers that came from various companies and independent individuals came together and began developing OpenSimulator.  

the intention of OpenSimulator was to be an open source multi-platform, multi-user 3D application server.  The server could be used to create virtual world environments that can be accessed through a variety of clients on multiple protocols.  OpenSimulator established an optional capability known as HyperGrid to enable the ability for visitors to vist each other on other installations of OpenSimulator across the web from the comfort of their home or office on their own OpenSimulator installation.  In accomplishing this, it became the basis of a nascent distributed Metaverse.

OpenSimulator was designed to allow virtual world developers the ability to customize their worlds using the technologies that they feel work best for them.  The OpenSimulator developers intended the framework to be easily extensible.  OpenSimulator was written in CSharp and can run on Linux, Mac, and Windows operating systems.OpenSimulator provides it's source code under the BSD License.  The BSD license is seen as a commercially friendly license to embed OpenSimulator in products.  

The OpenSimulator developers designed OpenSimulator to be capable of supporting the core of Second Life's messaging protocol as part of simulating virtual worlds similar to Second Life.  According to the OpenSimulator developers it was not their intent for OpenSimulator to be just a clone of the Second Life server platform.  Rather, their intent was to aim toward enabiling innovative feature development for virtual environments and the Metaverse at large.  Currently only a few viewers such as Firestorm, Kokua, Singularity, Dayturn, and early versions of Alchemy Viewer support the OpenSimulator protocol.

## The Problem

While the developers of OpenSimulator should be commended on the work they have done since the early days of 2007, there are numerous problems with the platform currently.  These problems include, but are not limited to incorrect interpretation of what the viewer was sending to and recieving from the second Life server through various communication packets.  Because in some cases third party viewer developers misinterpreted what they were implementing in the viewers, it caused OpenSimulator's developers to make mistakes in the implementation of code in the OpenSimulator platform.  Other issues range from security, vulnerability, memory leaks, duplicated code, issues with recursive code causing code stansas to not complete properly, incomplete or inaccurate rendering of terrain, textures, and other content in the scene, incorrect interpretations of how the scripting engine should be reading the Linden Scripting Language (LSL) causing scripts to not perform properly, and much more.

These problems create situations that could potentially put virtual worlds trying to run as a business, or even cause businesses today to run a metaverse platform that is insecure, unscalable, and vulnerable causing the potential for damage to their businsses and networks.

## The GoalFeb

I learned about second Life in February of 2008 thanks to a suggestion of a really good friend.  At the time, I was working on a text based MMORPG and she thought I might like the idea of a virtual world.  After learning about Second Life, I joined and began spending many hours eacy day learning about the platform, including how each feature worked.  I then learned about OpenSimulator and started comparing how both worked in terms of their features.  

During this time, I discovered many problems, some of which I stated earlier with OpenSimulator.  Over the years, I tried to give feedback to the developers of OpenSimulator, and developers of its various forks and offshoots which unfortunately, mostly went unanswered or unimplemented.  Over the course of time, I also had people asking me if I would consider the possibility of redoing OpenSimulator.

Because this project is not my primary work, I cannot promise that I will have a development process that is faster then others might.  My intention is to do this as a side project from my primary job.  Therefore, I ask that you please keep in mind, that I will work on the source code as time permits.  I will always welcome ideas, feedback, contributions, etc.


My goals for this project are as follows:
1. Rewrite the source code from the ground up while running the code through industry standard scanning tools to ensure there are no issues relating to security, backdoor vulnerabilities, duplication, etc.
    a. This will be accomplished using tools like SonarQube to do the scanning.
2. Implement each feature (i.e. messaging, groups, teleportation, rendering of textures, meshes, terrain, etc.) in the proper way using current industry standards.
3. Make the platform as modular as possible so that you can develop your own features and drop them in or remove them without breaking the platform.
4. Provide a sound set of instructions for setting up and running your platform installation.
5. Ensure the platform can operate properly on all platforms (i.e. Linux, Mac OS, Windows, etc.).
6. Ensure the platform is secure, scalable, and modern with a focus on the future.
7. And much more.......

## Want to contribute?

If you would like to contribute, you can do so by submitting tickets via the [Issues Tracker](https://github.com/My-Virtual-Worlds/OpenSm-Rebuilt/issues) to tell me about ideas you have for features and enhancements, bugs you might find, or questions that need answers.  When the code becomes available in a state you can download and test, you will be able to help find bugs and things that need improvement by testing and reporting issues as well.

## Credits to original developers

I want to thank the original developers of OpenSimulator, Halcyon, Aurora-Sim, WhiteCoreSim, ArribaSim, and many othe rforks and offshoots that I am not aware of for their hard work.  You can find information about each project below:

* [ArribaSim](https://github.com/ft-/arribasim-dev)
* [Aurora-Sim](https://github.com/aurora-sim/Aurora-Sim)
* [OpenSimulator](http://opensimulator.org)
* [Halcyon](https://github.com/HalcyonGrid/halcyon)
* [Moses Project](https://github.com/orgs/M-O-S-E-S/repositories)
* [WhiteCoreSim](https://github.com/WhiteCoreSim/WhiteCore-Dev)

