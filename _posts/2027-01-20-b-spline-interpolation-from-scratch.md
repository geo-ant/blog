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
B-Splines (like I did) with essentially zero specialized background knowledge.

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
in this article. For a spline of _degree_ $$n$$, at least one piece has degree
$$n$$ and all others have degree $$n$$ or less. There are
[many types of splines](https://en.wikipedia.org/wiki/Spline_(mathematics)#Notes),
but in this article we're concerned only with those of degree $$n$$ that are also
have $$C^{n-1}$$ [differentiability class](https://en.wikipedia.org/wiki/Smoothness).
That implies that the values as well as the first $$n-1$$ derivatives of the
polynomial pieces match at the knots. For example, linear splines (degree $$1$$)
are continuous but not differentiable at the knots while cubic splines (degree $$3$$)
are continuous and twice differentiable at the knots.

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
support so far. And now the real kicker. It turns out, that we can write our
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

Plugging
$$\eqref{spline-basis}$$ into $$\eqref{interpolation-condition}$$ gives us

$$\phi^{(n)}(k) = \sum_{j\in\mathbb{Z}} c_j \beta^{(n)}(k-i) = f_k, \; \forall k \in \mathbb{Z}\tag{2.5}\label{interp-condition-bspline}.$$

Just for notational convenience, we define $$\boldsymbol{b}^{(n)} \in \mathbb{R}^\mathbb{Z}$$
by its elements[^bRZ] $$b_j^{(n)} = \beta^{(n)}(j)$$. If we also define
$$\boldsymbol{c}, \boldsymbol{f} \in \mathbb{R}^\mathbb{Z}$$
by the elements $$c_j$$ and $$f_k$$ respectively we can see that
$$\eqref{interp-condition-bspline}$$ is just a convolution equation:

$$\boldsymbol{c} * \boldsymbol{b}^{(n)} = \boldsymbol{f} \tag{2.6} \label{bspline-conv},$$

where "$$*$$" is the discrete convolution[^discrete-conv]. And now it's time to
strap in, since it's going to get a bit technical, but I promise
we'll end up with an algorithm that's very easy to understand and implement
even if you don't feel 100% comfortable with all the math behind it. I won't dive
into _every_ detail that the B&M paper does, but enough to build the resulting
algorithm step by step. First, we'll define the [Z-transform](https://en.wikipedia.org/wiki/Z-transform)
of a discrete signal $$\boldsymbol{y} \in \mathbb{R}^\mathbb{Z}$$:

$$\mathcal{Z}[\boldsymbol{y}](z) = \sum_{j\in \mathbb{Z}} y_j z^{-j}, \; z \in \mathbb{C}.\label{z-transform-def}\tag{2.7}$$

Under certain conditions[^z-transform], which hold for the cases presented in
this article, the Z-transform of a signal is invertible. We'll denote

$$B^{(n)} := \mathcal{Z}[\boldsymbol{b}^{(n)}] \tag{2.8} \label{Bn}.$$

The Z-transform also
has a very handy _convolution property_, which is

$$\mathcal{Z}[\boldsymbol{u}*\boldsymbol{v}] = \mathcal{Z}[\boldsymbol{u}] \mathcal{Z}[\boldsymbol{v}], \; \boldsymbol{u},\boldsymbol{v} \in \mathbb{R}^\mathbb{Z}. \label{z-transform-conv}\tag{2.9}$$

Before we dive into the next part, let me explain what's going to happen from
a bird's eye view. Our goal is to solve the convolution equation $$\eqref{interp-condition-bspline}$$
for the coefficients $$\boldsymbol{c}$$. It turns out[^z-inverse], that there is
an inverse operator $$(\boldsymbol{b}^{(n)})^{-1}$$ _with respect to convolution_
such that

$$\boldsymbol{c} = (\boldsymbol{b}^{(n)})^{-1} * f \tag{2.10} \label{inverse-conv}.$$

Due to the convolution property of the Z-transform, we know that
$$\mathcal{Z}[(\boldsymbol{b}^{(n)})^{-1}](z)=1/B^{(n)}(z)$$. Then, we'll find an
expression "$$\dots$$" such that $$\mathcal{Z}[\dots](z) = 1/B^{(n)}(z)$$ and
due to the invertibility of the Z-transform we know that the desired inverse
convolution operator $$(\boldsymbol{b}^{(n)})^{-1}$$ can be written as that
expression "$$\dots$$" we will have found. With that in mind, let's dive in.
We already know that each B-Spline $$\beta^{(n)}$$ is even and compactly supported
in $$[-\frac{n+1}{2},\frac{n+1}{2}]$$. Let's denote

$$\widetilde{n} = \left\lfloor \frac{n}{2} \right\rfloor \tag{2.11} \label{nwidetilde}.$$

Using $$\eqref{z-transform-def}$$ and doing some simple rearrangements, we can
see that

$$B^{(n)}(z) = b_0^{(n)} + \sum_{j=1}^{\widetilde{n}} b_j^{(n)}(z^j+z^{-j})\tag{2.12}\label{bn-expr}.$$

Since $$z^{-\widetilde{n}}$$ is the term with the "most negative" exponent, we can see
that $$z^{\widetilde{n}} B^{(n)}(z)$$ is just a bog-standard polynomial in $$z$$
with degree $$2 \widetilde{n}$$. From $$\eqref{Bn-expr}$$ follows that
$$B^{(n)}(z) = B^{(n)}(z^{-1})$$ for $$z\neq 0$$, so in particular for every root $$z_j$$ of
the polynomial, its inverse $$z_j^{-1}$$ is also a root. It can be shown, that
the set of roots $$R^{(n)}$$ of the polynomial $$z^\widetilde{n} B^{(n)}(z)$$
can be written as:

$$R^{(n)} = \bigcup_{j=1}^\widetilde{n} \{z_j, z_j^{-1}\}, \text{with} -1 < z_1 < \dots < z_\widetilde{n} < 0. \tag{2.13}\label{roots}$$

Note that all the roots of the polynomial are in $$(0,1)$$. Since we know the
poles of $$z^\widetilde{n}B^{(n)}(z)$$, we can write[^bn-factor] for $$z\neq 0$$:

$$B^{(n)}(z) = b^{(n)}_\widetilde{n} z^{-\widetilde{n}} \prod_{j=1}^{\widetilde{n}} (z-z_j)(z-z_j^{-1})  \tag{2.14} \label{bn-poly},$$

which we can rewrite for $$z \notin R^{(n)}$$ and $$z\neq 0$$ into

$$\begin{eqnarray}
\frac{1}{B^{(n)}(z)} &=& \gamma^{(n)} z^\widetilde{n} \prod_{j=1}^\widetilde{n} \frac{1}{(z-z_j)(z-z_j^{-1})} \\
 &=& \gamma^{(n)} \prod_{j=1}^\widetilde{n} \frac{z}{(z-z_j)(z-z_j^{-1})} \\
 &=& \gamma^{(n)} \prod_{j=1}^\widetilde{n} \frac{z}{(z-z_j) (-z_j^{-1}) (1-z z_j))} \\
 &=& \gamma^{(n)} \prod_{j=1}^\widetilde{n} \frac{z}{(z-z_j) (-z_j^{-1}) (1-z z_j))} \\
 &=& \gamma^{(n)} \prod_{j=1}^\widetilde{n} \frac{1}{-z_j^{-1} z^{-1}(z-z_j)  (1-z z_j))} \\
 &=& \gamma^{(n)} \prod_{j=1}^\widetilde{n} \frac{-z_j}{(1-z_j z^{-1})  (1- z_j z ))} \\
 &=& \gamma^{(n)} \prod_{j=1}^\widetilde{n} H(z;z_j) \tag{2.15} \label{bn-prodh},\\
