<!--
.. title: Working with KCT CBCT 6 Parallel beam geometry 2D
.. slug: working-with-kct-cbct-6-parallel-beam-geometry-2d
.. date: 2026-11-26 11:09:24 UTC+01:00
.. tags: using_kct_blog
.. category: 
.. link: 
.. description: 
.. type: text
.. has_math: true
-->


In the [last chapter](link://slug/working-with-kct-cbct-5-parallel-beam-geometry) I have introduced concept of afine transform represented by projection matrix for parallel beam geometry for 3D -> 2D transform with the general detector, whose axes do not need to be orthogonal. Here I deal with two simplifications. First with the detector with orthogonal axes rotating around the z axis, which is the usual tomographic setup. Then with the specific case of 2D -> 1D transform used by the PBCT2D projector, including the way how to encode a rotation axis that is not aligned with the detector columns.

# Orthogonal detector rotating around the z axis

Let the rotation axis be the z axis and let $\theta$ be the angle of the Radon transform measured counterclockwise from the x axis, see also [geometric conventions](link://slug/tomographic-notes-1-geometric-conventions). We denote $D_X$ and $D_Y$ the unit vectors along increasing PX and PY. In the material CT convention the detector rows PY grow with z

$$D_X = (\cos \theta, \sin \theta, 0), \quad D_Y = (0, 0, 1).$$

The medical CT convention mirrors z so that the rows grow towards $-z$. Since mirroring one axis reverses the orientation, the detector rotates by $-\theta$ in the xy plane

$$D_X = (\cos \theta, -\sin \theta, 0), \quad D_Y = (0, 0, -1).$$

With the pixel sizes $p_x$ and $p_y$ we have $v_x = p_x D_X$, $v_y = p_y D_Y$ and the ray direction is orthogonal to both of them. Since $v_x$ and $v_y$ are orthogonal, the Gram matrix of the previous chapter is diagonal and

$$a = \frac{D_X}{p_x}, \quad b = \frac{D_Y}{p_y}.$$

The center of the detector $d$ is imaged at $((NX-1)/2, (NY-1)/2)$, so that

$$PX0 = (NX-1)/2 - (d, a), \quad PY0 = (NY-1)/2 - (d, b).$$

It is convenient to place the detector center by means of its coordinates and offsets along the detector directions $d = (d_1, d_2, d_3) + o_x D_X + o_y D_Y$, where the offsets $o_x$ and $o_y$ are physical lengths independent of $\theta$. Alternatively we shift PX0 by $c$ pixels. With $d = (0, 0, 0)$ the rotation axis is imaged at the column

$$PX = (NX-1)/2 + c - o_x/p_x,$$

so positive $c$ moves the image of the rotation axis towards higher column indices. This is the convention of the rotation center offset in pixels used by the rotation center detection scripts.

# When to use PBCT2D geometry

In many use cases, we have very aligned volume to the projector grid. So that the PX lines on the detector and VX, VY planes of the volume are both parallel to the incomming rays. Moreover, the detector pixel width is the same as the width of the volume slice and there is 1:1 correspondence between them. PBCT projector is not able to take speed advantage of simplified geometry setup. This is the case, where PBCT2D projector comes into the play. Projector is implemented in `opencl/pbct2d_cvp.cl` as an exact cutting voxel projector.

# Parallel rays geometry 2D -> 1D

The affine transform, which takes 2D vector and project it into 1D line can be simply defined as
$$P(x) = a_1 x_1 + a_2 x_2 + PX0,$$
where $P(0) = PX0$. So in this case it is sufficient to describe geometry by three numbers, which are the first row of the matrix of the orthogonal detector from previous section with $a_3 = 0$. Every detector row images one slice of the volume, there is no z coordinate of the volume and no voxel size in z, the slice is identified by the index of the detector row.

KCT stores the matrix as $1 \times 4$ vector, the file of projection matrices has the dimensions $(4, 1, n)$ for $n$ projections,

$$\mathbf{P} = \begin{pmatrix}
a_1&a_2&a_3&px_0
\end{pmatrix}.$$

The third element multiplies the row index $r$ of the detector

$$PX = a_1 x_1 + a_2 x_2 + a_3 r + px_0,$$

where the PBCT2D tools evaluate $r$ as `--z-level2d-origin` plus the row index of the processed projections, so that `--z-level2d-origin` is the index of the first processed row within the detector described by the matrices, zero if they are the same. For convenience also the $2 \times 4$ matrices of the 3D geometry, files with the dimensions $(4, 2, n)$, are accepted, but only their first row is used. This is correct only when $a_3 = 0$, since the first row of the 3D matrix expects the coordinate z in units of length and not the row index.

# Skewed rotation axis

When the rotation axis is not parallel to the detector columns, its image moves with the detector row. The rotation center detection typically provides a linear fit of the column of the image of the rotation axis

$$c(r) = c_0 + \kappa r,$$

where $\kappa$ is the slope in pixels per detector row. In the 2D -> 1D geometry this is encoded by the protocol

$$a_3 = \kappa, \quad px_0 = (NX-1)/2 + c_0 - (d, a),$$

so that $px_0$ refers to the row $r = 0$. The skew is thus not a property of the geometry of the volume but a protocol between the caller and the PBCT2D tools, the slope is expressed in pixels per detector row and is decoupled from any physical size in z. The PBCT2D tools evaluate one matrix for the whole slab of processed rows at its center row $r_c$ = `--z-level2d-origin` + slab_from + (slab_size - 1)/2, so that the image of the rotation axis is exact in the center row and the error in other rows is $\kappa (r - r_c)$ pixels. For slabs of one row the encoding is exact.

In the 3D geometry, the skew needs to be a part of the model of the detector. There are two options.

## Skewed y axis of the detector

We keep $v_x = p_x D_X$ and skew the y axis of the detector

$$v_y = p_y D_Y + s p_x D_X,$$

so that moving by one row on the detector moves by $s$ columns. Physically, detector with non orthogonal axes is unusual, but it is a simple model that keeps every detector row imaging one plane of constant z. By the Gram matrix formula of the previous chapter

$$a = \frac{D_X}{p_x} - s \frac{D_Y}{p_y}, \quad b = \frac{D_Y}{p_y}.$$

For the points $(0, 0, z)$ of the rotation axis, PX changes by $(a, e_3)$ and PY by $(b, e_3)$ per unit of z, so the image of the rotation axis moves by $-s$ columns per row. Note the sign, the skew of the detector axis $s$ and the observed slope of the image of the rotation axis are related by

$$\kappa = -s, \quad a_3 = \kappa b_3.$$

The substitution $z = (r - py_0)/b_3$ into the first row of the 3D matrix gives the 2D -> 1D protocol of the previous section

$$a_3^{1D} = \kappa, \quad px_0^{1D} = px_0 - \kappa \, py_0,$$

where the reference row moves from $py_0$, the row imaging $z = 0$, to the row $r = 0$.

## Tilted detector

Physically more realistic is to rotate both axes of the detector by the angle $\varphi$ within the detector plane

$$v_x = p_x (\cos \varphi D_X - \sin \varphi D_Y), \quad v_y = p_y (\sin \varphi D_X + \cos \varphi D_Y).$$

The axes stay orthogonal, so that $a = v_x/(v_x, v_x)$ and $b = v_y/(v_y, v_y)$. In general both rows of the matrix have nonzero x, y and z components. The image of the rotation axis moves by

$$\kappa = \frac{(a, e_3)}{(b, e_3)} = -\tan \varphi \frac{p_y}{p_x}$$

columns per row. Since $b$ has nonzero component along $D_X$, a detector row does not image a plane of constant z, which is why this model can not be expressed in the 2D -> 1D geometry. With $\tan \varphi = -\kappa p_x / p_y$ and both pixel sizes scaled by $\cos \varphi$ the vector $a$ coincides with the vector $a$ of the skewed y axis model, the vector $b$ differs by the component $\tan \varphi D_X / p_y$, which is of the first order in $\varphi$. For the slopes typical for well aligned tomographic setups, the difference is a small fraction of a row across the whole detector.
