

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}





|newpage|




Map-Airy distribution
-------------------------------------------------------------------------------


The Map-Airy distribution (or Airy distribution of the ’Map’-type) is a stable distribution (see Wikipedia :cite:p:`WikipediaDis94`) with the shape parameters `\alpha = 3/2, \beta = 1`, which describes the probability distribution of the area under a Brownian excursion over a unit interval. For simplicity of numerical computation, this paper evaluates as follows assuming location parameter `\mu = 0`, scale parameter `c = 1 / \sqrt[3]{18}`, i.e. `p(x) = p(x; \alpha = 3/2, \beta = 1, \mu = 0, c = 1 / \sqrt[3]{18})`. The Map-Airy distribution is linear with respect to the location parameter `\mu` and scale parameter `c`.

.. math:: p(x_1; \mu_1, c_1) = p \left(x :=  \frac{x_1 - \mu_1}{c_1}; \mu:=0, c := 1  \right) \cdot \frac{1}{c_1}.

The support interval is `(-\infty,+\infty)` :


!!! The following references need to be updated: !!!



See also: https://www.boost.org/doc/libs/1_89_0/libs/math/doc/html/math_toolkit/dist_ref/dists/mapairy_dist.html

See also: https://mathworld.wolfram.com/Map-AiryDistribution.html



Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry.cs>`__. 






|cr|

.. _Ctx_MapAiry_Pdf:

.. method:: math53.mapairy_pdf(mu, c, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the MapAiry distribution:

    Boost:

    .. math:: \text{pdf}(x) = 2 e^{-2x^3 / 3}  \left( x \text{Ai}(x^2) - \text{Ai}'(x^2)\right).

    Wolfram:

    .. math:: \text{pdf}(x) = 2 e^{2x^3 / 3}  \left( -x \text{Ai}(x^2) - \text{Ai}'(x^2)\right).


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> print('math53:', math53.mapairy_pdf(mu, c, x))
        >>> print(' dreal:', dreal.dist_mapairy(mu, c).pdf(x))
            math53: 0.05059583000630417
             dreal: 0.05059583000630417



|cr|

.. _Ctx_MapAiry_Cdf:

.. method:: math53.mapairy_cdf(mu, c, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the MapAiry distribution:

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> print('math53:', math53.mapairy_cdf(mu, c, x))
        >>> print(' dreal:', dreal.dist_mapairy(mu, c).cdf(x))
            math53: 0.8158030294189841
             dreal: 0.8158030294189841



|cr|

.. _Ctx_MapAiry_Qtf:

.. method:: math53.mapairy_qtf(mu, c, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the MapAiry distribution:


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; q = 0.9;
        >>> print('math53:', math53.mapairy_qtf(mu, c, q))
        >>> print(' dreal:', dreal.dist_mapairy(mu, c).qtf(q))
            math53: 3.0060395203971986
             dreal: 3.0060395203971986


|cr|


.. py:class:: ctx.dist_mapairy(mu, c)

    Returns an instance of the ``dist_mapairy`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_mapairy = dreal.dist_mapairy(10, 5) # create a Map-Airy distribution
        >>> dist_mapairy.pdf(x=0.6) # evaluate the pdf at x=0.6
            0.04618944612374579




|newpage|

.. method:: dist_mapairy.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Map-Airy distribution:

    .. math::
        :nowrap:

        \begin{eqnarray}
        \text{pdf}_X(x)  & = & \frac{1}{\pi} \int_{0}^{\infty} \Re \left ( e^{-itx} C_X(t) \right ) \mathrm{d} t.  \\
        & = & \frac{1}{\pi c} \int_{0}^{\infty} e^{-t} \cos \left ( t \left( \frac{x-\mu}{c} \right) + \frac{2t}{\pi} \log \left( \frac{t}{c} \right)  \right ) \mathrm{d} t., 
        \end{eqnarray}

    where `\Re (z)` denotes the real part of `z`.


    The following function from `D04_MapAiry.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry/dreal_dist_mapairy_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).pdf(x)))
            sreal:  0.05059583
            dreal:  0.0505958300063042
            ereal:  0.050595830006304165835
            qreal:  0.0505958300063041658343719769743906






|newpage|

.. method:: dist_mapairy.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Map-Airy distribution:

    .. math:: \text{cdf}_X(x) =\frac{1}{2} -  \frac{1}{\pi} \int_{0}^{\infty} \Im \left (    \frac{  e^{-itx} C_X(t)}{t}  \right ) \mathrm{d} t,

    where `\Im (z)` denotes the imaginary part of `z`.


    The following function from `D04_MapAiry.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry/dreal_dist_mapairy_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).cdf(x)))
            sreal:  0.8158031
            dreal:  0.815803029418984
            ereal:  0.81580302941898406009
            qreal:  0.815803029418984060112492565010064




|newpage|

