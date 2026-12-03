# Problem 11. A Parameter and the Number of Extrema

## Question

Consider the family of functions

$$
f_a(x)=x^3-3ax,\qquad a\in\mathbb{R}.
$$

For each of the cases $a>0$, $a=0$, and $a<0$, determine the number and character of all critical points of $f_a$. State how many local extrema the function has in each case.

## Solution

Differentiating gives

$$
f_a'(x)=3x^2-3a=3(x^2-a).
$$

The derivative exists for every real $x$, so the critical numbers satisfy

$$
x^2=a.
$$

### 1. Case $a>0$

There are two critical numbers, $x=-\sqrt{a}$ and $x=\sqrt{a}$. The derivative is positive when $|x|>\sqrt{a}$ and negative when $|x|<\sqrt{a}$.

| Interval | Sign of $f_a'(x)$ | Behavior of $f_a$ |
| --- | --- | --- |
| $(-\infty,-\sqrt{a})$ | $+$ | Increasing |
| $(-\sqrt{a},\sqrt{a})$ | $-$ | Decreasing |
| $(\sqrt{a},\infty)$ | $+$ | Increasing |

At $x=-\sqrt{a}$, the derivative changes from positive to negative, so there is a local maximum. At $x=\sqrt{a}$, it changes from negative to positive, so there is a local minimum.

At either critical number, $x^2=a$, so

$$
f_a(x)=x(x^2-3a)=-2ax.
$$

Therefore:

- Local maximum at $\left(-\sqrt{a},\,2a^{3/2}\right)$.
- Local minimum at $\left(\sqrt{a},\,-2a^{3/2}\right)$.

Thus, when $a>0$, there are two critical points: one local maximum and one local minimum.

### 2. Case $a=0$

Here, $f_0(x)=x^3$ and $f_0'(x)=3x^2$. The only critical number is $x=0$. The derivative is positive on both sides of $0$, so the function increases through that point and has no local extremum there.

The second derivative is $f_0''(x)=6x$, which changes sign at $x=0$. Since $f_0'(0)=0$ and $f_0(0)=0$, the origin is a **stationary inflection point**.

Thus, when $a=0$, there is one critical point, a stationary inflection point, and no local extrema.

### 3. Case $a<0$

Since $x^2-a=x^2+|a|>0$ for every real $x$, the derivative is strictly positive everywhere. The equation $x^2=a$ has no real solutions, so there are no critical points. The function is strictly increasing on $\mathbb{R}$ and has no local extrema.
