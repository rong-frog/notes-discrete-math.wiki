## Symbols

A = {x, y}: Set A contains elements x and y.

A = {} = ∅: Set is an empty set.

x ∈ A: Object x is an element of set A.

x ∈ A: Object x is an element of set A.

x ∉ A: Object x is not an element of set A.

A  = {x ∈ **N** | x is odd}: Set A is a set of all natural numbers that are odd.

|A|: cardinality of set A or the number of elements contained in set A.

A ⊆ B: Set A is a subset of set B.

## Set

A set is an unordered collection of objects, called elements of members of the set.

A set is a well-defined collections of any kind of objects.

A set is an unordered collection of unique or distinct objects.

{a, w} = {w, a} = {a, a, w}

## Sets of numbers

Set of natural numbers, **N** = {1, 2, 3, ...}

Set of integers, **Z** ={..., -2, -1, 0, 1, 2, ...}

Set of positive integers, **Z-superscript-+**

Set of rational numbers, **Q** = {p/q | p ∈ **Z** and q ∈ **Z** and q ≠ 0}

Set of real numbers, **R**

N ⊆ Z ⊆ Q ⊆ R

Set of complex numbers, **C**
## Axiom of extensionality

A set is determined by what its elements are, not the order in which they might be listed, or the fact that some elements might be listed more than once.

Two sets are equal if and only if they have the same elements. Therefore, if A and B are sets, then A and B are equal if and only if ∀x(x ∈ A ↔ x ∈ B). We write A= B if A and B are equal sets. The sets {1, 3, 5} and {3, 5, 1} are equal, because they have the same elements. Note that the order in which the elements of a set are listed does not matter. Note also that it does not matter if an element of a set is listed more than once, so {1, 3, 3, 3, 5, 5, 5, 5} is the same as the set {1, 3, 5} because they have the same elements.
## Set Representation

There are three ways to represent a set.
- Description method
- Listing method (just list all elements in the set)
- Set-builder notation (rules of inclusion)

Set of things in my bag
- Description method
	- Bag = set of everything in my bag.
- Listing method
	- Bag = {pen, book, laptop, ...}
- Set-builder notation
	- Bag = {x | x is in my bag}
	- Bag is a set of items such that each item is in my bag.
## Set-builder notation

{x | x = y} means the set ({}) of "x"s such that (|) the "x"s have the value of "y".

{x ∈ A | x > 0} means the set within set A such that the values are positive.

{x ∈ A | x < 0} means the set within set of real numbers such that the values are negative.

## Types of sets

Universal set (U) contains everything.

Empty or null set (∅ or {}) is a set with no elements. It contains nothing.

Singleton set contains only 1 element.

Finite set contains a finite number of elements. {1, 2, 3}

Infinite set contains an infinite number of elements. {1, 2, 3, ...}

Subset (⊆) is a set that contains part of another set.
## Cardinality of set

if A = {}, then n(A) = |A| = 0.

if A = {1, 2, 3}, then n(A) = |A| = 3.

if A = {1, 1, 1}, then n(A) = |A| = 1. Count only distinct elements.

Let S be a set. If there are exactly n distinct elements in S where n is a nonnegative integer, we say that S is a _finite set_ and that n is the _cardinality_ of S. The cardinality of S is denoted by |S|.
## Equivalent set

if A = {1, 2, 3}
if B = {a, b, c, c, c, c}
n(A) = 3
n(B) = 3
Since n(A) is equal to n(B), sets A and B are equivalent. A ~ B
However, they are not equal.
## Subsets

A ⊆ B means A is a subset of B. If A and B are sets, then A is a subset of B, if and only if every element of A is also an element of B.

A is a subset of B if and only if every element of A is also an element of B.

If A ⊆ B, then the following must be true:
- If x ∈ A, then x ∈ B (for all values of x).
- If x is an element of A, then x must be an element of B.

A = {1, 2, 3}
B = {1, 2, 3}
A ⊆ B, B ⊆ A, A ⊆ A, B ⊆ B

Any set is a subset of itself. S ⊆ S.

An empty set is a subset of any set. ∅ ⊆ S.

An empty set is a subset of an empty set. ∅ ⊆ ∅.

However, this is not a proper subset because there is no element in B that does not exist in A.

A = {}
B = {1, 2, 3}
A ⊂ B (Is this a proper subset?)

A = {1}
B = {1, 2, 3}
A ⊂ B
This is a proper subset because there is at least one element in B that does not exist in A.

## Power Set

Power set of A, or P(A), is the set of all possible sub sets of A.

Given a set S, the power set of S, or P(S), is the set containing all the subsets of S.

If A has n elements, then P(A) will have 2^n sets.

Given a set S, the cardinality of the power set of S, |P(S)| = 2^(|S|).

