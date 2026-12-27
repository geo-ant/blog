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

This article explains most of what I learned during writing my
[`splinterpol`](https://crates.io/crates/splinterpol) library for B-Spline
interpolation. We'll go over the math as well as implementation details. None
of this is novel, but it might still be worth your while if you're coming to
B-Splines (like I did) with zero background knowledge and you're interested
in some implementation details.


