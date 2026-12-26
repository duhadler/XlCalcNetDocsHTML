

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}





|newpage|





Holtsmark distribution
-------------------------------------------------------------------------------


The Holtsmark distribution is a stable distribution (see Wikipedia :cite:p:`WikipediaDis94`) with the shape parameters `\alpha=3/2, \beta=0`. The Holtsmark distribution is linear with respect to the location parameter `\mu` and scale parameter `c`.

.. math:: p(x_1; \mu_1, c_1) = p \left(x :=  \frac{x_1 - \mu_1}{c_1}; \mu:=0, c := 1  \right) \cdot \frac{1}{c_1}.

The support interval is `(-\infty,+\infty)`.


!!! The following references need to be updated: !!!



See also: https://www.boost.org/doc/libs/1_89_0/libs/math/doc/html/math_toolkit/dist_ref/dists/holtsmark_dist.html

See also: https://en.wikipedia.org/wiki/Holtsmark_distribution


Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark.cs>`__. 







|cr|

.. _Ctx_Holtsmark_Pdf:

.. method:: math53.holtsmark_pdf(mu, c, x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Holtsmark distribution

    .. math:: \text{pdf}_X(x) =\frac{1}{2\pi} \int_{-\infty}^{\infty} \exp \left ( i t \mu - |c t|^{3/2}  \right ) e^{i x t} \mathrm{d}t,

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> print('math53:', math53.holtsmark_pdf(mu, c, x))
        >>> print(' dreal:', dreal.dist_holtsmark(mu, c).pdf(x))
            math53: 0.09620864743230483
             dreal: 0.09620864743230483



|cr|

.. _Ctx_Holtsmark_Cdf:

.. method:: math53.holtsmark_cdf(mu, c, x)


    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Holtsmark distribution.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> print('math53:', math53.holtsmark_cdf(mu, c, x))
        >>> print(' dreal:', dreal.dist_holtsmark(mu, c).cdf(x))
            math53: 0.7563420243992705
             dreal: 0.7563420243992705



|cr|

.. _Ctx_Holtsmark_Qtf:

.. method:: math53.holtsmark_qtf(mu, c, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Holtsmark distribution.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> print('math53:', math53.holtsmark_qtf(mu, c, q))
        >>> print(' dreal:', dreal.dist_holtsmark(mu, c).qtf(q))
            math53: 2.8290715400923077
             dreal: 2.8290715400923077




|cr|



.. py:class:: ctx.dist_holtsmark(mu, c)

    Returns an instance of the ``dist_holtsmark`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_holtsmark = dreal.dist_holtsmark(10, 5) # create a Holtsmark distribution
        >>> dist_holtsmark.pdf(x=0.6) # evaluate the pdf at x=0.6
            0.01903928659621166




|newpage|

.. method:: dist_holtsmark.pdf(x)

    Returns `\text{pdf}(x)`, the value of the probability density function of the Holtsmark distribution. See :ref:`Ctx.holtsmark_pdf <Ctx_Holtsmark_Pdf>` for formulas and examples.


    The following function from `D03_Holtsmark.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark/dreal_dist_holtsmark_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).pdf(x)))
            sreal:  0.09620865
            dreal:  0.0962086474323048
            ereal:  0.096208647432304824001
            qreal:  0.0962086474323048239947293070693109




|newpage|

.. method:: dist_holtsmark.cdf(x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function of the Holtsmark distribution.  See :ref:`Ctx.holtsmark_cdf <Ctx_Holtsmark_Cdf>` for formulas and examples.


    The following function from `D03_Holtsmark.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark/dreal_dist_holtsmark_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).cdf(x)))
            sreal:  0.9985068
            dreal:  0.998506828383868
            ereal:  0.9985068283838680093
            qreal:  0.998506828383868009311327394347699









|newpage|

.. method:: dist_holtsmark.sf(x)

    Returns `\text{sf}(x)`, the value of the survival function (:ref:`Sf <Dist_Sf>`) of the Holtsmark distribution. 


    The following function from `D03_Holtsmark.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark/dreal_dist_holtsmark_sf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).sf(x)))
            sreal:  0.243658
            dreal:  0.24365797560073
            ereal:  0.2436579756007295355
            qreal:  0.243657975600729535499895880792984












|newpage|

.. method:: dist_holtsmark.hf(x)

    Returns `\text{hazard}(x)`, the value of the hazard function (:ref:`Hf <Dist_Hf>`) of the Holtsmark distribution. 
    

    The following function from `D03_Holtsmark.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark/dreal_dist_holtsmark_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).hf(x)))
            sreal:  0.3948512
            dreal:  0.394851213858713
            ereal:  0.39485121385871337768
            qreal:  0.394851213858713377642633567342468









