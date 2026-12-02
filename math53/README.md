# Math 53 Study Guide (UC Berkeley): Multivariable Calculus Practice Problems with Solutions

Free review problems with full solutions for UC Berkeley Math 53, Multivariable Calculus. They follow Stewart's *Calculus: Early Transcendentals*, 8th Edition, Sections 13.1 to 16.1, and fit any Calculus III course.

| PDF | What it is |
|---|---|
| [Math 53 Review Problems, 13.1 to 16.1](_UC_Berkeley_Math_53__Multivariate_Calculus_Review_Problems_13_1_to_16_1.pdf) | 15 problems, each with a full solution and short notes on the idea behind it |

## What's inside

- **Vector functions:** derivatives, arc length, and curvature
- **Partial derivatives:** first-order partials and the chain rule with implicit functions
- **Gradients:** level surfaces, gradient vectors, and directional derivatives
- **Optimization:** Lagrange multipliers, including the closest point on a plane to the origin, and a fencing word problem
- **Multiple integrals:** double integrals in polar coordinates, the volume under a paraboloid, and the volume between two spheres
- **Vector calculus:** line integrals, surface integrals, divergence, and curl

## Sample problem with a step-by-step solution

Maximize $f(x, y) = x + 3y$ subject to the constraint $x^2 + y^2 = 10$.

<details>
<summary><strong>Step-by-step solution</strong></summary>

**How you'd know to start:** "maximize subject to" a constraint means Lagrange multipliers. Set $\nabla f = \lambda \nabla g$, where $g(x, y) = x^2 + y^2$.

1. **The gradients.** $\nabla f = \langle 1, 3 \rangle$ and $\nabla g = \langle 2x, 2y \rangle$.
2. **The system.** $1 = 2\lambda x$, $3 = 2\lambda y$, and $x^2 + y^2 = 10$.
3. **Divide the first two equations.** $\frac{1}{3} = \frac{x}{y}$, so $y = 3x$.
4. **Use the constraint.** $x^2 + (3x)^2 = 10$ gives $10x^2 = 10$, so $x = \pm 1$ and $y = \pm 3$.
5. **Compare the candidates.** $f(1, 3) = 10$ and $f(-1, -3) = -10$.

The maximum is **10, at $(1, 3)$**, and the minimum is $-10$, at $(-1, -3)$.

**The idea:** at the maximum, the level curve of $f$ just touches the circle, so the two gradients point the same way.

</details>

## Want 1:1 help?

I'm Oliver Muellerklein, a PhD candidate at UC Berkeley, and I tutor Math 53 one on one. [Book a session at OliverTutor.me](https://www.olivertutor.me/book-tutoring).
