# Multiplying Complex Numbers in Trigonometric Form

Let two complex numbers be written in trigonometric form:

```math
z_1 = |z_1|(\cos(\theta_1) + i\sin(\theta_1)), \qquad z_2 = |z_2|(\cos(\theta_2) + i\sin(\theta_2))
```

We want to prove that

```math
z_1z_2 = |z_1||z_2|(\cos(\theta_1 + \theta_2) + i\sin(\theta_1 + \theta_2))
```

In words: **to multiply two complex numbers, we multiply their moduli and add their arguments**.

## Expanding the Product

Multiplying term by term, and using $i^{2} = -1$ in the product $i\sin(\theta_1) \cdot i\sin(\theta_2)$, we get

```math
z_1z_2 = |z_1|(\cos(\theta_1) + i\sin(\theta_1)) \cdot |z_2|(\cos(\theta_2) + i\sin(\theta_2)) =
```

```math
= |z_1||z_2|(\cos(\theta_1)\cos(\theta_2) + i\cos(\theta_1)\sin(\theta_2) + i\sin(\theta_1)\cos(\theta_2) - \sin(\theta_1)\sin(\theta_2)) =
```

```math
= |z_1||z_2|(\cos(\theta_1)\cos(\theta_2) - \sin(\theta_1)\sin(\theta_2) + i(\cos(\theta_1)\sin(\theta_2) + \sin(\theta_1)\cos(\theta_2)))
```

The real part, $\cos(\theta_1)\cos(\theta_2) - \sin(\theta_1)\sin(\theta_2)$, and the imaginary part, $\cos(\theta_1)\sin(\theta_2) + \sin(\theta_1)\cos(\theta_2)$, are exactly the right-hand sides of the **angle addition formulas**. Proving these formulas is the core of the whole argument, and it requires one preliminary result: the Pythagorean identity.

## The Pythagorean Identity

### Statement

For any angle $\theta$,

```math
\cos^{2}(\theta) + \sin^{2}(\theta) = 1
```

### Proof

Let $ABC$ be a right triangle with hypotenuse $\overline{AB}$ and right angle $A\hat{C}B$.

<p align="center">
  <img src="ABC.jpg" alt="Right triangle ABC with the right angle at C">
</p>

The only subtle point is to understand that

```math
\sin(B\hat{A}C) = \frac{\overline{BC}}{\overline{AB}}
```

and not just $\overline{BC}$. This may look strange at first, because we are used to picturing sine and cosine on a circle of radius $1$. There the hypotenuse is a radius, so $\overline{AB} = 1$ and

```math
\sin(B\hat{A}C) = \frac{\overline{BC}}{1} = \overline{BC}
```

In general, however, sine and cosine are **ratios between lengths**, so they do not depend on the size of the triangle, only on its angles. For example, $\sin(B\hat{A}C)$ could equal $1$ only if $\overline{BC} = \overline{AB}$, which happens only in the limiting case $B\hat{A}C = 90^{\circ}$, where the triangle degenerates; and indeed $\sin(90^{\circ}) = 1$.

> **Why only in the limiting case?** By the Pythagorean Theorem, $\overline{AB}^{2} = \overline{BC}^{2} + \overline{AC}^{2}$. As long as the triangle is a real triangle, $\overline{AC} > 0$, so $\overline{AB}^{2} > \overline{BC}^{2}$, i.e. $\overline{AB} > \overline{BC}$ and $\sin(B\hat{A}C) < 1$. The equality $\overline{BC} = \overline{AB}$ requires $\overline{AC} = 0$, i.e. $A$ coincides with $C$: the triangle collapses onto the segment $\overline{BC}$, and the angle in $A$ becomes the right angle.

So we have

```math
\sin(B\hat{A}C) = \frac{\overline{BC}}{\overline{AB}}, \qquad \cos(B\hat{A}C) = \frac{\overline{AC}}{\overline{AB}}
```

and therefore

