

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}





|newpage|




Saspoint5 distribution
-------------------------------------------------------------------------------

The SaS point5 distribution is a stable distribution (see Wikipedia :cite:p:`WikipediaDis94`) with the shape parameters `\alpha=1/2, \beta=0`. The Saspoint5 distribution is linear with respect to the location parameter `\mu` and scale parameter `c`.

.. math:: p(x_1; \mu_1, c_1) = p \left(x :=  \frac{x_1 - \mu_1}{c_1}; \mu:=0, c := 1  \right) \cdot \frac{1}{c_1}.

The support interval is `(-\infty,+\infty)`.


!!! The following references need to be updated: !!!


See also: https://www.boost.org/doc/libs/1_89_0/libs/math/doc/html/math_toolkit/dist_ref/dists/saspoint5_dist.html

See also: https://en.wikipedia.org/wiki/Stable_distribution#Other_analytic_cases



Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5.cs>`__. 




|cr|

.. _Ctx_Saspoint5_Pdf:

.. method:: math53.saspoint5_pdf(mu, c, x)


    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Saspoint5 distribution. Let  `S(x)` and  `C(x)` denote the Fresnel integrals. Then:

    .. math:: \text{pdf}_X(x) ={\frac {1}{\sqrt {2\pi |x|^{3}}}}\left(\sin \left({\tfrac {1}{4|x|}}\right)\left[{\frac {1}{2}}-S\left({\tfrac {1}{\sqrt {2\pi |x|}}}\right)\right]+\cos \left({\tfrac {1}{4|x|}}\right)\left[{\frac {1}{2}}-C\left({\tfrac {1}{\sqrt {2\pi |x|}}}\right)\right]\right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> print('math53:', math53.saspoint5_pdf(mu, c, x))
        >>> print(' dreal:', dreal.dist_saspoint5(mu, c).pdf(x))
            math53: 0.04100340329171624
             dreal: 0.04100340329171624



|cr|

.. _Ctx_Saspoint5_Cdf:

.. method:: math53.saspoint5_cdf(mu, c, x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Saspoint5 distribution.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> print('math53:', math53.saspoint5_cdf(mu, c, x))
        >>> print(' dreal:', dreal.dist_saspoint5(mu, c).cdf(x))
            math53: 0.7287196873106567
             dreal: 0.7287196873106567



|cr|

.. _Ctx_Saspoint5_Qtf:

.. method:: math53.saspoint5_qtf(mu, c, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Saspoint5 distribution:


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; q = 0.9;
        >>> print('math53:', math53.saspoint5_qtf(mu, c, q))
        >>> print(' dreal:', dreal.dist_saspoint5(mu, c).qtf(q))
            math53: 25.25681958931167
             dreal: 25.25681958931167




|cr|



.. py:class:: ctx.dist_saspoint5(mu, c)

    Returns an instance of the ``dist_saspoint5`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_saspoint5 = dreal.dist_saspoint5(10, 5) # create a Saspoint5 distribution
        >>> dist_saspoint5.pdf(x=0.6) # evaluate the pdf at x=0.6
            0.008428239430036991




|newpage|

.. method:: dist_saspoint5.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Saspoint5 distribution:

    .. math::
        :nowrap:

        \begin{eqnarray}
        \text{pdf}_X(x)  & = & \frac{1}{\pi} \int_{0}^{\infty} \Re \left ( e^{-itx} C_X(t) \right ) \mathrm{d} t.  \\
        & = & \frac{1}{\pi c} \int_{0}^{\infty} e^{-t} \cos \left ( t \left( \frac{x-\mu}{c} \right) + \frac{2t}{\pi} \log \left( \frac{t}{c} \right)  \right ) \mathrm{d} t., 
        \end{eqnarray}

    where `\Re (z)` denotes the real part of `z`.


    The following function from `D05_Saspoint5.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5/dreal_dist_saspoint5_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).pdf(x)))
            sreal:  0.04100341
            dreal:  0.0410034032917162
            ereal:  0.041003403291716246825
            qreal:  0.0410034032917162468213034911346268






|newpage|

.. method:: dist_saspoint5.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Saspoint5 distribution:

    .. math:: \text{cdf}_X(x) =\frac{1}{2} -  \frac{1}{\pi} \int_{0}^{\infty} \Im \left (    \frac{  e^{-itx} C_X(t)}{t}  \right ) \mathrm{d} t,

    where `\Im (z)` denotes the imaginary part of `z`.


    The following function from `D05_Saspoint5.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5/dreal_dist_saspoint5_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).cdf(x)))
            sreal:  0.7287197
            dreal:  0.728719687310657
            ereal:  0.7287196873106567336
            qreal:  0.728719687310656733632041140740408




|newpage|