For example, if S = {1, 2, 3}, then P(S) contains the following elements.
- ∅
- {1}
- {2}
- {3}
- {1, 2}
- {1, 3}
- {2, 3}
- {1, 2, 3}

∅ is an element of any power set. But it is also a subset of any power set.

P(∅) = {∅} = a set containing an empty set.

P(P(∅)) = {∅, {∅}}
## Order n-Tuples

{1, 2} == {2, 1} set
But (1, 2) != (2, 1) order pairs
(1, 2) = (1, 2)

## Cartesian Product

Given sets A and B, the cartesian product of A and B, denoted by A x B ("A cross B"), is the set of all ordered pairs (a, b) such that a is an element of A and b is an element of B.

A x B = {(a, b) | a ∈ A and b ∈ B}

For example, if A = {1, 2} and B = {c, d}, ...
A x B = {
(1, a), (1, b),
(2, a), (2, b)
}

if A = {1, 2}, B = {x, y}, C = {88, 99}, then
A x B x C = {
(1, x, 88), (1, x, 99)
(1, y, 88), (1, y, 99)
(2, x, 88), (2, x, 99)
(2, y, 88), (2, y, 99)
}

Since A x B = {(1, x), (1, y), (2, x), (2, y)}, ...

(A x B) x C = {
((1, x), 88), ((1, x), 99)
((1, y), 88), ((1, y), 99)
((2, x), 88), ((2, x), 99)
((2, y), 88), ((2, y), 99)
}

Hence, A x B xC != (A x B) x C

## Cartesian Plane

## Venn Diagrams

## Membership Tables

https://cglab.ca/~discmath/sets-membershiptables.html 
## Set Operations (Union & Intersection)

Union (∪)
- Given two sets A and B, the union of A and B (A ∪ B) contains all the elements that are in either A or B.
- A ∪ B = {x | x ∈ A or x ∈ B} 

If A = {1, 2} and B {1, 3}, then...
A ∪ B = {1, 2, 3}
It can also be written as {1, 1, 2, 3} or {3, 1, 2}, but it doesn't matter due to set equality.

Intersection (∩)
- Given two sets A and B, the intersection of A and B (A ∩ B) contains all the elements that are in both A and B.
- A ∩ B = {x | x ∈ A and x ∈ B} 

## Properties of Union & Intersection

Commutative law
A ∪ B = B ∪ A
A ∩ B = B ∩ A 

Associative law:
(A ∪ B) ∪ C = A ∪ (B ∪ C)
(A ∩ B) ∩ C = A ∩ (B ∩ C)

Distributive law:
A ∪ (B ∩ C) = (A ∪ B) ∩ (A ∪ C)
A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C)

What is the name of this law?
A ∪ {} = A
A ∩ {} = {}

What is the name of this law?
A ∪ U = U

Idempotent law:
A ∪ A = A
A ∩ A = A

## Set Operations (Difference & Complement)

Difference (-)
- A - B is the set that is in A but not in B.
- Given two sets A and B, the set difference of (A - B) contains the elements that are in A, but not in B.
- A - B = {x | x ∈ A and x ∉ B} 
- A - B can be denoted by A\B.
- For example:
	- If A = {1, 2, 3, 4}, B = {4, 5, 6}, C = {6, 7, 10}
	- A - B = {1, 2, 3}
	- (A - B) - C = {1, 2, 3} - {6, 7, 10} = {1, 2, 3}

Symmetric difference (⊕)
- Given two sets A and B, the symmetric difference (A ⊕ B) contains the elements that are either in A or in B, but not in both A and B.
- A ⊕ B = {x | (x ∈ A or x ∈ B) and x ∉ (A ∩ B)}
- A ⊕ B = {x | x ∈ (A ∪ B) and x ∉ (A ∩ B)}
- A ⊕ B = (A ∪ B) - (A ∩ B)

Complement:
A-superscript-c is all the elements in the universe but not in A.
A-superscript-c = U - A

A-superscript-c can be denoted by A'.

if U = {1, 2, 3, 4} and A = {1, 4}, then...
A-superscript-c = {2, 3}

if A = (-1, 0], then...
A-superscript-c = {x ∈ R | x <= -1 and x > 0}

## Properties of Difference & Complement

A ∪ A' = U
(A')' = A
U' = {}, {}' = U
A - B = A ∩ B'

## De Morgan's Law

(A ∪ B)' = A' ∩ B'
(A ∩ B)' = A' ∪ B'

## Partition of Set

Disjointed sets: 
Two sets are disjointed if they have no element in common.
A ∩ B = {}

Mutually disjointed sets: 
A, B, C, D, ... are mutually disjointed if and only if no two sets have any element in common.

Partition of sets:
A finite or infinite collection of non-empty sets is a partition of a set (A) if and only if:
1) A is the union of all of the sets.
2) All sets are mutually disjointed.