```math
\sin^{2}(B\hat{A}C) + \cos^{2}(B\hat{A}C) = \frac{\overline{BC}^{2}}{\overline{AB}^{2}} + \frac{\overline{AC}^{2}}{\overline{AB}^{2}} = \frac{\overline{BC}^{2} + \overline{AC}^{2}}{\overline{AB}^{2}}
```

By the Pythagorean Theorem, $\overline{BC}^{2} + \overline{AC}^{2} = \overline{AB}^{2}$, so the fraction equals $1$:

```math
\cos^{2}(B\hat{A}C) + \sin^{2}(B\hat{A}C) = 1
```

### Extension to Any Angle

The triangle argument only covers acute angles ($`0^{\circ} < \theta < 90^{\circ}`$), because those are the only angles a right triangle can have besides the right one.

> **Why?** The three angles of a triangle add up to $180^{\circ}$. The right angle takes $90^{\circ}$, so the other two add up to $90^{\circ}$; since both are positive, each of them is smaller than $90^{\circ}$.

For a generic angle $\theta$ (obtuse, negative, larger than $360^{\circ}$, ...), sine and cosine are **defined** as the coordinates of the point $P$ reached by rotating the point $(1, 0)$ by $\theta$ around the origin $O$, on the circle of radius $1$:

```math
P = (\cos(\theta), \sin(\theta)), \qquad \overline{OP} = 1
```

> **This agrees with the triangle definition.** For an acute $\theta$, let $H = (\cos(\theta), 0)$ be the projection of $P$ on the $x$-axis. The triangle $OHP$ has a right angle in $H$ and hypotenuse $\overline{OP} = 1$, so by the triangle definition $\cos(\theta) = \frac{\overline{OH}}{1} = \overline{OH}$ and $\sin(\theta) = \frac{\overline{HP}}{1} = \overline{HP}$, which are exactly the coordinates of $P$.

Now take any $\theta$ and the same projection $H = (\cos(\theta), 0)$. The segment $\overline{OH}$ lies on the $x$-axis and the segment $\overline{HP}$ is vertical (its endpoints have the same $x$-coordinate), so $OHP$ is a right triangle with the right angle in $H$, whose sides measure

```math
\overline{OH} = |\cos(\theta) - 0| = |\cos(\theta)|, \qquad \overline{HP} = |\sin(\theta) - 0| = |\sin(\theta)|, \qquad \overline{OP} = 1
```

The absolute values are needed because lengths are never negative, while coordinates can be. By the Pythagorean Theorem,

```math
|\cos(\theta)|^{2} + |\sin(\theta)|^{2} = 1^{2}
```

and since $|x|^{2} = x^{2}$ for every real number $x$ (the square of a number and of its opposite are equal), the signs disappear:

```math
\cos^{2}(\theta) + \sin^{2}(\theta) = 1
```

When $P$ lies on one of the axes, the triangle $OHP$ degenerates into a segment, but the identity can be checked directly: the four possible points are $(1, 0)$, $(0, 1)$, $(-1, 0)$ and $(0, -1)$, and in each case one coordinate squared gives $0$ and the other gives $1$. This proves the identity for every $\theta$.

<p align="right">□</p>

## The Angle Addition Formulas

### Statement

For any angles $\alpha$ and $\beta$,

```math
\cos(\alpha + \beta) = \cos(\alpha)\cos(\beta) - \sin(\alpha)\sin(\beta)
```

```math
\sin(\alpha + \beta) = \sin(\alpha)\cos(\beta) + \cos(\alpha)\sin(\beta)
```

We prove them in three steps: first the cosine of a **difference**, then the cosine of a sum, and finally the sine of a sum.

### Step 1: The Cosine of a Difference

Consider the following picture.

<p align="center">
  <img src="TR.png" alt="Two triangles inscribed in a circle centered at O">
</p>

The angles are

```math
A\hat{O}C = \alpha, \qquad A\hat{O}D = \beta, \qquad C\hat{O}D = \alpha - \beta
```

and the four points on the circle are

```math
A = (\cos(0), \sin(0)) = (1, 0)
```

```math
B = (\cos(\alpha - \beta), \sin(\alpha - \beta))
```

