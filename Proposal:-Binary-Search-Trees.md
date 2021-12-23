# Proposal: Binary Search Trees

* Charles Wetherell
* 22 December 2021
* Version: 2
* Algorithm; Data structure; Performance; Prinary search tree
* Binary tree; Randomized binary search tree; Red-black tree
* Search; Sort; Insert; Delete; Balanced tree

## Introduction

I often use a *binary search tree* (**aka** *BST*) in projects. BSTs work well for searching and sorting problems because

* the algorithms are easy to code.
* the performance is logarithmic for lookups.
* there is no size limitation.

This last point is important. Hash tables are good when the size is known and/or reasonably limited. However, the hash algorithms for collisions and growing data sets are non-trivial.

I have mostly used BSTs for symbol tables and their companions and for mathematical set object classes (in other words, only one instance of each element). The set objects have been over a large domain of applications (for example, for parser construction configuration sets).

Binary trees are interesting when they have to support these operations and properties:

* Insertions — in other words, more data may appear after some operations have already been done.
* Deletions.
* Lookup.
* Very large sizes.

BSTs promise 
<img src="https://render.githubusercontent.com/render/math?math=\mathcal{O}(\log{} n)">
insertion, deletion, and lookup times. This is not remotely as good as the 
<img src="https://render.githubusercontent.com/render/math?math=\mathcal{O}(1)">
= constant time lookup time that well-constructed, sparsely populated hash tables provide. However, hash tables have problems with two things:

* Deletion.
* Arbitrarily large growth.

In particular, if the hash table becomes crowded, performance can drop to 
<img src="https://render.githubusercontent.com/render/math?math=\mathcal{O}(n)">,
much worse than the BST. There are solutions, but nothing remotely as easy to code as a naïve BST. So I generally reach for the BST unless there is some compelling reason to use a hash or some other data structure. I almost always use a BST when I do not know how the problem might scale.

It is generally pretty easy to prove that a BST implementation is correct.

Naïve BSTs also have a flaw. If the BST becomes unbalanced because of a perverse sequence of insertions and/or deletions, operation times can also rise to *O(n)*. This happens when the BST becomes long and leggy, not fat and bushy. It may well seem that real world data is not generally perverse enough to cause this problem, but that is not true for a simple reason and for a deep one.

The simple reason is that real world data is often sorted or otherwise organized. Both for insertion and deletion, ordered input can cause *straight* legs. 

The deep reason is that the nobody knows, even for simple input distributions like uniform selection over a finite set, what the distribution of tree shapes or, most importantly, tree heights, will be. In other words, even if the input is *random* so that perverse distributions are extremely unlikely, there is no guarantee that an equally *random* sequence of operations will generate a well-balanced BST. 

In effect, the naive BST can be humming along with lovely *log(n)* average time for all its operations and suddenly, performance can fall off a cliff.

The obvious solution: don't allow the tree to become unbalanced. The obvious problem: any naïve balancing technique is likely to be very expensive. Fortunately, there are slightly more complicated algorithms which still support the basic BST data structure and also keep it balanced with only a little extra tax on each operation — in fact, probably only on insertions and deletions, not on lookups.

One such scheme is *red-black trees*, described at length in *Introduction to Algorithms* [Corman *et al.*]. For the Oracle PL/SQL compiler, I implemented *randomized binary search trees* (RBST's) [Martinez and Roura] which have simpler algorithms than red-black trees and randomly amortize the balancing over the tree operations. There are some other schemes in the literature.

When I chose RBSTs, I mostly did it out of curiosity although the somewhat simpler implementation played a part as well. Also, I thought that a lot of the trees we would be using would be quite small so that paying red-black operation costs on every operation would be overkill; RBSTs may not trigger the expensive operations very often.

Even though the RBST author made arguments for why the method was superior, how could I be sure and, in particular, how could I know what was best for the particular application? Or for some other application?

## The Project

And that brings me to the project: how can the performance of these similar BST algorithms be compared?

There are some obvious questions:

* Which is better, RBST or red-black (or maybe even naïve trees)?
* What are the performance constants?
* How strongly does the performance depend on the inputs?
* What tree shapes are seen?
* Does the implementation language make a difference? Absolutely? Relatively?
* Are there other BST algorithms to consider?

I have some ideas about how to start this project. The end of it, however, is not so clear. For example, how many different input distributions should be studied? How big should the inputs and the trees be? How will the results be displayed and interpreted? And on and on.

The ACM *Journal of Experimental Algorithms* presumably is interested in questions like I have. I have never seen a comparative analysis like I am proposing that I thought was both clear and complete. Also, this project seems to have both interesting research and tutorial aspects and I always like those.

## Further Questions

This project suggests a wider scope of projects. I think of it as *Consumer Reports* for algorithms and data structures. The critical aspect of a *Consumer Report* article is that it has predetermined protocols for good experiments and analysis. The BST project would be the starting point for the development of those protocols.

The trees project also suggests work in some other areas that I think are interesting.

* Specific interesting code to replicate in several programming languages, both to understand how to represent the algorithms and the data structures and also how to evaluate the strengths and weaknesses of the languages.

* A standardized coding/code development technique to make the programs created as clear as possible. In effect, a general style book in the sense that copy editors create a style book for the *New Yorker* or the *New York Times* or for *Cambridge University Press*.

* Investigation of documentation techniques, particularly for newly created code. This leads to methods of literate programming. 

# Comments

Initial comments on the binary search tree proposal (original posted on the Discord proposals channel)

## Eugene 2 Dec 2021

The Trees project may necessarily induce a project on generating non-trivial test data sets of different distributions and shapes. Do we need to consider time factor (input rate, inter-arrival time distributions as studied by queuing theory, etc.)?

## Charles 2 Dec 2021

I would want to isolate the data structure/algorithm research from the underlying system support. So data set generation is important. A data set here would be a distribution of inputs and associated operations, as in 

* `insert 1, insert 7, lookup 1, delete 1, insert 1, insert 5, lookup 3` (yes, not in yet, failing lookups are part of the processe), ...

I would also like to isolate away underlying performance of things like storage allocation, system input and output, caching, threads, ... Treat the tests as if they were being done on an imaginary machine with infinite registers, single-cycle instructions, infinite memory, and so on. Even the key comparison time should be isolated away — although not the key comparison count.

What you are suggesting about "real world" issues is also interesting but less general. Also, harder to do. So baby (or maybe, toddler) steps first.

## Eugene 2 Dec 2021

Understood. My point was still (hopefully) within 'pure' CS realm. As the proposal stated, the eventual transient tree shapes (and consequent efficiency of re-balancing) would to some extent be a function of input data shape. So it may still be worth some thought, I think. The least, these 'data set programs' should be auto-generated using some simple [randomizing] logic over (OpCode x Value) set. The ideal goal of efficient test data generation would be finding 'worst case' tree shapes.

## Charles 2 Dec 2021

Ah: That's exactly right. I was confused by "time factor (input rate, inter-arrival time distributions as studied by queuing theory, etc.)" because the input sequence involves only ordinal time, not cardinal time (fancy words for saying "comes from a vector", not "at random moments on a time clock").  You are exactly right about tree shapes and the (sub-)research into what input distribution generates what output distribution is interesting as is the amount of work necessary put explicitly into the rebalancing exercises. And RBSTs have another tweak. They have a knob to turn to control the rebalancing rate. Another bit of sub-resesarch.
