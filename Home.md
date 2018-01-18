Welcome to the PQSQ-regression wiki! Here you have short introduction into PQSQ-based regression. The more detailed theory of PQSQ methodology can be found in ["Piece-wise quadratic approximations of arbitrary error functions for fast and robust machine learning"](https://arxiv.org/pdf/1605.06276.pdf) by A.N.Gorban, E.Mirkes, A.Zinovyev.

# Brief description of the algorithm for PQSQ-based regression

## basic approach is to minimise the sum of arbitrary sub-quadratic function of deviation approximated by PQSQ function

PQSQ-based regression is a solution of the following optimization problem

<img src="https://github.com/Mirkes/PQSQ-regression/blob/master/figs/formula.png" height=100/>

where _N_ is the number of data points, _m_ is the number of attributes, _x_ are dependent and _y_ is independent variables, _&beta;_ are regression coefficients, _&lambda;_ is the regularization parameter, and _u_(_x_) is a piecewise quadratic function penalizing the absolute values of the regression coefficients. _u_(_x_) can imitate _L_<sub>1</sub> norm (lasso-like) or a mixture of _L_<sub>1</sub> and _L_<sub>2</sub> norm (elastic net-like) or any other penalty. Solution of this problem can be found by iterations; at each iteration a simply modified system of linear equations for usual regression is solved. Convergence of the algorithm is guaranteed by the general theory of the cones of minorant functions.

