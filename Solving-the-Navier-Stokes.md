So we are trying to solve the Navier Stokes Equation and it looks as follows:

![](http://www.sciweavers.org/tex2img.php?eq=%20%5Cfrac%7B%5Cpartial%20u%7D%7B%5Cpartial%20t%7D%20%3D%20-%28u%5Ccdot%20%5Cnabla%20%29u%20%2B%20v%20%5Cnabla%5E2u%2Bf%20%5C%5C%0A%5Cfrac%7B%5Cpartial%20%5Crho%7D%7B%5Cpartial%20t%7D%20%3D%20-%28u%5Ccdot%20%5Cnabla%20%29%5Crho%20%2B%20k%20%5Cnabla%5E2%20%5Crho%2BS&bc=White&fc=Black&im=jpg&fs=12&ff=concmath&edit=0)

u is the velocity field, v is the viscosity of the fluid, f is the external force added to the velocity field, rho is the density, k is the density diffusion rate, S is the external force added to the density. The triangle is the nabla operator.

So lets start from the back in these equations.
### Add forces (f and S terms)
calculating the new force for a value uses the old value (or a value given by the user) and multiplies it with the simulation speed dt.

### Advection ![](http://www.sciweavers.org/tex2img.php?eq=-u%20%5Cnabla%20u%20%5Ctext%7B%20or%7D%20-u%20%5Cnabla%20%5Crho&bc=White&fc=Black&im=jpg&fs=12&ff=concmath&edit=0)

This term moves our density around in the simulation. You also do this for the velocity.

### Diffuse ![](http://www.sciweavers.org/tex2img.php?eq=-v%20%5Cnabla%5E2%20u%20%5Ctext%7B%20and%7D%20-k%20%5Cnabla%5E2%20%5Crho&bc=White&fc=Black&im=jpg&fs=12&ff=concmath&edit=0)

For each gridcell we will need to solve the following equation:

![](http://www.sciweavers.org/tex2img.php?eq=D_%7Bi%2Cj%2Ck%7D%5E%7Bn%2B1%7D%20-%20%5Cfrac%7Bk%20dt%7D%7Bh%5E3%7D%28D_%7Bi%2B1%2Cj%2Ck%7D%5E%7Bn%2B1%7D%20%2BD_%7Bi%2Cj%2B1%2Ck%7D%5E%7Bn%2B1%7D%2BD_%7Bi%2Cj%2Ck%2B1%7D%5E%7Bn%2B1%7D%2BD_%7Bi-1%2Cj%2Ck%7D%5E%7Bn%2B1%7D%2BD_%7Bi%2Cj-1%2Ck%7D%5E%7Bn%2B1%7D%2BD_%7Bi%2Cj%2Ck-1%7D%5E%7Bn%2B1%7D%20-%206D_%7Bi%2Cj%2Ck%7D%5E%7Bn%2B1%7D%29%20%3D%20D_%7Bi%2Cj%2Ck%7D%5E%7Bn%7D&bc=White&fc=Black&im=jpg&fs=12&ff=concmath&edit=0)

which we rewrite as:
![](http://www.sciweavers.org/tex2img.php?eq=D_%7Bi%2Cj%2Ck%7D%5E%7Bn%2B1%7D%20%3D%20%5Cfrac%7BD_%7Bi%2Cj%2Ck%7D%5E%7Bn%7D%20%2B%20%5Cfrac%7Bk%20dt%7D%7Bh%5E3%7D%28D_%7Bi%2B1%2Cj%2Ck%7D%5E%7Bn%2B1%7D%20%2BD_%7Bi%2Cj%2B1%2Ck%7D%5E%7Bn%2B1%7D%2BD_%7Bi%2Cj%2Ck%2B1%7D%5E%7Bn%2B1%7D%2BD_%7Bi-1%2Cj%2Ck%7D%5E%7Bn%2B1%7D%2BD_%7Bi%2Cj-1%2Ck%7D%5E%7Bn%2B1%7D%2BD_%7Bi%2Cj%2Ck-1%7D%5E%7Bn%2B1%7D%29%7D%7B1%20%2B%206%5Cfrac%7Bh%5E3%7D%7Bkdt%7D%7D&bc=White&fc=Black&im=jpg&fs=12&ff=concmath&edit=0)

This can be seen as a Ax=b system, and therfore solved using [[Gauss-Seidel]]

### Enforcing the mass conservation using Hodge decomposition

We solve this by removing the gradient field from the vector field using the following formula:
![](http://www.sciweavers.org/tex2img.php?eq=P_%7Bi-1%2Cj%2Ck%7D%20%2B%20P_%7Bi%2B1%2Cj%2Ck%7D%20%2B%20P_%7Bi%2Cj%2B1%2Ck%7D%2B%20P_%7Bi%2Cj-1%2Ck%7D%2B%20P_%7Bi%2Cj%2Ck%2B1%7D%2B%20P_%7Bi%2Cj%2Ck-1%7D-6P_%7Bi%2Cj%2Ck%7D%20%3D%20%28U_%7Bi%2B1%2Cj%2Ck%7D%20-%20U_%7Bi-1%2Cj%2Ck%7D%20%2B%20V_%7Bi%2Cj%2B1%2Ck%7D%20-%20V_%7Bi%2Cj-1%2Ck%7D%2BW_%7Bi%2Cj%2Ck%2B1%7D%20-%20W_%7Bi%2Cj%2Ck-1%7D%29h&bc=White&fc=Black&im=jpg&fs=12&ff=concmath&edit=0)

here U is the velocity in x-axis, V y-axis, W z-axis.

The left hand side looks quite familiar and we can use that as our A matrix for the [[gauss-seidel]] solver. The right hand side is no problem to calculate. 