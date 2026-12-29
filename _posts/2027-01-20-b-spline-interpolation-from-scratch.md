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
of finite support. We'll consider the 1D case first and then later we'll see
that the extension to two and more dimensions is actually pretty simple.

### 2.1 Splines

Quoting the [Wikipedia article](https://en.wikipedia.org/wiki/Spline_(mathematics)),
a _spline_ is a function defined by piecewise polynomials. The points where the
polynomial pieces join are called _knots_, which we assume as uniformly spaced
in this article. For a spline of _degree_ $$n$$, the at least one piece has degree
$$n$$ and all others have degree $$n$$ or less. There are
[many types of splines](https://en.wikipedia.org/wiki/Spline_(mathematics)#Notes),
but in this article we're concerned only with those of degree $$n$$ that are also
have $$C^{n-1}$$ continuity everywhere, which implies that the values as well as
the first $$n-1$$ derivatives of the polynomial pieces match at the knots. That
means linear splines (degree $$1$$) are continuous but not differentiable at the
knots while cubic splines (degree $$3$$) are continuous and twice differentiable
at the knots. 

Say we want to fit a spline to a set of observed function values $$f_k$$ where
$$k \in \mathbb{Z}$$, then there's an important question that we have to answer,
which is: do we want the spline to actually go through all the data points $$f_k$$
or do we want to treat the observations as noisy and not require the spline
to actually hit $$f_k$$ and thus perform some smoothing of the observations.
For this article, we actually want the spline to pass through the observations,
which is called an [interpolating spline](https://en.wikipedia.org/wiki/Spline_interpolation#),
whereas the other case is called a [smoothing spline](https://en.wikipedia.org/wiki/Smoothing_spline).

So for a _spline_ $$\phi^{(n)}(x)$$ of degree $$n$$ that interpolates our discrete
signal $$f_k$$, we have the _interpolation condition_:

$$
\phi^{(n)}(k) = f_k, \; \forall k \in \mathbb{Z} \label{interpolation-condition} \tag{2.1},
$$

where the index $$k$$ is unbounded since we're dealing with signals of infinite
support so far. And now the real kicker. It turns out that we can write our
spline $$\phi^{(n)}$$ as a linear combination of basis functions with _finite support_,
which are called _B-Splines_ and that's what we'll look at next.

### 2.2 B-Splines

Let's first look at how B-Splines are defined and then we'll see how to make
use of them for interpolation. We'll use the same recursive definition for
_normalized B-Splines_ of degree $$n$$ that B&M use. In this article, I'll stick
to the term _degree of a B-Spline_ because the term _order_ isn't used consistently
in the literature[^bspline-order]. Start by defining the B-Spline of degree $$0$$
as the [rect function](https://en.wikipedia.org/wiki/Rectangular_function)

$$\beta^{(0)}(x) =
\left\{
\begin{eqnarray}
&1& , -\frac{1}{2} < x < \frac{1}{2} \\
&\frac{1}{2}&  , x = \pm \frac{1}{2} \\
&0& , \text{else}
\end{eqnarray}
\right. \label{bspline-0} \tag{2.2}  .$$

Then for $$n\geq 1$$, the normalized B-Spline of degree $$n$$ is given as the _convolution_:

$$\beta^{(n+1)} = \beta^{(n)} * \beta{(0)}, \label{bspline-n} \tag{2.3} $$

where "$$*$$" denotes convolution. A couple of things to note about B-Splines:

* As the name implies, they _are_ splines. Meaning they can written as
piecewise polynomials joined at uniformly spaced knots.
* They are even functions, i.e $$\beta^{(n)}(x) = \beta^{(n)}(-x) \; \forall n\geq 0$$.
* B-Splines have compact support: $$\text{supp}(\beta^{(n)}) = [-\frac{n+1}{2}, \frac{n+1}{2}]$$.
* They have $$n+2$$ uniformly spaced knots on their support.
* If $$n$$ is odd, the knots are at $$k \in \mathbb{Z} \cap \text{supp}(\beta^{(n)})$$.
* If $$n$$ is even, the knots are $$k \in (\mathbb{Z} + \frac{1}{2}) \cap \text{supp}(\beta^{(n)})$$.

As I alluded to before, the B-Splines form a basis from which we can construct
any spline. Specifically, let $$\phi^{(n)}$$ be a spline of degree $$n$$ with uniformly
spaced knots, where the knots are in $$\mathbb{Z}$$ for odd degrees and in
$$\mathbb{Z}+\frac{1}{2}$$ for even degrees, then there exist a unique set of
coefficients $$c_j$$ with $$j \in \mathbb{Z}$$ such that

$$\phi^{(n)}(x) = \sum_j c_j \beta^{(n)}(x-j) \tag{2.4} \label{spline-basis}.$$

To use B-Splines, to find a spline interpolate for a set of function values $$f_k$$,
we combine the basis expansion $$\eqref{spline-basis}$$ with the interpolation
condition $$\eqref{interpolation-condition}$$. We'll see that this best done as two
step process where we first calculate the coefficients $$c_j$$ using a so-called
_prefiltering step_. Then we'll use $$\eqref{spline-basis}$$ with the calculated
coefficients to evaluate $$\phi(x)$$ at arbitrary points, which is helped immensely
by the fact that B-Splines are compactly supported so we only need to consider a
small number of neighbors. No worries, this will all make sense soon... ish.

### 2.3 The Prefiltering Step

Okay. Time to strap in, this is going to get a little crazy, but I promise
we'll end up with an algorithm that's very easy to understand and implement
even if you don't feel 100% comfortable with all the foundational math behind it.

!! NOTE: discrete but not circular convolution

[^know]: many of which I don't know.
[^bspline-order]: B&M use it synonymously with degree while other sources, [including wikipedia](https://en.wikipedia.org/wiki/B-spline) use it to mean degree plus one. So I'll just stick with degree to keep it unambiguous.
