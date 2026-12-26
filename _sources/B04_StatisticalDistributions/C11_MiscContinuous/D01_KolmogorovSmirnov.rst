

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}








Kolmogorov-Smirnov distribution (limiting form)
-------------------------------------------------------------------------------


Returns the pdf, cdf, qtf or boost class of a random variable `X`, following the limiting form of the Kolmogorov distribution with parameters `n > 0` and the support interval  `[0, \infty)`. 

    See also  :cite:t:`Ehrhardt2018` (3.9.14).

https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test

https://reference.wolfram.com/language/ref/KolmogorovSmirnovTest.html

https://www.boost.org/doc/libs/latest/libs/math/doc/html/math_toolkit/dist_ref/dists/kolmogorov_smirnov_dist.html


Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov.cs>`__. 




|cr|

.. _Ctx_KolmogorovSmirnov_Pdf:

.. method:: math53.kolmogorov_smirnov_pdf(n, x)


    Returns the pdf of the limiting form of the Kolmogorov distribution, for `x \in [0, \infty)`. 

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; x = 0.6
        >>> print('math53:', math53.kolmogorov_smirnov_pdf(n, x))
        >>> print(' dreal:', dreal.dist_kolmogorov_smirnov(n).pdf(x))
            math53: 0.0358361187424293
             dreal: 0.0358361187424293



|cr|

.. _Ctx_KolmogorovSmirnov_Cdf:

.. method:: math53.kolmogorov_smirnov_cdf(n, x)

    Returns `\displaystyle \mathrm{KF}(x) = 1-2\sum_{k=1}^{\infty}(-1)^k e^{-2k^2x^2}`, the CDF of the limiting form of the Kolmogorov distribution, for `x \in [0, \infty)`. 




    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; x = 0.6
        >>> print('math53:', math53.kolmogorov_smirnov_cdf(n, x))
        >>> print(' dreal:', dreal.dist_kolmogorov_smirnov(n).cdf(x))
            math53: 0.9985068283838681
             dreal: 0.9985068283838681



|cr|

.. _Ctx_KolmogorovSmirnov_Qtf:

.. method:: math53.kolmogorov_smirnov_qtf(n, q)


    Returns `\mathrm{KF}^{-1}(x)`, the functional inverse of the CDF of the Kolmogorov distribution (limiting form), ie `\mathrm{KF}(\mathrm{KF}^{-1}(x)) = x`.


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; q = 0.9
        >>> print('math53:', math53.kolmogorov_smirnov_qtf(n, q))
        >>> print(' dreal:', dreal.dist_kolmogorov_smirnov(n).qtf(q))
            math53: 0.387014677943213
             dreal: 0.387014677943213




|cr|

.. py:class:: ctx.dist_kolmogorov_smirnov(n)

    Returns an instance of the ``dist_kolmogorov_smirnov`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_kolmogorov_smirnov = dreal.dist_kolmogorov_smirnov(n=10) # create a Kolmogorov-Smirnov distribution with n degrees of freedom
        >>> dist_kolmogorov_smirnov.pdf(x=0.6) # evaluate the pdf at x=0.6
            0.0358361187424293






|newpage|

.. method:: dist_kolmogorov_smirnov.pdf(x)

    Returns `\text{pdf}(x)`, the value of the probability density function of the Kolmogorov distribution (limiting form). 


    The following function from `D01_KolmogorovSmirnov.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov/dreal_dist_kolmogorov_smirnov_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).pdf(x)))
            sreal:  0.03583611
            dreal:  0.0358361187424293
            ereal:  0.0358361187424292771
            qreal:  0.0358361187424292771075169177078998





|newpage|

.. method:: dist_kolmogorov_smirnov.cdf(x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function of the Kolmogorov distribution (limiting form).



    The following function from `D01_KolmogorovSmirnov.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov/dreal_dist_kolmogorov_smirnov_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).cdf(x)))
            sreal:  0.9985068
            dreal:  0.998506828383868
            ereal:  0.9985068283838680093
            qreal:  0.998506828383868009311327394347699






|newpage|

.. method:: dist_kolmogorov_smirnov.sf(x)

    Returns `\text{sf}(x)`, the value of the survival function (:ref:`Sf <Dist_Sf>`) of the Kolmogorov distribution (limiting form). 


    The following function from `D01_KolmogorovSmirnov.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov/dreal_dist_kolmogorov_smirnov_sf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).sf(x)))
            sreal:  0.001493171
            dreal:  0.00149317161613199
            ereal:  0.0014931716161319906877
            qreal:  0.00149317161613199068867260565230068



|newpage|

.. method:: dist_kolmogorov_smirnov.hf(x)

    Returns `\text{hazard}(x)`, the value of the hazard function (:ref:`Hf <Dist_Hf>`) of the Kolmogorov distribution (limiting form). 


    The following function from `D01_KolmogorovSmirnov.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov/dreal_dist_kolmogorov_smirnov_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).hf(x)))
            sreal:  24
            dreal:  23.9999999700379
            ereal:  23.99999997003793876
            qreal:  23.9999999700379387491177003134502



|newpage|

.. method:: dist_kolmogorov_smirnov.chf(x)

    Returns `\text{chf}(x)`, the value of the cumulative hazard function (:ref:`Chf <Dist_Chf>`) of the Kolmogorov distribution (limiting form). 


    The following function from `D01_KolmogorovSmirnov.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov/dreal_dist_kolmogorov_smirnov_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; x = 0.6
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).chf(x)))
            sreal:  6.506853
            dreal:  6.50685281985619
            ereal:  6.5068528198561944309
            qreal:  6.5068528198561944300917693936513



|newpage|

.. method:: dist_kolmogorov_smirnov.qtf(q)

    Returns `\text{qtf}(q)`, the value of the quantile function of the Kolmogorov distribution (limiting form).  


    The following function from `D01_KolmogorovSmirnov.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov/dreal_dist_kolmogorov_smirnov_qtf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; q = 0.9
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).qtf(q)))
            sreal:  0.3870147
            dreal:  0.387014677943213
            ereal:  0.38701467794321296742
            qreal:  0.387014677943212967368707355625415


