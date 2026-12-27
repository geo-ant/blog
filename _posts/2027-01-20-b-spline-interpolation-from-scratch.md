---
layout: post
tags: math numerics least-squares
date: 2027-01-20
last_updated:
title: "B-Spline Interpolation from Scratch"
# Make sure image is correct!
og_image:
# Make sure comments are enabled!
comments_id: 
math: true
---

This article explains most of what I learned while writing my
[`splinterpol`](https://crates.io/crates/splinterpol) library for B-Spline
interpolation. We'll go over the math as well as implementation details. None
of this is novel, but it might still be worth your while if you're coming to
B-Splines (like I did) with zero background knowledge and you're interested
in some implementation details.

## 1 Foreword and References

[This paper](https://www.ipol.im/pub/art/2018/221/) by Briand and Monasse helped
helped me understand B-Spline interpolation. This post will strive to make this
paper even more digestible than the authors already do (and they do a great job
of this) and will pepper in some details that might be interesting to people
implementing this or similar techniques. But if you feel like stopping to read
this article and just go ahead and read the paper, I'd still feel I'd done a good
job because (like I said) the paper is excellent and the references in it are
also well worth checking out. I'll refer to this paper (and its authors) simply
as **B&M** in this article.

There are many things to know about splines[^know] but I'll keep this article focussed
on the topic of implementing a spline interpolator using B-Splines with the
recursive filtering technique developed by [Michael Unser](https://ieeexplore.ieee.org/abstract/document/799930/references#references)
and presented in B&M.

## 2 Interpolating Discrete Signals with Infinite Support

This section is concerned with B-spline interpolation of discrete signals (which
is what we want) that have _infinite_ support, meaning they have infinitely many
samples (which isn't what we want at all). In later sections we we'll see
how to wrangle the things we've learned such that we can work with signals
of finite support.

### 2.1 

!!TODO knots are the points at which the piecewise polynomials join, see wikipedia.



[^know]: many of which I don't know.
