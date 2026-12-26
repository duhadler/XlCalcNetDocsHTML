

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_landau: 


Landau Distribution
-------------------------------------------------------------------------------


The Landau distribution is a stable distribution (see Wikipedia :cite:p:`WikipediaDis94`) with the shape parameters `\alpha = 1, \beta = 1`. For simplicity of numerical computation, this paper evaluates as follows assuming location parameter `\mu = 0`, scale parameter `c = 1 / \pi/2`, i.e. `p(x) = p(x; \alpha = 1, \beta = 1, \mu = 0, c = \pi/2)`. For other choices of the location parameter `\mu` and scale parameter `c` there is the relationship

.. math:: p(x_1; \mu_1, c_1) = p \left(x :=  \frac{x_1 - \mu_1}{c_1} - \frac{2}{\pi} \log(c); \mu:=0, c := 1  \right) \cdot \frac{1}{c_1}.

The support interval is `(-\infty,+\infty)`.


See also: Wikipedia :cite:p:`WikipediaDis95`.


See also: https://www.boost.org/doc/libs/1_89_0/libs/math/doc/html/math_toolkit/dist_ref/dists/landau_dist.html


Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau.cs>`__. 




|cr|

.. _Ctx_Landau_Pdf:

.. method:: math53.landau_pdf(mu, c, x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Landau distribution, with `\mu \in \mathbb{R}`, `c>0`:

    .. math:: \text{pdf}_X(x) = \frac{1}{\pi c} \int_{0}^{\infty} e^{-t} \cos \left ( t \left( \frac{x-\mu}{c} \right) + \frac{2t}{\pi} \log \left( \frac{t}{c} \right)  \right ) \mathrm{d}t.

    For `\mu = 0, c = \pi/2` this simplifies to:

    .. math:: \text{pdf}_X(x) = \frac{1}{\pi} \int_{0}^{\infty} \frac{\exp(-xt) \sin(\pi t)}{t^t} \mathrm{d}t.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> print('math53:', math53.landau_pdf(mu, c, x))
        >>> print(' dreal:', dreal.dist_landau(mu, c).pdf(x))
            math53: 0.09973384230064598
             dreal: 0.09973384230064598




|cr|

.. _Ctx_Landau_Cdf:

.. method:: math53.landau_cdf(mu, c, x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Landau distribution.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> print('math53:', math53.landau_cdf(mu, c, x))
        >>> print(' dreal:', dreal.dist_landau(mu, c).cdf(x))
            math53: 0.49007385313586405
             dreal: 0.49007385313586405



|cr|

.. _Ctx_Landau_Qtf:

.. method:: math53.landau_qtf(mu, c, q)

    where ``Ctx`` is ``Math53`` or ``CtxBoost``.

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the  Landau distribution.


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; q = 0.9;
        >>> print('math53:', math53.landau_qtf(mu, c, q))
        >>> print(' dreal:', dreal.dist_landau(mu, c).qtf(q))
            math53: 14.46212198393686
             dreal: 14.46212198393686






.. py:class:: ctx.dist_landau(mu, c)

    Returns an instance of the ``dist_landau`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_landau = dreal.dist_landau(10, 5) # create a Landau distribution with specified parameters
        >>> dist_landau.pdf(x=0.6) # evaluate the pdf at x=0.6
            1.0660334114723058e-10




|newpage|

.. method:: dist_landau.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Landau distribution:

    .. math::
        :nowrap:

        \begin{eqnarray}
        \text{pdf}_X(x)  & = & \frac{1}{\pi} \int_{0}^{\infty} \Re \left ( e^{-itx} C_X(t) \right ) \mathrm{d} t.  \\
        & = & \frac{1}{\pi c} \int_{0}^{\infty} e^{-t} \cos \left ( t \left( \frac{x-\mu}{c} \right) + \frac{2t}{\pi} \log \left( \frac{t}{c} \right)  \right ) \mathrm{d} t., 
        \end{eqnarray}

    where `\Re (z)` denotes the real part of `z`.


    The following function from `D02_Landau.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau/dreal_dist_landau_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).pdf(x)))
            sreal:  0.09973383
            dreal:  0.099733842300646
            ereal:  0.099733842300645973299
            qreal:  0.0997338423006459732966906411371995






|newpage|

.. method:: dist_landau.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Landau distribution:

    .. math:: \text{cdf}_X(x) =\frac{1}{2} -  \frac{1}{\pi} \int_{0}^{\infty} \Im \left (    \frac{  e^{-itx} C_X(t)}{t}  \right ) \mathrm{d} t,

    where `\Im (z)` denotes the imaginary part of `z`.


    The following function from `D02_Landau.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau/dreal_dist_landau_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).cdf(x)))
            sreal:  0.4900739
            dreal:  0.490073853135864
            ereal:  0.49007385313586402574
            qreal:  0.490073853135864025672654053731061