|newpage|

.. method:: dist_kolmogorov_smirnov.isf(q)

    Returns `\text{isf}(q)`, the value of the inverse survival function (:ref:`Isf <Dist_Isf>`) of the Kolmogorov distribution (limiting form). 



    The following function from `D01_KolmogorovSmirnov.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C11_MiscContinuous/D01_KolmogorovSmirnov/dreal_dist_kolmogorov_smirnov_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; q = 0.9
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).isf(q)))
            sreal:  0.1806208
            dreal:  0.180620845633121
            ereal:  0.18062084563312107953
            qreal:  0.180620845633121079524735643528067




|cr|

.. method:: dist_kolmogorov_smirnov.mode()

    Returns the :ref:`mode <Dist_Mode>` of the Kolmogorov distribution (limiting form). 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).mode()))
            sreal:  0.2325395
            dreal:  0.232575373785662
            ereal:  0.23257537349797024228
            qreal:  0.232575373497535031769592941099705




|cr|

.. method:: dist_kolmogorov_smirnov.median()

    Returns the :ref:`median <Dist_Median>`  of the Kolmogorov distribution (limiting form). 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).median()))
            sreal:  0.2617018
            dreal:  0.261701736572317
            ereal:  0.26170173657231684283
            qreal:  0.261701736572316842831198435795833



|cr|

.. method:: dist_kolmogorov_smirnov.mean()

    Returns the  :ref:`mean <Dist_Mean>` (expected value) of the Kolmogorov distribution (limiting form). 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).mean()))
            sreal:  0.2747169
            dreal:  0.274716914197187
            ereal:  0.27471691419718738151
            qreal:  0.274716914197187381492880930910008



|cr|

.. method:: dist_kolmogorov_smirnov.variance()

    Returns the :ref:`variance <Dist_Variance>` of the Kolmogorov distribution (limiting form). 



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).variance()))
            sreal:  0.006777322
            dreal:  0.00677732039638651
            ereal:  0.0067773203963865079291
            qreal:  0.00677732039638650793780797029419306




|cr|

.. method:: dist_kolmogorov_smirnov.stdev()

    Returns the :ref:`standard deviation <Dist_Stdev>` of the Kolmogorov distribution (limiting form). 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).stdev()))
            sreal:  0.0823245
            dreal:  0.0823244823633074
            ereal:  0.082324482363307380403
            qreal:  0.0823244823633073804571021631183266




|cr|

.. method:: dist_kolmogorov_smirnov.skewness()

    Returns the :ref:`skewness <Dist_Skewness>` of the Kolmogorov distribution (limiting form). 



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).skewness()))
            sreal:  0.8604215
            dreal:  0.860426137143669
            ereal:  0.86042613714366826706
            qreal:  0.860426137143668255866718368517297



|cr|

.. method:: dist_kolmogorov_smirnov.kurtosis()

    Returns the 'proper' :ref:`kurtosis <Dist_Kurtosis>` (normalized fourth moment) of the Kolmogorov distribution (limiting form). 



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).kurtosis()))
            sreal:  3.881641
            dreal:  3.88161896791055
            ereal:  3.8816189679105235803
            qreal:  3.88161896791052367040155383043281




|cr|

.. method:: dist_kolmogorov_smirnov.kurtosis_excess()

    Returns the :ref:`kurtosis excess <Dist_KurtosisExcess>` of the Kolmogorov distribution (limiting form). 


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).kurtosis_excess()
            sreal:  0.8816411
            dreal:  0.881618967910554
            ereal:  0.88161896791052358027
            qreal:  0.881618967910523670401553830432809




|cr|

.. method:: dist_kolmogorov_smirnov.support_lower_endpoint()

    Returns the :ref:`support <Dist_Support_Lower_Endpoint>` of the Kolmogorov distribution (limiting form) as a tuple (left, right).



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).support_lower_endpoint()))
            sreal:  0
            dreal:  0
            ereal:  0
            qreal:  0




|cr|

.. method:: dist_kolmogorov_smirnov.support_upper_endpoint()

    Returns the :ref:`support <Dist_Support_Upper_Endpoint>` of the Kolmogorov distribution (limiting form) as a tuple (left, right).


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).support_upper_endpoint()))
            sreal:  3.402823E+38
            dreal:  1.79769313486232E+308
            ereal:  1.189731495357231765e+4932
            qreal:  1.18973149535723176508575932662801e+4932




|cr|

.. method:: dist_kolmogorov_smirnov.range_lower_endpoint()

    Returns the valid :ref:`range <Dist_Range_Lower_Endpoint>` of the Kolmogorov distribution (limiting form) as a tuple (left, right).


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).range_lower_endpoint()))
            sreal:  0
            dreal:  0
            ereal:  0
            qreal:  0




|cr|

.. method:: dist_kolmogorov_smirnov.range_upper_endpoint()

    Returns the valid :ref:`range <Dist_Range_Upper_Endpoint>` of the Kolmogorov distribution (limiting form) as a tuple (left, right).



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10
        >>> for ctx in [sreal, dreal, ereal, qreal]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kolmogorov_smirnov(n).range_upper_endpoint()))
            sreal:  3.402823E+38
            dreal:  1.79769313486232E+308
            ereal:  1.189731495357231765e+4932
            qreal:  1.18973149535723176508575932662801e+4932
