.. method:: dist_mapairy.sf(x)

    Returns `\text{sf}_X(x)`, the survival function function (sf) of a random variable `X`, following an Map-Airy distribution:

    .. math:: \text{sf}_X(x) = 1 - \text{cdf}_X(x) = \int_{x}^{\infty} \text{pdf}_X(x) \mathrm{d} t.


    The following function from `D04_MapAiry.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry/dreal_dist_mapairy_sf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).sf(x)))
            sreal:  0.184197
            dreal:  0.184196970581016
            ereal:  0.18419697058101593988
            qreal:  0.184196970581015939887507434989936





|newpage|

.. method:: dist_mapairy.hf(x)

    Returns `\text{hazard}(x)`, the value of the hazard function (:ref:`Hf <Dist_Hf>`) of the Map-Airy distribution. 


    The following function from `D04_MapAiry.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry/dreal_dist_mapairy_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).hf(x)))
            sreal:  0.2746833
            dreal:  0.274683290646468
            ereal:  0.27468329064646826465
            qreal:  0.274683290646468264640948428435534



|newpage|

.. method:: dist_mapairy.chf(x)

    Returns `\text{chf}(x)`, the value of the cumulative hazard function (:ref:`Chf <Dist_Chf>`) of the Map-Airy distribution. 


    The following function from `D04_MapAiry.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry/dreal_dist_mapairy_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).chf(x)))
            sreal:  1.69175
            dreal:  1.69174960165331
            ereal:  1.6917496016533072728
            qreal:  1.69174960165330727281719216667417





|newpage|

.. method:: dist_mapairy.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function function (qtf) of a random variable `X`, following an Map-Airy distribution:

    .. math:: \text{qtf}_X(q) =  \text{no closed form}.


    The following function from `D04_MapAiry.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry/dreal_dist_mapairy_qtf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; q = 0.9;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).qtf(q)))
            sreal:  3.006038
            dreal:  3.0060395203972
            ereal:  3.0060395203971981616
            qreal:  3.00603952039719816277733006746257




|newpage|

.. method:: dist_mapairy.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function function (isf) of a random variable `X`, following an Map-Airy distribution:

    .. math:: \text{isf}_X(q) = \text{qtf}_X(1-q) = \text{cdf}^{-1}_X(1-q).



    The following function from `D04_MapAiry.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D04_MapAiry/dreal_dist_mapairy_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1; q = 0.9;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).isf(q)))
            sreal:  -6.395595
            dreal:  -6.39559514044254
            ereal:  -6.395595140442535484
            qreal:  -6.39559514044253548496175790359977



|newpage|

.. method:: dist_mapairy.mode()

    Returns the :ref:`mode <Dist_Mode>` of the Map-Airy distribution. 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).mode()))
            sreal:  -3.939333
            dreal:  -3.93933326938554
            ereal:  -3.9393332693855384388
            qreal:  -3.93933326938553843902500016863611




|cr|

.. method:: dist_mapairy.median()

    Returns the :ref:`median <Dist_Median>`  of the Map-Airy distribution. 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1;
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).median()))
            sreal:  -3.005092
            dreal:  -3.00509243945555
            ereal:  -3.0050924394555463119
            qreal:  -3.00509243945554631196570412183941



|cr|

.. method:: dist_mapairy.mean()

    Returns `\text{NaN}` since the mean is undefined for the Map-Airy distribution.




|cr|

.. method:: dist_mapairy.variance()

    Returns `\text{NaN}` since the variance is undefined for the Map-Airy distribution.





|cr|

.. method:: dist_mapairy.stdev()

    Returns `\text{NaN}` since the standard deviation is undefined for the Map-Airy distribution.





|cr|

.. method:: dist_mapairy.skewness()

    Returns `\text{NaN}` since the skewness is undefined for the Map-Airy distribution.




|cr|

.. method:: dist_mapairy.kurtosis()

    Returns `\text{NaN}` since the kurtosis is undefined for the Map-Airy distribution.




|cr|

.. method:: dist_mapairy.kurtosis_excess()

    Returns `\text{NaN}` since the kurtosis excess is undefined for the Map-Airy distribution.




|cr|

.. method:: dist_mapairy.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Map-Airy distribution:

    .. math:: \text{SupportLowerEndpoint}_X = -\infty


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).support_lower_endpoint()))
            sreal:  -∞
            dreal:  -∞
            ereal:  -inf
            qreal:  -inf




|cr|

.. method:: dist_mapairy.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Map-Airy distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \infty

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).support_upper_endpoint()))
            sreal:  ∞
            dreal:  ∞
            ereal:  inf
            qreal:  inf




|cr|

.. method:: dist_mapairy.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Map-Airy distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).range_lower_endpoint()))
            sreal:  -∞
            dreal:  -∞
            ereal:  -inf
            qreal:  -inf




|cr|

.. method:: dist_mapairy.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Map-Airy distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = -1.5; c = 2.1
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_mapairy(mu, c).range_upper_endpoint()))
            sreal:  ∞
            dreal:  ∞
            ereal:  inf
            qreal:  inf



