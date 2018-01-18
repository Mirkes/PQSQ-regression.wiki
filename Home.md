Welcome to the PQSQ-regression wiki! Here you have short introduction into PQSQ-based regression. The more detailed theory of PQSQ methodology can be found in ["Piece-wise quadratic approximations of arbitrary error functions for fast and robust machine learning"](https://arxiv.org/pdf/1605.06276.pdf) by A.N.Gorban, E.Mirkes, A.Zinovyev.

# Brief description of the algorithm for PQSQ-based regression

## basic approach is to minimise the sum of arbitrary sub-quadratic function of deviation approximated by PQSQ function

PQSQ-based regression is a solution of the following optimization problem

<img src="https://github.com/Mirkes/PQSQ-regression/blob/master/figs/formula.png" height=100/>

where _N_ is the number of data points, _m_ is the number of attributes, _x_ are dependent and _y_ is independent variables, _&beta;_ are regression coefficients, and _u_(_x_) is a piecewise quadratic function to penalise the absolute values of deviation of regression output from observed value. _u_(_x_) can imitate _L_<sub>1</sub> norm for Least Absolute Deviation regression or any other penalty function. Solution of this problem can be found by iterations; at each iteration a simply modified system of linear equations for usual regression is solved. Convergence of the algorithm is guaranteed by the general theory of the cones of minorant functions.

Below is an example of a PQSQ (piece-wise quadratic function of subquadratic growth) potential function _u_(_x_). _f_(_x_) is a majorant function; here it is _f_(_x_)=_x_; the potential is defined with trimming after _r_<sub>3</sub>.

<img height=300 src="https://github.com/Mirkes/PQSQ-regression/blob/master/figs/PQSQpotential.png"></img>

PQSQ function can be used to approximate spheres in various metrics. For example, below are approximations of a _L_<sub>1</sub> sphere in 2D. The precision of approximation depends on the choice of intervals. In practice, using 5 intervals gives a reasonably precise approximation.

<img src='https://github.com/Mirkes/PQSQ-regression/blob/master/figs/ApprL1Circle.png' height=300 />

PQSQ regularized regression works just as regularized regression based on _L_<sub>1</sub>-norm (lasso) by confining the regression coefficients to a sphere of certain radius:

<img src='https://github.com/Mirkes/PQSQ-regularized-regression/blob/master/For%20paper/PQSQLasso.png' height=400 />