.. method:: dist_saspoint5.sf(x)

    Returns `\text{sf}_X(x)`, the survival function function (sf) of a random variable `X`, following an Saspoint5 distribution:

    .. math:: \text{sf}_X(x) = 1 - \text{cdf}_X(x) = \int_{x}^{\infty} \text{pdf}_X(x) \mathrm{d} t.


    The following function from `D05_Saspoint5.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5/dreal_dist_saspoint5_sf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).sf(x)))
            sreal:  0.2712803
            dreal:  0.271280312689343
            ereal:  0.27128031268934326637
            qreal:  0.271280312689343266367958859259592





|newpage|

.. method:: dist_saspoint5.hf(x)

    Returns `\text{hazard}(x)`, the value of the hazard function (:ref:`Hf <Dist_Hf>`) of the Saspoint5 distribution. 


    The following function from `D05_Saspoint5.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5/dreal_dist_saspoint5_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).hf(x)))
            sreal:  0.1511477
            dreal:  0.15114772939189
            ereal:  0.15114772939189032391
            qreal:  0.15114772939189032390303899110375



|newpage|

.. method:: dist_saspoint5.chf(x)

    Returns `\text{chf}(x)`, the value of the cumulative hazard function (:ref:`Chf <Dist_Chf>`) of the Saspoint5 distribution. 


    The following function from `D05_Saspoint5.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5/dreal_dist_saspoint5_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).chf(x)))
            sreal:  1.304603
            dreal:  1.30460262852113
            ereal:  1.3046026285211271583
            qreal:  1.3046026285211271582959766635852





|newpage|

.. method:: dist_saspoint5.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function function (qtf) of a random variable `X`, following an Saspoint5 distribution:

    .. math:: \text{qtf}_X(q) =  \text{no closed form}.


    The following function from `D05_Saspoint5.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5/dreal_dist_saspoint5_qtf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; q = 0.9;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).qtf(q)))
            sreal:  25.2568
            dreal:  25.2568195893117
            ereal:  25.256819589311661513
            qreal:  25.2568195893116615239350885378539




|newpage|

.. method:: dist_saspoint5.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function function (isf) of a random variable `X`, following an Saspoint5 distribution:

    .. math:: \text{isf}_X(q) = \text{qtf}_X(1-q) = \text{cdf}^{-1}_X(1-q).



    The following function from `D05_Saspoint5.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D05_Saspoint5/dreal_dist_saspoint5_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; q = 0.9;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).isf(q)))
            sreal:  -28.2568
            dreal:  -28.2568195893117
            ereal:  -28.256819589311661513
            qreal:  -28.2568195893116615239350885378539



|newpage|

.. method:: dist_saspoint5.mode()

    Returns the :ref:`mode <Dist_Mode>` of the Saspoint5 distribution. 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).mode()))
            sreal:  -1.5
            dreal:  -1.5
            ereal:  -1.5
            qreal:  -1.5




|cr|

.. method:: dist_saspoint5.median()

    Returns the :ref:`median <Dist_Median>`  of the Saspoint5 distribution. 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).median()))
            sreal:  -1.5
            dreal:  -1.5
            ereal:  -1.5
            qreal:  -1.5



|cr|

.. method:: dist_saspoint5.mean()

    Returns `\text{NaN}` since the mean is undefined for the Saspoint5 distribution.




|cr|

.. method:: dist_saspoint5.variance()

    Returns `\text{NaN}` since the variance is undefined for the Saspoint5 distribution.





|cr|

.. method:: dist_saspoint5.stdev()

    Returns `\text{NaN}` since the standard deviation is undefined for the Saspoint5 distribution.





|cr|

.. method:: dist_saspoint5.skewness()

    Returns `\text{NaN}` since the skewness is undefined for the Saspoint5 distribution.




|cr|

.. method:: dist_saspoint5.kurtosis()

    Returns `\text{NaN}` since the kurtosis is undefined for the Saspoint5 distribution.




|cr|

.. method:: dist_saspoint5.kurtosis_excess()

    Returns `\text{NaN}` since the kurtosis excess is undefined for the Saspoint5 distribution.




|cr|

.. method:: dist_saspoint5.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Saspoint5 distribution:

    .. math:: \text{SupportLowerEndpoint}_X = -\infty


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).support_lower_endpoint()))
            sreal:  -∞
            dreal:  -∞
            ereal:  -inf
            qreal:  -inf




|cr|

.. method:: dist_saspoint5.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Saspoint5 distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \infty

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).support_upper_endpoint()))
            sreal:  ∞
            dreal:  ∞
            ereal:  inf
            qreal:  inf




|cr|

.. method:: dist_saspoint5.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Saspoint5 distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).range_lower_endpoint()))
            sreal:  -∞
            dreal:  -∞
            ereal:  -inf
            qreal:  -inf




|cr|

.. method:: dist_saspoint5.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Saspoint5 distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_saspoint5(mu, c).range_upper_endpoint()))
            sreal:  ∞
            dreal:  ∞
            ereal:  inf
            qreal:  inf



