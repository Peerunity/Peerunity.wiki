Draft: This is document is not intended to represent a finalized state for how PeerUnity releases will be scoped, tracked, developed, built, and distributed, but will be used to collaboratively frame out the process that we'll implement.



***

The process I'm accustomed to, and it seems fairly standard in software development,

define RELEASES, and ascribe feature goals to those releases.  We have a pipeline of beta testers identifying bugs and such for each release and those bugs are regressed and checked back into the code while developers work on the next release.  The typical problem is that new features, old bugs, bug fixes all interact in complex ways and we need a method to isolate the problems.  At each release the build managers package the thing up, make sure the docs correspond to the state of the code and begin collecting feedback on that particular release and that trickles into the QA/bug fix process(we can also put in a feedback mechanism that posts data to peershares.net).  Once you've got a good process in place everything goes MUCH faster.  

Fairly simple way to move forward, there are more complex models but it would probably be overkill here.

ex.

* June 1st     RELEASE 000.1  - coin control, basic rebranding
* August 1st   RELEASE 000.2  - GUI enhancements for dividend management
* October 1st  RELEASE 000.3  - ... you get the idea


bugs, features, other issues are tagged to specific releases.