|newpage|

.. method:: dist_landau.sf(x)

    Returns `\text{sf}_X(x)`, the survival function function (sf) of a random variable `X`, following an Landau distribution:

    .. math:: \text{sf}_X(x) = 1 - \text{cdf}_X(x) = \int_{x}^{\infty} \text{pdf}_X(x) \mathrm{d} t.


    The following function from `D02_Landau.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau/dreal_dist_landau_sf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).sf(x)))
            sreal:  0.5099261
            dreal:  0.509926146864136
            ereal:  0.50992614686413597426
            qreal:  0.509926146864135974327345946268939





|newpage|

.. method:: dist_landau.hf(x)

    Returns `\text{hazard}(x)`, the value of the hazard function (:ref:`Hf <Dist_Hf>`) of the Landau distribution. 


    The following function from `D02_Landau.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau/dreal_dist_landau_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).hf(x)))
            sreal:  0.1955849
            dreal:  0.195584876190353
            ereal:  0.19558487619035334925
            qreal:  0.19558487619035334922058757099284



|newpage|

.. method:: dist_landau.chf(x)

    Returns `\text{chf}(x)`, the value of the cumulative hazard function (:ref:`Chf <Dist_Chf>`) of the Landau distribution. 


    The following function from `D02_Landau.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau/dreal_dist_landau_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).chf(x)))
            sreal:  0.6734895
            dreal:  0.673489373820078
            ereal:  0.67348937382007777902
            qreal:  0.673489373820077778870999815912011





|newpage|

.. method:: dist_landau.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function function (qtf) of a random variable `X`, following an Landau distribution:

    .. math:: \text{qtf}_X(q) =  \text{no closed form}.


    The following function from `D02_Landau.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau/dreal_dist_landau_qtf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; q = 0.9;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).qtf(q)))
            sreal:  14.46212
            dreal:  14.4621219839369
            ereal:  14.462121983936860844
            qreal:  14.4621219839368608483047968004125




|newpage|

.. method:: dist_landau.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function function (isf) of a random variable `X`, following an Landau distribution:

    .. math:: \text{isf}_X(q) = \text{qtf}_X(1-q) = \text{cdf}^{-1}_X(1-q).



    The following function from `D02_Landau.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D02_Landau/dreal_dist_landau_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; q = 0.9;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).isf(q)))
            sreal:  -2.572061
            dreal:  -2.57206118155841
            ereal:  -2.5720611815584055512
            qreal:  -2.57206118155840555152737827779047



|newpage|

.. method:: dist_landau.mode()

    Returns the :ref:`mode <Dist_Mode>` of the Landau distribution. 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).mode()))
            sreal:  -1.409663
            dreal:  -1.40966334733229
            ereal:  -1.4096633473322938102
            qreal:  -1.40966334733229381008852772270152




|cr|

.. method:: dist_landau.median()

    Returns the :ref:`median <Dist_Median>`  of the Landau distribution. 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).median()))
            sreal:  0.7007203
            dreal:  0.700720467661175
            ereal:  0.70072046766117446551
            qreal:  0.700720467661174465491344559764473



|cr|

.. method:: dist_landau.mean()

    Returns `\text{NaN}` since the mean is undefined for the Landau distribution.




|cr|

.. method:: dist_landau.variance()

    Returns `\text{NaN}` since the variance is undefined for the Landau distribution.





|cr|

.. method:: dist_landau.stdev()

    Returns `\text{NaN}` since the standard deviation is undefined for the Landau distribution.





|cr|

.. method:: dist_landau.skewness()

    Returns `\text{NaN}` since the skewness is undefined for the Landau distribution.




|cr|

.. method:: dist_landau.kurtosis()

    Returns `\text{NaN}` since the kurtosis is undefined for the Landau distribution.




|cr|

.. method:: dist_landau.kurtosis_excess()

    Returns `\text{NaN}` since the kurtosis excess is undefined for the Landau distribution.




|cr|

.. method:: dist_landau.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Landau distribution:

    .. math:: \text{SupportLowerEndpoint}_X = -\infty


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).support_lower_endpoint()))
            sreal:  -∞
            dreal:  -∞
            ereal:  -inf
            qreal:  -inf




|cr|

.. method:: dist_landau.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Landau distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \infty

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).support_upper_endpoint()))
            sreal:  ∞
            dreal:  ∞
            ereal:  inf
            qreal:  inf




|cr|

.. method:: dist_landau.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Landau distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).range_lower_endpoint()))
            sreal:  -∞
            dreal:  -∞
            ereal:  -inf
            qreal:  -inf




|cr|

.. method:: dist_landau.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Landau distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_landau(mu, c).range_upper_endpoint()))
            sreal:  ∞
            dreal:  ∞
            ereal:  inf
            qreal:  inf



