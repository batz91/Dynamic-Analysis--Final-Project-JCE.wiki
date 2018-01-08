In this diary we will document our meetings and planning for the future.

***

# **Meetings**


**Date:** 27.9.17 <br>
**Hour:** 10:00 <br>
**Location:** Vicarius office <br>

In this meeting we met for the first time with Vicarius founders and where explain about
the company and what they do. We also discussed about some options that they have to offer
for a project:
1. Dynamic program analysis - mapping and learning a process activity.
2. integration with patch engine - setting and connecting data base to Vicarius system.
3. developing remote control system - running automated commends to Vicarius agents.
4. developing analytic system - building a database for system events in a long time period.
We chose to work on option number 1 because we found it to be the most challenging.

***

**Date:** 26.10.17<br>
**Hour:** 10:00 <br>
**Location:** Vicarius office <br>

We met with Yossi and Roiy which is the CTO of Vicarius. They explained us about how<br>
they want the project to look like which programs can assist us and where to focus in the<br>
beginning.<br> Roiy showed us the progress they have made so far and which tools they have already developed.

***

**Date:** 6.11.17<br>
**Hour:** 13:30<br>
**Location:** Azrieli Collage<br>

We introduced the project to Shimrit and explained her what exactly our plan for the beginning.<br>
Shimrit gave us some comments and focused us on the important part of the project.<br>
We understood the scale of this project and that we have to minimise the part that maps<br> system calls
for each process and focus on one to five process in order for us to complete the project on time.

***

**Date:** 12.11.17<br>
**Hour:** 9:30<br>
**Location:** Azrieli Collage<br>

In the last meeting with Yossi and Roiy they Showed us A tool called frida which is an open source
tool for Dynamic instrumentation, reverse-engineers, and security researchers for developers.
We started exploring frida to see what it can do.<br> 
We started by installing frida cli and play with some commands. We saw that it can attach it self in
to a given process and with a given regex for a function name it can trace when this function is called. 
So we started looking at the javascript api for program implementation of frida and found a tool called
interceptor which with a given module name and function within the module return a pointer to the location
of this function and you can also provide it with a callback function which has a state of onEnter
which is called when a the function we trace is called. This is exactly what we need.

***

**Date:** 16.11.17<br>
**Hour:** 10:00<br>
**Location:** Azrieli Collage<br>

In the meeting with Yossi and Roiy they told us that they want our project to work on Linux so we needed
to write the project in c or c++ language for it to work on Linux OS. Luckily for us frida has it code
written in a lot of languages and one of them is c.<br>
We downloaded the frida core c api and ran the example that was built in the frida c project.
We than studied each section of the program to see what it does. We found out that in order for us
to inject a javascript code to a given process and intercept its functions we need a couple of things:
1. The process id<br>
2. what modules is this process use<br>
3. what functions hides inside a given module<br><br>
We understood that we have to speak with Vicarius team again to see where we go from here.

***

**Date:** 19.11.17<br>
**Hour:** 12:00<br>
**Location:** Azrieli Collage<br>

We spoke with Yossi on the phone and explained him where we have got so far. Yossi told us that what we
ned is IAT-Hooking which is a well documented technique for intercepting calls to imported functions.
We found an open source project online which implements this technique. We started exploring the code
to see how we modify it to our needs. However we found out that it only work for 32bit process and we want
to support 64bit process as well. We called Yossi again to tell him what we found out, Yossi told us that
he also wrote a filter driver that does the exact thing and he want us to meat him to explain how it works.

***

**Date:** 22.11.17<br>
**Hour:** 13:00<br>
**Location:** Vicarius office<br>

We met with Yossi, he sowed us how the filter driver works what each section in the code does what are the outputs and what we need to change in order for it to work for our purposes
