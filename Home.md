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

## Comparison with usual regression

Graph blow shows standard _L_<sub>2</sub> regression, _L_<sub>1</sub> regression (we use following implementation [L1LinearRegression](http://www4.ncsu.edu/~drbohnen/AppData/m-files_files/L1LinearRegression.m
***
)) and three versions of PQSQ regressions with different majorant functions.

<img src='https://github.com/Mirkes/PQSQ-regression/blob/master/figs/AllLines.png' height=400 />

We can see that usual regression is the worst possible solution but all other are not distinguishable. Table below presents more detailed comparison. Pure is regression which is used to generate data.

Accuracy of regression reproduction and time consumption
<table>
<tr align="centre"><td>Model</td><td>Intercept</td><td>Coefficient</td><td>Angle with Pure (degree)</td><td>Calculation time (ms)</td></tr>
<tr align="right"><td align="left">Pure </td><td> 1.0000 </td><td> -2.0000 </td><td> 0.0000 </td><td> </td></tr>
<tr align="right"><td align="left">L2 </td><td> 0.3328 </td><td> -0.7891 </td><td> 25.1587 </td><td> 0.0096</td></tr>
<tr align="right"><td align="left">L1 </td><td> 0.9900 </td><td> -1.9836 </td><td> 0.1896 </td><td> 0.7121</td></tr>
<tr align="right"><td align="left">PQSQ L2 </td><td> 1.0149 </td><td> -2.0293 </td><td> 0.3320 </td><td> 0.2546</td></tr>
<tr align="right"><td align="left">PQSQ L1 </td><td> 1.0149 </td><td> -2.0293 </td><td> 0.3320 </td><td> 0.3740</td></tr>
<tr align="right"><td align="left">PQSQ L0.5 </td><td> 1.0149 </td><td> -2.0293 </td><td> 0.3320 </td><td> 0.4082</td></tr>
</table>

We can see that usual regression is fastest and least accurate. L1 regression if slowest but the most accurate. However, all versions of PQSQ regression are are at least twice faster and jhave approximately the same accuracy.

Tables below presents comparison of the same regressions for different number of observations with the same fraction of outliers. Graphics representation of the same data are presented below tables.

Time consumption for different number of observations
<table>
<tr align="centre"><td rowspan=2 align="centre">Model</td><td colspan=4>Time consumption for specified number of observations for 1D data </td></tr>
<tr align="right"><td>100 </td><td> 1,000</td><td>10,000 </td><td> 100,000</td></tr>
<tr align="right"><td align="left">L2 </td><td> 0.0063 </td><td> 0.0017 </td><td> 0.1705 </td><td> 2.9503</td></tr>
<tr align="right"><td align="left">L1 </td><td> 0.7152 </td><td> 0.5709 </td><td> 22.9928 </td><td> 475.8805</td></tr>
<tr align="right"><td align="left">PQSQ L2 </td><td> 0.1931 </td><td> 0.0425 </td><td> 1.0700 </td><td> 8.8527</td></tr>
<tr align="right"><td align="left">PQSQ L1 </td><td> 0.2778 </td><td> 0.0524 </td><td> 1.9054 </td><td> 16.9613</td></tr>
<tr align="right"><td align="left">PQSQ L0.5 </td><td> 0.3059 </td><td> 0.0598 </td><td> 1.6563 </td><td> 16.7613</td></tr>
</table>

Angle with Pure for specified number of observations
<table>
<tr align="centre"><td rowspan=2 align="centre">Model</td><td colspan=4> Angle with Pure for specified number of observations for 1D data </td></tr>
<tr align="right"><td>100 </td><td> 1,000</td><td>10,000 </td><td> 100,000</td></tr>
<tr align="right"><td align="left">L2 </td><td> 25.1587 </td><td> 20.4163 </td><td> 20.9914 </td><td> 21.0732</td></tr>
<tr align="right"><td align="left">L1 </td><td> 0.1896 </td><td> 0.5761 </td><td> 0.4811 </td><td> 0.4606</td></tr>
<tr align="right"><td align="left">PQSQ L2 </td><td> 0.3320 </td><td> 0.0839 </td><td> 0.0120 </td><td> 0.0074</td></tr>
<tr align="right"><td align="left">PQSQ L1 </td><td> 0.3320 </td><td> 0.0906 </td><td> 0.0165 </td><td> 0.0080</td></tr>
<tr align="right"><td align="left">PQSQ L0.5 </td><td> 0.3320 </td><td> 0.0917 </td><td> 0.0172 </td><td> 0.0081</td></tr>
</table>

<img src='https://github.com/Mirkes/PQSQ-regression/blob/master/figs/Times.png' height=400 />

<img src='https://github.com/Mirkes/PQSQ-regression/blob/master/figs/Angles.png' height=400 />

As we can see the time consumption of L1LinearRegression grows approximately order faster than for PQSQ regression. Expected time for 10 times greater database is 10 time more but observed increasing is slightly less. This means that PQSQ regression can be applied for big databases when L1 regression cannot be.