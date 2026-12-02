# Exercise 1. Definition of the Inverse

## 1. Problem Statement

Given

\[
A=\begin{pmatrix}2&1\\1&1\end{pmatrix},
\qquad
B=\begin{pmatrix}1&-1\\-1&2\end{pmatrix},
\]

check, without using an inverse formula, whether \(B=A^{-1}\). Compute both \(AB\) and \(BA\), and relate the results to the definition of the inverse.

## 2. Theoretical Background

A square matrix \(B\) is the inverse of a square matrix \(A\) if and only if

\[
AB=BA=I,
\]

where \(I\) is the identity matrix of the same size.

For a \(2\times2\) matrix, the identity matrix is

\[
I=\begin{pmatrix}1&0\\0&1\end{pmatrix}.
\]

Both multiplication orders are checked because matrix multiplication is generally not commutative: in general, \(AB\neq BA\).

## 3. Detailed Step-by-Step Solution

**Step 1. Compute \(AB\).**

\[
AB=
\begin{pmatrix}2&1\\1&1\end{pmatrix}
\begin{pmatrix}1&-1\\-1&2\end{pmatrix}.
\]

Calculate each entry:

\[
AB=
\begin{pmatrix}
2(1)+1(-1)&2(-1)+1(2)\\
1(1)+1(-1)&1(-1)+1(2)
\end{pmatrix}.
\]

Therefore,

\[
AB=
\begin{pmatrix}
2-1&-2+2\\
1-1&-1+2
\end{pmatrix}
=
\begin{pmatrix}1&0\\0&1\end{pmatrix}.
\]

Thus,

\[
AB=I.
\]

**Step 2. Compute \(BA\).**

\[
BA=
\begin{pmatrix}1&-1\\-1&2\end{pmatrix}
\begin{pmatrix}2&1\\1&1\end{pmatrix}.
\]

Calculate each entry:

\[
BA=
\begin{pmatrix}
1(2)+(-1)(1)&1(1)+(-1)(1)\\
(-1)(2)+2(1)&(-1)(1)+2(1)
\end{pmatrix}.
\]

Hence,

\[
BA=
\begin{pmatrix}
2-1&1-1\\
-2+2&-1+2
\end{pmatrix}
=
\begin{pmatrix}1&0\\0&1\end{pmatrix}.
\]

Thus,

\[
BA=I.
\]

**Step 3. Apply the definition.**

Both multiplication orders give the identity matrix:

\[
AB=BA=I.
\]

Therefore, \(B\) satisfies the definition of the inverse of \(A\).

## 4. Verification and Consistency Checks

The two required products have been calculated independently:

\[
AB=I,\qquad BA=I.
\]

Neither product differs from the identity matrix. This confirms that \(B\) is both a left inverse and a right inverse of \(A\).

## 5. Final Answer

\[
\boxed{
A^{-1}=B=
\begin{pmatrix}
1&-1\\
-1&2
\end{pmatrix}
}
\]

The result follows directly from the definition because \(AB=BA=I\).