```math
C = (\cos(\alpha), \sin(\alpha))
```

```math
D = (\cos(\beta), \sin(\beta))
```

> **Why a circle of radius 1?** Writing the points as $(\cos, \sin)$ means placing them on the circle of radius $1$: by the previous section, the point at angle $\theta$ on that circle is exactly $(\cos(\theta), \sin(\theta))$. This is not a real restriction, and we can prove it.
>
> On a circle of radius $r$, the point at angle $\theta$ is $(r\cos(\theta), r\sin(\theta))$. Indeed, its projection on the $x$-axis forms a right triangle with hypotenuse $r$; since cosine and sine are ratios, the legs measure $r \cdot \cos(\theta)$ and $r \cdot \sin(\theta)$ (for an acute $\theta$, $\cos(\theta) = \frac{\text{leg}}{r}$ gives $`\text{leg} = r\cos(\theta)`$). So, on a circle of radius $r$, every coordinate gets multiplied by $r$, and so does every difference between coordinates. In the equality $\overline{AB}^{2} = \overline{CD}^{2}$ that we are about to write, each squared difference gets multiplied by $r^{2}$, so $r^{2}$ can be factored out of both sides:
>
> $$r^{2}\left[(\cos(\alpha - \beta) - 1)^{2} + \sin^{2}(\alpha - \beta)\right] = r^{2}\left[(\cos(\alpha) - \cos(\beta))^{2} + (\sin(\alpha) - \sin(\beta))^{2}\right]$$
>
> Since $r > 0$, we can divide both sides by $r^{2}$, and we are left with exactly the same equation we get with $r = 1$. Hence the radius plays no role, and choosing $r = 1$ loses nothing.
>
> Writing $A$ as $(\cos(0), \sin(0))$, rather than simply $(1, 0)$, stresses that $A$ is the point at angle $0$, described exactly like the other three.

Since

```math
A\hat{O}B = C\hat{O}D = \alpha - \beta
```

the triangles $AOB$ and $COD$ have two sides equal to the radius and the angle between them equal, so they are congruent (side-angle-side). Hence their third sides are equal too:

```math
\overline{AB} = \overline{CD}
```

> **Does this depend on the picture?** The picture shows a particular configuration ($`\alpha > \beta`$, both acute), but the result holds for any $\alpha$ and $\beta$. Rotate the whole picture around $O$ by $-\beta$, i.e. clockwise by $\beta$: the point at angle $\theta$ moves to the point at angle $\theta - \beta$. So $D$, at angle $\beta$, moves to angle $\beta - \beta = 0$, which is $A$; and $C$, at angle $\alpha$, moves to angle $\alpha - \beta$, which is $B$. In other words, the rotation carries the segment $\overline{CD}$ exactly onto $\overline{AB}$. A rotation moves the figure rigidly, without stretching it, so it does not change lengths: hence $\overline{CD} = \overline{AB}$, whatever the values of $\alpha$ and $\beta$.

Using the formula for the distance between two points in the Cartesian plane (the order of the two terms in each difference does not matter, since the difference is squared), we get

```math
\overline{AB} = \sqrt{(\cos(\alpha - \beta) - 1)^{2} + (\sin(\alpha - \beta) - 0)^{2}}
```

```math
\overline{CD} = \sqrt{(\cos(\alpha) - \cos(\beta))^{2} + (\sin(\alpha) - \sin(\beta))^{2}}
```

Since $\overline{AB} = \overline{CD}$, we can equate the two expressions and square both sides:

```math
(\cos(\alpha - \beta) - 1)^{2} + \sin^{2}(\alpha - \beta) = (\cos(\alpha) - \cos(\beta))^{2} + (\sin(\alpha) - \sin(\beta))^{2}
```

Expanding the squares:

```math
\cos^{2}(\alpha - \beta) - 2\cos(\alpha - \beta) + 1 + \sin^{2}(\alpha - \beta) = \cos^{2}(\alpha) - 2\cos(\alpha)\cos(\beta) + \cos^{2}(\beta) + \sin^{2}(\alpha) - 2\sin(\alpha)\sin(\beta) + \sin^{2}(\beta)
```

