

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_mann_whitney_lehmann: 

Noncentral Mann-Whitney U distribution, Lehmann alternatives
-------------------------------------------------------------------------------


.. py:class:: ctx.dist_mann_whitney_u_lehmann(m, n)

    where ``ctx`` is ``fpm``, ``mpm``, ``ipm``, ``dec``, ``gmp`` or ``apm``.

    The distribution of Mann-Whitney's `U`  is a discrete (lattice) probability distribution with sample sizes `m \ge 1` and `n \ge 1` and the support interval `(0, n m))`.
    See also Wikipedia :cite:p:`WikipediaDis28`, R (Statistical System) :cite:p:`RDis28`, :cite:t:`Murakami2009`, :cite:t:`Robillard1972`, :cite:t:`vandeWiel2000`  and :cite:t:`Zimmermann1985b`.


    Let `x1,\ldots,x_m` and `y1,\ldots,y_n` be two sets of measurements, which we denote by `X` and `Y`. The test criterion `U` of the Mann-Whitney test is then

    .. math:: U = \sum_{i=1}^m \sum_{j=1}^n \text{sgn}(x_i - y_j)





|cr|

.. method:: dist_mann_whitney_u_lehmann.pmf(x)

    Returns `\text{pmf}_X(x)`, the probability mass function (pmf) of a random variable `X`, following a Mann-Whitney U distribution under Lehmann alternatives. 

    .. math:: \text{pmf}_X(x) = ??


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here



|cr|


.. method:: dist_mann_whitney_u_lehmann.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a Mann-Whitney U distribution under Lehmann alternatives. 

    .. math:: \text{cdf}_X(x) = ??


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here




|cr|

.. method:: dist_mann_whitney_u_lehmann.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a Mann-Whitney U distribution under Lehmann alternatives:

    .. math:: \text{sf}_X(x) = 1 - \text{cdf}_X(x) 


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here



|cr|

.. method:: dist_mann_whitney_u_lehmann.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a Mann-Whitney U distribution under Lehmann alternatives. There is no closed form for the qtf: It is computed with Newton iterations where the starting values are from Boost.


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here




|cr|

.. method:: dist_mann_whitney_u_lehmann.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a Mann-Whitney U distribution under Lehmann alternatives:

    .. math:: \text{isf}_X(q) = \text{qtf}_X(1-q).


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here




|cr|

.. method:: dist_mann_whitney_u_normal.g_x(t)

    Returns `G_X(t)`, the probability generating function of a random variable `X`, following a Mann-Whitney U distribution under Lehmann alternatives:

    .. math::  G_X(t) = ??


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here



|cr|

.. method:: dist_mann_whitney_u_lehmann.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a Mann-Whitney U distribution under Lehmann alternatives:

    .. math::  C_X(t) = ??

    
    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here




|cr|

.. method:: dist_mann_whitney_u_lehmann.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a Mann-Whitney U distribution under Lehmann alternatives:

    .. math:: M_X(t) =  ??


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here




|cr|

.. method:: dist_mann_whitney_u_lehmann.k_x(t, k = 0)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following a Mann-Whitney U distribution under Lehmann alternatives:

    .. math:: K_X(t) = ??


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here








|cr|

.. method:: dist_mann_whitney_u_lehmann.moments(k)

    Returns the first `j` moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, 
    following a Mann-Whitney U distribution under Lehmann alternatives (Wikipedia). The moments are calculated from the cumulants.


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here



|cr|

.. method:: dist_mann_whitney_u_lehmann.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, 
    following a Mann-Whitney U distribution under Lehmann alternatives. 


    \kappa_{j}   = ??

    
    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here


