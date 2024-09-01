
These are suggested topics about Cuis-Smalltalk programming or any related ones to discuss during our monthly meeting. 

The idea is to have a list of topics suggested by the community then during the meeting Juan or any other volunteer shares his/her know how. We want the meeting to be interactive with questions and answers.

The meeting duration is from 30 min to 60 min and video recorded for later use.

## Involve University
* How will get university and engineering schools involved in teaching Cuis-Smalltalk? 
* How to have students involved in very precisely delimited projects in the Cuis community?

##  Managing code exception
* [Discussion on this topic](https://lists.cuis.st/mailman/archives/cuis-dev/2024-April/008660.html)
* [Documentation](http://www.lirmm.fr/~dony/postscript/exc-EHCOS11.pdf)

## Persistence as Object
What are the options to save/load a tree of Cuis objects to a file?

## You don't lose your work
**-Partially DONE**. Visit http://cuis.st/community

Pulling the plug on your computer or setting Smalltalk to `nil` is not something one recovers from in most other IDEs.

Having a ChangeSet is all well and good, but when and how do you use it?

What is the difference between a fileout and a change set?  When to use packages/changesets/fileouts?

What about changing the shape (ivars) of the class?  How does this work?  What checks are in place?  What breaks things?

How does one, in general, manage change?  What should one be aware of as one write code?

What about repeatedly going back to an old image during "catastrophic debugging?"


I find I under utilize ChangeSets, but when I need them, I really, really need them!

### A couple of questions
I don't think we talked about the emergency evaluator, any tips on how to use it?

fileOut arbitrary stuff from the command line? Is it a viable option as a last resource?

## Halos and End User Apps
Is there a *canonical* way to suppress the mouse button 3 action of showing a morph's halo? I am writing an application for end users – my lawyer – and I don't want her to open inspectors or explorers.

Of course I know how to hack it, but I suppose others may have that problem, too.

Therefore everyone should use the same solution.