Now we group the squares and apply the Pythagorean identity three times:

```math
\underbrace{\cos^{2}(\alpha - \beta) + \sin^{2}(\alpha - \beta)}_{= 1} + 1 - 2\cos(\alpha - \beta) = \underbrace{\cos^{2}(\alpha) + \sin^{2}(\alpha)}_{= 1} + \underbrace{\cos^{2}(\beta) + \sin^{2}(\beta)}_{= 1} - 2\cos(\alpha)\cos(\beta) - 2\sin(\alpha)\sin(\beta)
```

which gives

```math
2 - 2\cos(\alpha - \beta) = 2 - 2\cos(\alpha)\cos(\beta) - 2\sin(\alpha)\sin(\beta)
```

Subtracting $2$ from both sides and dividing by $-2$, we obtain

```math
\cos(\alpha - \beta) = \cos(\alpha)\cos(\beta) + \sin(\alpha)\sin(\beta)
```

### Step 2: The Cosine of a Sum

A sum is a difference with the opposite sign, $\alpha + \beta = \alpha - (-\beta)$, so we can apply Step 1 with $-\beta$ in place of $\beta$:

```math
\cos(\alpha + \beta) = \cos(\alpha - (-\beta)) = \cos(\alpha)\cos(-\beta) + \sin(\alpha)\sin(-\beta)
```

The point at angle $-\beta$ is the mirror image, with respect to the $x$-axis, of the point at angle $\beta$: it has the same $x$-coordinate and the opposite $y$-coordinate. Therefore

```math
\cos(-\beta) = \cos(\beta), \qquad \sin(-\beta) = -\sin(\beta)
```

and substituting,

```math
\cos(\alpha + \beta) = \cos(\alpha)\cos(\beta) - \sin(\alpha)\sin(\beta)
```

which is the first addition formula.

### Step 3: The Sine of a Sum

We need two more facts relating sine and cosine, and Step 1 gives them for free. Setting $\alpha = 90^{\circ}$ and calling the other angle $x$, since $\cos(90^{\circ}) = 0$ and $\sin(90^{\circ}) = 1$:

```math
\cos(90^{\circ} - x) = \cos(90^{\circ})\cos(x) + \sin(90^{\circ})\sin(x) = \sin(x)
```

Applying this to the angle $90^{\circ} - x$ instead of $x$ gives $\cos(x) = \sin(90^{\circ} - x)$. So

```math
\cos(90^{\circ} - x) = \sin(x), \qquad \sin(90^{\circ} - x) = \cos(x)
```

Now we write $\sin(\alpha + \beta)$ as a cosine, rearrange the angle as a difference, and apply Step 1 with $90^{\circ} - \alpha$ in place of $\alpha$:

```math
\sin(\alpha + \beta) = \cos(90^{\circ} - (\alpha + \beta)) = \cos((90^{\circ} - \alpha) - \beta) = \cos(90^{\circ} - \alpha)\cos(\beta) + \sin(90^{\circ} - \alpha)\sin(\beta)
```

Using the two facts above once more:

```math
\sin(\alpha + \beta) = \sin(\alpha)\cos(\beta) + \cos(\alpha)\sin(\beta)
```

which is the second addition formula.

<p align="right">□</p>

## Back to the Product

We had

```math
z_1z_2 = |z_1||z_2|(\cos(\theta_1)\cos(\theta_2) - \sin(\theta_1)\sin(\theta_2) + i(\cos(\theta_1)\sin(\theta_2) + \sin(\theta_1)\cos(\theta_2)))
```

Applying the addition formulas with $\alpha = \theta_1$ and $\beta = \theta_2$, the real part becomes $\cos(\theta_1 + \theta_2)$ and the imaginary part becomes $\sin(\theta_1 + \theta_2)$. Therefore

```math
z_1z_2 = |z_1||z_2|(\cos(\theta_1 + \theta_2) + i\sin(\theta_1 + \theta_2))
```

<p align="right">□</p>
