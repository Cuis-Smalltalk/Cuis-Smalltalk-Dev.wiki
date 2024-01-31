Here the body of the article for Cuis Wikipedia entry. We collect the sources elsewhere (up) to make it easier for people to add sources independently of this content.

***

# Introduction
Cuis began as a project to reduce the size of the Squeak 3.7 development image to make the IDE more comprehensible[1]. Complexity puts a limit to the level of understanding of the system a person might reach, and therefore limits the things that can be done with it. Reduction of complexity is an ideal which was enshrined in Design Principles Behind Smalltalk [2].

The invocation to reduce complexity has led to a continual pruning of code in the base development image even as more features are added. This pervasive influence has led over time to a significant divergence from siblings Squeak and Pharo, a measure of which is the number of classes in the base development image.

The number of classes is obtained by evaluating Smalltalk allClasses size in a code workspace. 