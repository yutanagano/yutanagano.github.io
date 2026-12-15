+++
title = 'Why should the Taylor series work?'
date = 2026-12-15T02:06:48Z
draft = false
keywords = ["back to basics", "analysis"]
+++

The [Taylor series](https://en.wikipedia.org/wiki/Taylor_series) (or sometimes
Taylor expansion) provides a general way of expressing a function $f(x)$ about
the point $x=a$ as a [power series](https://en.wikipedia.org/wiki/Power_series)
in $(x-a)$. The infinite series can also be truncated as a Taylor _polynomial_,
which can be a useful way of approximating the original function.

The Taylor series can be applied to functions that are continuous and
infinitely differentiable within the $x$ range of interest. While we show
examples for univariate functions $f$ of $x$, there are versions of Taylor's
theorem that are valid for functions of complex variables, as well as
multivariate functions -- however this remains outside the scope of this blog
post.

The Taylor series is a useful mathematical tool that pops up across many areas
of applied mathematics and physics. However, I recently realised that I wasn't
able to explain why the series should take the form that it does. In this blog
post, I attempt to put into my own words two different ways to understand the
Taylor series. The content is based on the lovely book [Mathematical Methods
for Physics and
Engineering](https://www.cambridge.org/highereducation/books/mathematical-methods-for-physics-and-engineering/FC466374D5B94E86D969100070CA6483#overview).

## So what is the Taylor series?

Before we get to building intuition, let's start with simply describing what
the Taylor series is. The Taylor series of $f(x)$ about the point $x=a$ is:

$$
\sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!} (x-a)^n \tag{1}
$$

Here $f^{(n)}$ represents the nth derivative of $f$ with respect to $x$. For
most common functions, the sum of this infinite series is equal to the function
in some neighbourhood of $x=a$ (see the aside below). The Taylor series
expanded about $x=0$ has a special name and is called the
[Maclaurin series](https://en.wikipedia.org/wiki/Maclaurin_series).

> ### Aside: When does the series equal the underlying function?
>
> In many cases, the infinite Taylor series of a function _is_ identically
> that function (e.g. for $f(x) = e^x$). The
> conditions for this to be true are:
>
> 1. The function is infinitely differentiable
> 2. The remainder tends to zero as $n$ tends to infinity
>
> Now what is the remainder? It can be thought of as the difference, or error,
> between the function itself and the Taylor polynomial containing the first
> $n+1$ terms (i.e. the $n$-th order Taylor polynomial).
> [Taylor's theorem](https://en.wikipedia.org/wiki/Taylor%27s_theorem)
> proves that the remainder is on the order of the next term in the series, and
> it is given by:
>
> $$ R_{n+1}(x) = \frac{f^{(n+1)}(\xi)}{(n+1)!} (x-a)^{n+1}, \space \xi \text{ between } a \text{ and } x $$
>
> Note that the remainder may tend to zero only within a finite part of the
> domain. In this case, the Taylor series represents the underlying function only
> inside that interval.

## Building intuition of the Taylor series...

While it's nice to know _what_ the Taylor series is, taking the definition at
face value doesn't allow us to deepen our understanding of _why_ this infinite
series should evaluate to anything similar to the original function. For that,
perhaps the two intuitions below can help.

### ...as a recursive approximation of a function

Let's start with the idea that the goal is to approximate a function $f$ in the
neighbourhood of $x=a$. So, we can imagine a situation where we start at $x=a$,
and then we can add some small step $\delta$ to $x$ so that we are travelling
away from $a$ but not too far. According to the
[fundamental theorem of calculus](https://en.wikipedia.org/wiki/Fundamental_theorem_of_calculus),
integration is the inverse operation of differentiation, so:

$$
\int_{a}^{a+\delta}{f'(x) dx} = f(a+\delta) - f(a) \tag{2}
$$

Therefore, we can express the value of $f$ at $x=a+\delta$ in terms of $f(a)$
and an integral as:

$$
f(a+\delta) = f(a) + \int_{a}^{a+\delta}{f'(x) dx} \tag{3}
$$

Now, as long as $\delta$ is small enough, it is reasonable to approximate
$f'(x)$ inside the integral as simply $f'(a)$, which is a constant. This
approximation allows us to say:

$$
f(a+\delta) \approx f(a) + \delta f'(a) \tag{4}
$$

Because $a$ is a constant that we set, this function is really a function of
the variable $\delta$. We can re-express the function in terms of $x=a+\delta$
to get:

$$
f(x) \approx f(a) + (x-a) f'(a) \tag{5}
$$

With this procedure, we get a first approximation of $f$, which you may notice
already is a Taylor polynomial of degree one. Now, we can repeat the above
procedure with $f'$ instead of $f$ to get the analogous approximation of $f'$:

$$
f'(x) \approx f'(a) + (x-a) f''(a) \tag{6}
$$

What happens if we use this approximation inside of the original integral in
equation 3? If we temporarily put it back in terms of $a$ and $\delta$ again,
then we get:

$$
\begin{aligned}
    f(a+\delta)
    &\approx f(a) + \int_{a}^{a+\delta}{\left[f'(a) + (x-a) f''(a)\right] dx}\\
    &\approx f(a) + \delta f'(a) + \frac{\delta^2}{2}  f''(a)
\end{aligned} \tag{7}
$$

Or, in terms of x:

$$
f(x) \approx f(a) + f'(a) (x-a) + \frac{f''(a)}{2} (x-a)^2 \tag{8}
$$

This is our second approximation, which now is a Taylor polynomial of degree
two. Repeating the steps before, we can use this second approximation of $f'$
inside the original integral, which would give us- you guessed it- the Taylor
polynomial of degree three. If one were to repeat this process to infinity, one
would get the Taylor series of $f$. This should give you some idea of why the
Taylor series works as an expression that converges to $f$ itself, at least
around the point $x=a$.

### ...as the unique polynomial with matching derivatives

Another useful intuition as to why it makes sense for the Taylor series to be
in the particular form that it is, is to think about what happens to the series
as you take derivatives of it with respect to $x$, at $x=a$. For ease of
notation, let's write $T_a(f, x)$ to mean the Taylor series of some function
$f$ around the point $x=a$:

$$
T_a(f, x) = f(a) + f'(a) (x-a) + \frac{f''(a)}{2!} (x-a)^2 + \frac{f'''(a)}{3!} (x-a)^3 + ... \tag{9}
$$

First, let's see what happens when we evaluate the Taylor series at $x=a$,
which we would write in our notation as $T_a(f, a)$. Well, all terms except the
first one have the term $(x-a)$ inside it, which evaluates to zero here. So,
all that we are left with is $f(a)$. That is:

$$
T_a(f,a) = f(a) \tag{10}
$$

This makes sense- after all, if the series is supposed to approach the function
around $x=a$, then making sure that it has the same value at $x=a$ is a good
place to start.

Okay, what about the first derivative of $T_a(f, x)$?

$$
\frac{d}{dx} T_a(f, x) = 0 + f'(a) + f''(a) (x-a) + \frac{f'''(a)}{2!} (x-a)^2 + \frac{f^{(4)}(a)}{3!} (x-a)^3 + ... \tag{11}
$$

Do you notice anything? $\frac{d}{dx} T_a(f,x)$ looks suspiciously similar to
$T_a(f,x)$. The first (effective) term of the series is now $f'(a)$ instead of
$f(a)$. The second term is $f''(a) (x-a)$ instead of $f'(a) (x-a)$. In general,
wherever there used to be a $f^{(n)}(a)$, it is now replaced by $f^{(n+1)}(a)$.
In other words, $\frac{d}{dx} T_a(f,x) = T_a(f', x)$. By simply repeating the
procedure one can see that in general,

$$
\frac{d^n}{dx^n} T_a(f, x) = T_a\left(\frac{d^n}{dx^n} f, x\right) \tag{12}
$$

If we combine this insight with what we saw earlier, namely that $T_a(f,a) =
f(a)$, then we arrive at the conclusion that:

$$
\frac{d^n}{dx^n} T_a(f, a) = \frac{d^n}{dx^n} f(a) \tag{13}
$$

Put into words, the $n$-th order Taylor polynomial is the unique polynomial of
degree $\leq n$ whose derivatives at $a$ up to order $n$ are equal to those of
$f$. And, if you continue the polynomial ad infinitum, you get the Taylor
series.