|newpage|

.. method:: dist_holtsmark.chf(x)

    Returns `\text{chf}(x)`, the value of the cumulative hazard function (:ref:`Chf <Dist_Chf>`) of the Holtsmark distribution. 


    The following function from `D03_Holtsmark.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark/dreal_dist_holtsmark_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).chf(x)))
            sreal:  1.41199
            dreal:  1.41198977638584
            ereal:  1.4119897763858442934
            qreal:  1.41198977638584429335736269488696




|newpage|

.. method:: dist_holtsmark.qtf(q)

    Returns `\text{qtf}(q)`, the value of the quantile function of the Holtsmark distribution.  See :ref:`Ctx.holtsmark_qtf <Ctx_Holtsmark_Qtf>` for formulas and examples.


    The following function from `D03_Holtsmark.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark/dreal_dist_holtsmark_qtf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; q = 0.9;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).qtf(q)))
            sreal:  2.829071
            dreal:  2.82907154009231
            ereal:  2.8290715400923069048
            qreal:  2.82907154009230690537516731527876




|newpage|

.. method:: dist_holtsmark.isf(q)

    Returns `\text{isf}(q)`, the value of the inverse survival function (:ref:`Isf <Dist_Isf>`) of the Holtsmark distribution. 


    The following function from `D03_Holtsmark.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D03_Holtsmark/dreal_dist_holtsmark_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; q = 0.9;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).isf(q)))
            sreal:  -5.829071
            dreal:  -5.82907154009231
            ereal:  -5.8290715400923069048
            qreal:  -5.82907154009230690537516731527876








|newpage|

.. method:: dist_holtsmark.mode()

    Returns the :ref:`mode <Dist_Mode>` of the Holtsmark distribution. 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).mode()))
            sreal:  -1.5
            dreal:  -1.5
            ereal:  -1.5
            qreal:  -1.5




|cr|

.. method:: dist_holtsmark.median()

    Returns the :ref:`median <Dist_Median>`  of the Holtsmark distribution. 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).median()))
            sreal:  -1.5
            dreal:  -1.5
            ereal:  -1.5
            qreal:  -1.5



|cr|

.. method:: dist_holtsmark.mean()

    Returns `\text{NaN}` since the mean is undefined for the Holtsmark distribution.




|cr|

.. method:: dist_holtsmark.variance()

    Returns `\text{NaN}` since the variance is undefined for the Holtsmark distribution.





|cr|

.. method:: dist_holtsmark.stdev()

    Returns `\text{NaN}` since the standard deviation is undefined for the Holtsmark distribution.





|cr|

.. method:: dist_holtsmark.skewness()

    Returns `\text{NaN}` since the skewness is undefined for the Holtsmark distribution.




|cr|

.. method:: dist_holtsmark.kurtosis()

    Returns `\text{NaN}` since the kurtosis is undefined for the Holtsmark distribution.




|cr|

.. method:: dist_holtsmark.kurtosis_excess()

    Returns `\text{NaN}` since the kurtosis excess is undefined for the Holtsmark distribution.




|cr|

.. method:: dist_holtsmark.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Holtsmark distribution:

    .. math:: \text{SupportLowerEndpoint}_X = -\infty


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).support_lower_endpoint()))
            sreal:  -∞
            dreal:  -∞
            ereal:  -inf
            qreal:  -inf




|cr|

.. method:: dist_holtsmark.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Holtsmark distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \infty

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).support_upper_endpoint()))
            sreal:  ∞
            dreal:  ∞
            ereal:  inf
            qreal:  inf




|cr|

.. method:: dist_holtsmark.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Holtsmark distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).range_lower_endpoint()))
            sreal:  -∞
            dreal:  -∞
            ereal:  -inf
            qreal:  -inf




|cr|

.. method:: dist_holtsmark.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Holtsmark distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_holtsmark(mu, c).range_upper_endpoint()))
            sreal:  ∞
            dreal:  ∞
            ereal:  inf
            qreal:  inf


