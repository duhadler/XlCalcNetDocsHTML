

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_hyperbolic: 

Hyperbolic distribution
-------------------------------------------------------------------------------


.. py:class:: ctx.dist_hyperbolic(a, b)

    where ``ctx`` is ``dec``, ``mpm``, ``ipm``, ``fpm``, ``gmp`` or ``arb``.

    The hyperbolic distribution is a continuous probability distribution with parameters `a > 0` and  `b > 0`, and the support interval `(0, +\infty)`.

    See also Wikipedia :cite:p:`WikipediaDis91`. 





|cr|

.. method:: dist_hyperbolic.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a hyperbolic distribution:

    .. math:: \text{pdf}_X(x) = \frac{\gamma}{2\alpha\delta K_1(\delta \gamma)} \; e^{-\alpha\sqrt{\delta^2 + (x - \mu)^2}+ \beta (x - \mu)}, \gamma = \sqrt{\alpha^2 - \beta^2}


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here



|cr|


.. method:: dist_hyperbolic.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a hyperbolic distribution:


    .. math:: 
        \text{cdf}_X(x) = ??


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here




|cr|

.. method:: dist_hyperbolic.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a hyperbolic distribution:


    .. math::   \text{sf}_X(x) = ??


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here



|cr|

.. method:: dist_hyperbolic.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a hyperbolic distribution:

    .. math:: \text{qtf}_X(q) = ??


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here




|cr|

.. method:: dist_hyperbolic.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a hyperbolic distribution:

    .. math:: \text{isf}_X(q) = ??


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here




|cr|

.. method:: dist_hyperbolic.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a hyperbolic distribution:

    .. math:: C_X(t) = ??


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here




|cr|

.. method:: dist_hyperbolic.m_x(t)


    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a generalized hyperbolic distribution:

    .. math:: M_X(t) = \frac{e^{\mu t}\gamma K_1(\delta \sqrt{ (\alpha^2 -(\beta +t)^2)})}{\sqrt{(\alpha^2 -(\beta +t)^2)}K_1 (\delta \gamma)} 


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here




|cr|

.. method:: dist_hyperbolic.k_x(t, k = 0)


    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following a generalized hyperbolic distribution:

    .. math:: K_X(t) = ??

    
    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here






|cr|

.. method:: dist_hyperbolic.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following a hyperbolic distribution. The rth moments only exists for `n_2 > 2r`.

    .. math:: \mu'_X(r) = ??


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here



|cr|

.. method:: dist_hyperbolic.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following a hyperbolic distribution. The cumulants are calculated from the moments.


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> mp.dps = 30
        >>> # more code lines can be added here