\end{eqnarray}$$

with

$$\begin{eqnarray}
\gamma^{(n)} &:=& \frac{1}{b^{(n)}_\widetilde{n}} \tag{2.16} \label{gamma-n} \\
H(z;\alpha) &:=& \frac{-\alpha}{(1-\alpha z^{-1})(1-\alpha z)} \tag{2.17} \label{H-def}
\end{eqnarray}$$

The reason we rearranged the expression for $$1/B^{(n)}(z)$$ to produce $$\eqref{bn-prodh}$$
is that it allows us to rewrite $$H(z;\alpha)$$ in such a way that we can express
the inverse convolution operator $$(b^{(n)})^{-1}$$ in the signal domain in terms
of elementary filters. This will all make sense in a moment. For now, let's produce
two discrete signals $$\boldsymbol{l}^{(\alpha)}, \boldsymbol{k}^{(\alpha)} \in \mathbb{R}^\mathbb{Z}$$
out of thin air. Those will prove very useful in a moment. They are defined
element-wise as:

$$\begin{eqnarray}
k^{(\alpha)}_j &:=&
\left\{
\begin{array}{ll}
0, & j < 0 \\
\alpha^j & j \geq 0
\end{array}
\right. \tag{2.18} \label{k-filter} \\[0.76em]
l^{(\alpha)}_j &:=&
\left\{
\begin{array}{ll}
\alpha^{-j}, & j \leq 0 \\
0, & j > 0
\end{array}
\right. \tag{2.19} \label{l-filter}
\end{eqnarray}$$

In signal-processing lingo, $$\boldsymbol{k}^{(\alpha)}$$ is a [causal filter](https://en.wikipedia.org/wiki/Causal_filter)
and $$\boldsymbol{l}^{(\alpha)}$$ is an anti-causal filter.



!! NOTE: discrete but not circular convolution

[^know]: many of which I don't know.
[^bspline-order]: B&M use it synonymously with degree while other sources, [including wikipedia](https://en.wikipedia.org/wiki/B-spline) use it to mean degree plus one. So I'll just stick with degree to keep it unambiguous.
[^bRZ]: Think $$\boldsymbol{b}^{(n)}$$ as an infinite vector with whole number indices from negative infinity to infinity.
[^discrete-conv]: It's not the _circular_ discrete convolution, like we often encounter with in the context of discrete Fourier transforms. Right now, we're still dealing with signals of infinite support.
[^z-transform]: See the B&M paper sections 2.2.1 and 2.2.2.
[^z-inverse]: Again, see B&M sections 2.2.1 and 2.2.2.
[^bn-factor]: If you're wondering where the factor $$b^{(n)}_\widetilde{n}$$ comes from: realize that it is the coefficient for the term $$z^\widetilde{n}$$ in $$\eqref{bn-expr}$$, so it must also be the coefficient for it in $$\eqref{bn-poly}$$.
