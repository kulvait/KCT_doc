<!--
.. title: Working with KCT CBCT 5 Parallel beam geometry
.. slug: working-with-kct-cbct-5-parallel-beam-geometry
.. date: 2022-03-11 11:09:24 UTC+01:00
.. tags: using_kct_blog
.. category: 
.. link: 
.. description: 
.. type: text
.. has_math: true
-->

In the [previous chapter](link://slug/working-with-kct-cbct-2-projective-geometry-and-camera-matrices-to-describe-ct-geometry) we learned about cone beam geometry and projective matrices. For synchrotron applications might be convenient to work also with parallel ray geometry. Here we review the concept of the projection matrices to define this type of geometry. We describe the general model, where the detector axes do not need to be orthogonal to each other nor to the incoming rays. Simplifications for orthogonal detector axes and for the 2D geometry of the PBCT2D projector follow in the [next chapter](link://slug/working-with-kct-cbct-6-parallel-beam-geometry-2d).

# Defining parallel rays geometry

Parallel rays geometry is simply projecting 3D points onto 2D plane. Here we review how the parallel rays geometry is encoded in other tools and if we can use the idea of projection matrices to describe it.

In [ASTRA toolbox](https://www.astra-toolbox.com/docs/geom3d.html#projection-geometries) parallel ray geometry in 3D is described by 12 numbers representing four 3D vectors.

|Vector    | Description                                                              |
|----------|--------------------------------------------------------------------------|
|r         | ray direction                                                            |
|d         | the center of the detector                                               |
|$v_x$     | the vector between the centers of neighboring pixels along increasing PX |
|$v_y$     | the vector between the centers of neighboring pixels along increasing PY |

Additional two integers need to be supplied representing number of pixels in each detector direction.

|Parameter                   | Description                                  |
|----------------------------|----------------------------------------------|
|NX                          |  X dimension of detector in pixel count.     |
|NY                          |  Y dimension of detector in pixel count.     |

The detector coordinates PX and PY are measured in pixels. By convention the coordinate $k$ is the center of the pixel with index $k$, so that this pixel covers the interval $[k-0.5, k+0.5]$. The pixel with indices (0,0) is the corner pixel and the center of the detector has the coordinates $((NX-1)/2, (NY-1)/2)$.

It is straightforward to see that such description is sufficient to fully describe the setup. Now we need to use this description to project point $x = (x_1, x_2, x_3)$ onto the detector by means of transform $P(x) = (PX, PY)$. For a parameter $t$ we know that the projection of all points $x + t \cdot r$ shall be the same for all $t \in \mathbb{R}$. Let's try to model parallel beam projection in 3D to the 2D detector by means of afine transform so that the coordinates on the detector $PX(x)$ and $PY(x)$ will be

$$PX(x) = PX0 + a_1 x_1 + a_2 x_2 + a_3 x_3,$$
$$PY(x) = PY0 + b_1 x_1 + b_2 x_2 + b_3 x_3,$$

where $PX(0) = PX0$ and $PY(0) = PY0$. This description requires to know 8 numbers represented by means of $2 \times 4$ projection matrix, which for given $x$ projects it to the position on the detector position $P(x) = (PX(x), PY(x))$.

# Vectors a and b

Now having Astra representation of the geometry, what the values defining afine transform shall be? Since $P(x + t \cdot r) = P (x)$ the vectors $a$ and $b$ must be orthogonal to $r$. Moving on the detector by $v_x$ increases PX by one and does not change PY, moving by $v_y$ increases PY by one and does not change PX. Together we have six conditions

$$(a, r) = 0, \quad (a, v_x) = 1, \quad (a, v_y) = 0,$$
$$(b, r) = 0, \quad (b, v_x) = 0, \quad (b, v_y) = 1.$$

The detector does not need to be orthogonal to the incoming rays. Therefore we first project $v_x$ and $v_y$ onto the plane orthogonal to $r$

$$v_x^0 = v_x - \frac{(v_x, r)}{(r,r)} r,$$
$$v_y^0 = v_y - \frac{(v_y, r)}{(r,r)} r.$$

Since $a$ and $b$ are orthogonal to $r$, it holds $(a, v_x) = (a, v_x^0)$ and similarly for the other products, so that only the vectors $v_x^0$ and $v_y^0$ of the virtual detector orthogonal to the incoming rays matter. With the $3 \times 2$ matrix $V = (v_x^0, v_y^0)$ the conditions $(a, v_x^0) = 1$, $(a, v_y^0) = 0$, $(b, v_x^0) = 0$, $(b, v_y^0) = 1$ read

$$
\begin{pmatrix}
a^\top \\\
b^\top
\end{pmatrix}
V = I.
$$

The product $G = V^\top V$ is the Gram matrix of the vectors $v_x^0$ and $v_y^0$, which is invertible when they are linearly independent. Multiplying $G^{-1} V^\top$ by $V$ gives $G^{-1} G = I$, and the rows of $G^{-1} V^\top$ are linear combinations of $v_x^0$ and $v_y^0$, thus orthogonal to $r$. Therefore

$$
\begin{pmatrix}
a^\top \\\
b^\top
\end{pmatrix}
= G^{-1} V^\top
=
\begin{pmatrix}
(v_x^0,v_x^0) & (v_x^0,v_y^0) \\\
(v_y^0,v_x^0) & (v_y^0,v_y^0)
\end{pmatrix}^{-1}
\begin{pmatrix}
{v_x^0}^\top \\\
{v_y^0}^\top
\end{pmatrix}
$$

satisfies all six conditions. Since $v_x^0$, $v_y^0$ and $r$ are linearly independent, the six linear conditions determine $a$ and $b$ uniquely, so this is the solution.

In other words $a$ and $b$ form the dual basis to $v_x^0$ and $v_y^0$ in the plane orthogonal to $r$. When the vectors $v_x^0$ and $v_y^0$ are orthogonal, the Gram matrix is diagonal and we obtain

$$a = \frac{v_x^0}{(v_x^0,v_x^0)},$$
$$b = \frac{v_y^0}{(v_y^0,v_y^0)}.$$

These simple formulas are not valid for the detector with non orthogonal axes. For example for the skewed detector with $v_x = p_x e_1$ and $v_y = p_y e_3 + s p_x e_1$, where $e_1, e_3$ are unit vectors along the coordinate axes and the ray direction is $r = e_2$, the vector $v_x/(v_x,v_x)$ does not satisfy $(a, v_y) = 0$, while the formula with the Gram matrix gives

$$a = \frac{e_1}{p_x} - s \frac{e_3}{p_y}, \quad b = \frac{e_3}{p_y}.$$

# Offsets PX0 and PY0

When we project center of the detector $d$ onto the detector obviously we shall obtain center of it

$$PX(d) = PX0 + (d, a) = (NX-1)/2,$$
$$PY(d) = PY0 + (d, b) = (NY-1)/2$$

therefore 

$$PX0 = (NX-1)/2 - (d,a),$$
$$PY0 = (NY-1)/2 - (d,b).$$

Therefore the formula to get PX and PY for arbitrary point x using Astra geometry will be

$$PX(x) = (x, a)-(d, a)+(NX-1)/2,$$
$$PY(x) = (x, b)-(d, b)+(NY-1)/2.$$

When instead of center of the detector we use the origin of the detector, the projection matrix will be independent of projector dimensions, therefore the classes `Geometry3DParallel` and `Geometry3DParallelCameraMatrix` have the constructor analogous to ASTRA, where instead of the center of the detector there is detector origin. Detector origin is a point on the detector with coordinates PX=PY=0 and by convention it is in the center of the corner pixel (0,0). We use the following initialization.

|Vector    | Description                                                                          |
|----------|--------------------------------------------------------------------------------------|
|r         | ray direction                                                                        |
|o         | the origin of the detector, point (0,0) by convention at the center of (0,0) pixel   |
|$v_x$     | the vector between the centers of neighboring pixels along increasing PX             |
|$v_y$     | the vector between the centers of neighboring pixels along increasing PY             |

It holds that

$$PX(o) = PX0 + (o, a) = 0,$$
$$PY(o) = PY0 + (o, b) = 0.$$

Therefore we have $PX0 = -(o,a)$, $PY0 = -(o,b)$ and
$$PX(x) = (x, a)-(o, a),$$
$$PY(x) = (x, b)-(o, b).$$

The center and the origin of the detector are related by

$$d = o + \frac{NX-1}{2} v_x + \frac{NY-1}{2} v_y.$$

Another observation is that we are not able to recover vectors $v_x$ and $v_y$ from the projection matrix or the transformation $P$. The reason is that the matrix is based on vectors $v_x^0$ and $v_y^0$, which are orthogonal to the incomming rays. Therefore if we need the information about the tilt of the detector, we need to provide it separatelly. For all applications shall be sufficent to know the cosine of the angle between the detector and surface orthogonal to incoming rays, which is usually 1.

# Projection matrices

For projection of the point x we use homogeneous coordinates, where we represent $x = (x_1, x_2, x_3, 1)$ and the 3D parallel projection matrix
$$
\mathbf{P} = \begin{pmatrix}
a_1&a_2&a_3&px_0 \\\
b_1&b_2&b_3&py_0
\end{pmatrix},
$$
which represents the projection onto the detector orthogonal to the incomming rays with particular origin. It is obvious that for each tilted detector there must be one virtual orthogonal detector to the incomming rays. Let's recover what are the vectors $v_x=v_x^0$, $v_y=v_y^0$, the ray direction $r$ and origin $o$ of the virtual detector corresponding to the matrix $\mathbf{P}$.

Vector $r$ or homogeneous $(r,0)$ needs to be orthogonal to the rows of matrix $\mathbf{P}$ since $\mathbf{P} (x,1)^\top$ = $\mathbf{P} (x,1)^\top + t (r,0)^\top$ for all $t \in \mathbb{R}$. Such vector is, up to the orientation,
$$r = \frac{a \times b}{\lVert a \times b \rVert}.$$ 

The vectors $v_x$ and $v_y$ have the property $(v_x, a) = 1$, $(v_x,b) = 0$, $(v_x,r)=0$, $(v_y,b) = 1$, $(v_y, a) = 0$, $(v_y, r)=0$. It is the same system as for $a$ and $b$ with the roles exchanged, so that $v_x$ and $v_y$ form the dual basis to $a$ and $b$ in the plane orthogonal to $r$. With the Gram matrix $H$ of the vectors $a$ and $b$ we obtain

$$
\begin{pmatrix}
v_x^\top \\\
v_y^\top
\end{pmatrix}
= H^{-1}
\begin{pmatrix}
a^\top \\\
b^\top
\end{pmatrix},
\quad
H =
\begin{pmatrix}
(a,a) & (a,b) \\\
(b,a) & (b,b)
\end{pmatrix}.
$$

For orthogonal $a$ and $b$ the vectors $v_x$ and $v_y$ are just scaled vectors $a$ and $b$, namely
$$v_x = \frac{a}{(a,a)},$$  
$$v_y = \frac{b}{(b,b)}.$$  

The area of the pixel of the virtual detector, which is needed for the scaling of the projections, does not require to recover $v_x$ and $v_y$. Since they are the dual basis to $a$ and $b$ in the same plane, it holds in general

$$\lVert v_x \times v_y \rVert = \frac{1}{\lVert a \times b \rVert}.$$

Now remains to identify vector $o$ corresponding to the origin. In fact there is a line, which projects to (0,0) so that best will be to obtain minimum norm solution, which will be a linear combination of vectors a and b, whose linear span creates a subspace of dimension two, that in turn means that there exist unique decomposition of $o = \alpha a + \beta b$ for which it holds that
$\mathbf{P} (o,1)^\top = (0,0)^\top$. For orthogonal $a$ and $b$ is the situation simplest but let's assume these vectors are not orthogonal we end up with the system with the same Gram matrix $H$
$$ \begin{pmatrix}
(a,a) & (a,b) \\\
(b,a) & (b,b)
\end{pmatrix}
\begin{pmatrix}
\alpha \\\
\beta
\end{pmatrix}
=
-\begin{pmatrix}
px_0 \\\
py_0
\end{pmatrix}
$$
and the solution
$$ 
\begin{pmatrix}
\alpha \\\
\beta
\end{pmatrix}
=
-\begin{pmatrix}
(a,a) & (a,b) \\\
(b,a) & (b,b)
\end{pmatrix}^{-1}
\begin{pmatrix}
px_0 \\\
py_0
\end{pmatrix}
.$$

Finally we conclude $o = \alpha a + \beta b$, which completes the correspondence between projective operator given as matrix and explicit declaration of the geometry in ASTRA style. Note that previous equation can be also used for establishing inverse projective operator and its minimum norm solution. Instead of (0, 0) we can use any other point on the projection plane.
