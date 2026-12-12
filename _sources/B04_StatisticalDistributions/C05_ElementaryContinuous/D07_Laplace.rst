

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_laplace: 

Laplace distribution 
-------------------------------------------------------------------------------

The Laplace distribution is a continuous probability distribution  with parameters `a \in \mathbb{R}` (location), `b > 0` (scale), and the support interval `(-\infty, +\infty)`.

See also Wikipedia :cite:p:`WikipediaDis17`, MathWorld :cite:p:`WolframDis17`, BoostMath :cite:p:`BoostDis17`, :cite:t:`CharfunDis17`, :cite:t:`Ehrhardt2018` (3.9.15).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace.cs>`__. 



|cr|

.. _Ctx_LaplacePdf:

.. method:: math53.laplace_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Laplace distribution:

    .. math:: \text{pdf}(x) = \exp(- \vert x-a \vert /b)/(2b).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; x = 0.6
        >>> print('math53:', math53.laplace_pdf(a, b, x))
        >>> print(' dreal:', dreal.dist_laplace(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_laplace(a, b).pdf(x))
            math53: 0.07005839741811365
             dreal: 0.07005839741811365
               fpm: 0.07005839741811365


|cr|

.. _Ctx_LaplaceCdf:

.. method:: math53.laplace_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Laplace distribution:

    .. math:: 
        \text{cdf}(x) = \begin{cases}
            \frac{1}{2} - \frac{1}{2} \text{expm1}\left(- \frac{x-a}{b}\right) & x \geq a\\
            \frac{1}{2} \text{exp}\left(- \frac{x-a}{b}\right) & x<a.
        \end{cases}


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; x = 0.6
        >>> print('math53:', math53.laplace_cdf(a, b, x))
        >>> print(' dreal:', dreal.dist_laplace(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_laplace(a, b).cdf(x))
            math53: 0.7898248077456591
             dreal: 0.7898248077456591
               fpm: 0.7898248077456591



|cr|

.. _Ctx_LaplaceQtf:

.. method:: math53.laplace_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Laplace distribution:

    .. math::  
        \text{qtf}(q) = \begin{cases}
            a+b \: \log(2q), & q \le 0.5,\\
            a-b \: \log(2(1-q))  & q>0.5.
        \end{cases}


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; q = 0.9;
        >>> print('math53:', math53.laplace_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_laplace(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_laplace(a, b).qtf(q))
            math53: 2.8283137373023015
             dreal: 2.8283137373023015
               fpm: 2.8283137373023



|cr|

.. py:class:: ctx.dist_laplace(a, b)

    Returns an instance of the ``dist_laplace`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_laplace = mpm.dist_laplace(a=0, b=1) # create a laplace distribution with a=0 and b=1
        >>> dist_laplace.pdf(x=3) # evaluate the pdf at x=3
            mpf('0.024893534183931972')



|newpage|

.. method:: dist_laplace.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Laplace distribution:

    .. math:: \text{pdf}_X(x) = \exp(- \vert x-a \vert /b)/(2b).


    The following function from `D07_Laplace.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [-3, 0, 3], b = [1, 2, 3],  xlim = [-8.0, 12])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace/dreal_dist_laplace_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).pdf(x)))
            fpm:  0.0700583974181136
            mpm:  0.070058397418113653819637121475448498257638799185271998058403662992332500892582139
            dpm:  0.070058397418113653819637121475448498257638799185271998058403662992332500892582138
            gpm:  0.07005839741811365381963712147544849825763879918527199805840366299233250089258213885
            apm: [0.070058397418113653819637121475448498257638799185271998058403662992332500892582139 +/- 4.41e-82]
          sreal:  0.0700584
          dreal:  0.0700583974181136
          ereal:  0.070058397418113653824
          qreal:  0.0700583974181136538196371214754485
          oreal:  0.070058397418113653819637121475448498257638799185271998058403662992332501
          mreal:  0.070058397418113653819637121475448498257638799185271998058403662992332500892582139



|newpage|


.. method:: dist_laplace.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Laplace distribution:

    .. math:: 

            \text{cdf}_X(x) = \begin{cases}
                \frac{1}{2} - \frac{1}{2} \text{expm1}\left(- \frac{x-a}{b}\right) & x \geq a\\
                \frac{1}{2} \text{exp}\left(- \frac{x-a}{b}\right) & x<a.
            \end{cases}


    The following function from `D07_Laplace.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [-3, 0, 3], b = [1, 2, 3],  xlim = [-8.0, 12])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace/dreal_dist_laplace_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = -2; b = 3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).cdf(x)))
            fpm:  0.789824807745659
            mpm:  0.78982480774565903854108863557365450522708360244418400582478901102300249732225358
            dpm:  0.78982480774565903854108863557365450522708360244418400582478901102300249732225358
            gpm:  0.7898248077456590385410886355736545052270836024441840058247890110230024973222535833
            apm: [0.78982480774565903854108863557365450522708360244418400582478901102300249732225358 +/- 4.19e-81]
          sreal:  0.7898248
          dreal:  0.789824807745659
          ereal:  0.78982480774565903852
          qreal:  0.789824807745659038541088635573655
          oreal:  0.7898248077456590385410886355736545052270836024441840058247890110230025
          mreal:  0.78982480774565903854108863557365450522708360244418400582478901102300249732225358




|newpage|

.. method:: dist_laplace.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an Laplace distribution:

    .. math:: 
            \text{sf}_X(x) = \begin{cases}
                \frac{1}{2} + \frac{1}{2} \text{expm1}\left(- \frac{x-a}{b}\right) & x \geq a\\
                1 - \frac{1}{2} \text{exp}\left(- \frac{x-a}{b}\right) & x<a.
            \end{cases}


    The following function from `D07_Laplace.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [-3, 0, 3], b = [1, 2, 3],  xlim = [-8.0, 12])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace/dreal_dist_laplace_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).sf(x)))
            fpm:  0.210175192254341
            mpm:  0.21017519225434096145891136442634549477291639755581599417521098897699750267774642
            dpm:  0.21017519225434096145891136442634549477291639755581599417521098897699750267774642
            gpm:  0.2101751922543409614589113644263454947729163975558159941752109889769975026777464167
            apm: [0.21017519225434096145891136442634549477291639755581599417521098897699750267774642 +/- 3.67e-81]
          sreal:  0.2101752
          dreal:  0.210175192254341
          ereal:  0.21017519225434096148
          qreal:  0.210175192254340961458911364426345
          oreal:  0.2101751922543409614589113644263454947729163975558159941752109889769975
          mreal:  0.21017519225434096145891136442634549477291639755581599417521098897699750267774642





|newpage|

.. method:: dist_laplace.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an Laplace distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D07_Laplace.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [-3, 0, 3], b = [1, 2, 3],  xlim = [-8.0, 12])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace/dreal_dist_laplace_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).hf(x)))
            fpm:  0.333333333333333
            mpm:  0.33333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm:  0.33333333333333333333333333333333333333333333333333333333333333333333333333333332
            gpm:  0.3333333333333333333333333333333333333333333333333333333333333333333333333333333332
            apm: [0.33333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 6.50e-81]
          sreal:  0.3333333
          dreal:  0.333333333333333
          ereal:  0.33333333333333333332
          qreal:  0.333333333333333333333333333333333
          oreal:  0.33333333333333333333333333333333333333333333333333333333333333333333333
          mreal:  0.33333333333333333333333333333333333333333333333333333333333333333333333333333333




|newpage|

.. method:: dist_laplace.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an Laplace distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D07_Laplace.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [-3, 0, 3], b = [1, 2, 3],  xlim = [-8.0, 12])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace/dreal_dist_laplace_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).chf(x)))
            fpm:  1.55981384722661
            mpm:  1.5598138472266119760838987881248432347421668010269219207873466761600602886363614
            dpm:  1.5598138472266119760838987881248432347421668010269219207873466761600602886363614
            gpm:  1.559813847226611976083898788124843234742166801026921920787346676160060288636361384
            apm: [1.5598138472266119760838987881248432347421668010269219207873466761600602886363614 +/- 2.87e-80]
          sreal:  1.559814
          dreal:  1.55981384722661
          ereal:  1.559813847226611976
          qreal:  1.55981384722661197608389878812484
          oreal:  1.5598138472266119760838987881248432347421668010269219207873466761600603
          mreal:  1.5598138472266119760838987881248432347421668010269219207873466761600602886363614








|newpage|

.. method:: dist_laplace.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an Laplace distribution:

    .. math::  
            \text{qtf}_X(q) = \begin{cases}
                a+b \: \log(2q), & q \le 0.5,\\
                a-b \: \log(2(1-q))  & q>0.5.
            \end{cases}


    The following function from `D07_Laplace.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [-3, 0, 3], b = [1, 2, 3], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace/dreal_dist_laplace_qtf.*
        :width: 80 %



    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).qtf(q)))
            fpm:  2.8283137373023
            mpm:  2.8283137373023011238022779996785629185768040628055531657379436744225369631229733
            dpm:  2.8283137373023011238022779996785629185768040628055531657379436744225369631229734
            gpm:  2.828313737302301123802277999678562918576804062805553165737943674422536963122973301
            apm: [2.8283137373023011238022779996785629185768040628055531657379436744225369631229733 +/- 7.08e-80]
          sreal:  2.828313
          dreal:  2.8283137373023
          ereal:  2.828313737302301123
          qreal:  2.82831373730230112380227799967856
          oreal:  2.828313737302301123802277999678562918576804062805553165737943674422537
          mreal:  2.8283137373023011238022779996785629185768040628055531657379436744225369631229734




|newpage|

.. method:: dist_laplace.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an Laplace distribution:

    .. math::  
            \text{isf}_X(q) = \begin{cases}
                a-b \: \log(2q), & q \le 0.5,\\
                a+b \: \log(2(1-q))  & q>0.5.
            \end{cases}


    The following function from `D07_Laplace.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [-3, 0, 3], b = [1, 2, 3], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace/dreal_dist_laplace_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).isf(q)))
            fpm:  -6.8283137373023
            mpm:  -6.8283137373023011238022779996785629185768040628055531657379436744225369631229733
            dpm:  -6.8283137373023011238022779996785629185768040628055531657379436744225369631229734
            gpm:  -6.828313737302301123802277999678562918576804062805553165737943674422536963122973301
            apm: [-6.8283137373023011238022779996785629185768040628055531657379436744225369631229733 +/- 7.08e-80]
          sreal:  -6.828313
          dreal:  -6.8283137373023
          ereal:  -6.828313737302301123
          qreal:  -6.82831373730230112380227799967856
          oreal:  -6.828313737302301123802277999678562918576804062805553165737943674422537
          mreal:  -6.8283137373023011238022779996785629185768040628055531657379436744225369631229734





|newpage|

.. method:: dist_laplace.mode()

    Returns the mode of a random variable `X`, following an Laplace distribution. 

    .. math:: \text{mode}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).mode()))
            fpm:  -2
            mpm:  -2.0
            dpm:  -2
            gpm:  -2.0
            apm:  -2.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  -2
          dreal:  -2
          ereal:  -2
          qreal:  -2
          oreal:  -2
          mreal:  -2



|cr|

.. method:: dist_laplace.median()

    Returns the median of a random variable `X`, following an Laplace distribution:

    .. math:: \text{median}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).median()))
            fpm:  -2
            mpm:  -2.0
            dpm:  -2
            gpm:  -2.0
            apm:  -2.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  -2
          dreal:  -2
          ereal:  -2
          qreal:  -2
          oreal:  -2
          mreal:  -2



|cr|

.. method:: dist_laplace.mean()

    Returns the mean of a random variable `X`, following an Laplace distribution:

    .. math:: \text{mean}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).mean()))
            fpm:  -2
            mpm:  -2.0
            dpm:  -2
            gpm:  -2.0
            apm:  -2.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  -2
          dreal:  -2
          ereal:  -2
          qreal:  -2
          oreal:  -2
          mreal:  -2



|cr|

.. method:: dist_laplace.variance()

    Returns the variance of a random variable `X`, following an Laplace distribution:

    .. math:: \text{variance}_X = 2 b^2

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).variance()))
            fpm:  18
            mpm:  18.0
            dpm:  18.0
            gpm:  18.0
            apm:  18.000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  18
          dreal:  18
          ereal:  17.999999999999999998
          qreal:  18
          oreal:  18
          mreal:  18



|cr|

.. method:: dist_laplace.stdev()

    Returns the standard deviation of a random variable `X`, following an Laplace distribution:

    .. math:: \text{stdev}_X = \sqrt{2} b

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).stdev()))
            fpm:  4.24264068711928
            mpm:  4.2426406871192851464050661726290942357090156261308442195300392139721974353863211
            dpm:  4.2426406871192851464050661726290942357090156261308442195300392139721974353863211
            gpm:  4.242640687119285146405066172629094235709015626130844219530039213972197435386321119
            apm: [4.2426406871192851464050661726290942357090156261308442195300392139721974353863211 +/- 1.94e-80]
          sreal:  4.24264
          dreal:  4.24264068711929
          ereal:  4.2426406871192851463
          qreal:  4.24264068711928514640506617262909
          oreal:  4.2426406871192851464050661726290942357090156261308442195300392139721974
          mreal:  4.2426406871192851464050661726290942357090156261308442195300392139721974353863211



|cr|

.. method:: dist_laplace.skewness()

    Returns the skewness of a random variable `X`, following an Laplace distribution:

    .. math:: \text{skewness}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).skewness()))
            fpm:  0
            mpm:  0.0
            dpm:  0
            gpm:  0.0
            apm:  0
          sreal:  0
          dreal:  0
          ereal:  0
          qreal:  0
          oreal:  0
          mreal:  0


|cr|

.. method:: dist_laplace.kurtosis()

    Returns the kurtosis of a random variable `X`, following an Laplace distribution:

    .. math:: \text{kurtosis}_X = 6

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).kurtosis()))
            fpm:  6
            mpm:  6.0
            dpm:  6
            gpm:  6.0
            apm:  6.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  6
          dreal:  6
          ereal:  6
          qreal:  6
          oreal:  6
          mreal:  6


|cr|

.. method:: dist_laplace.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an Laplace distribution:

    .. math:: \text{KurtosisExcess}_X = 3

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).kurtosis_excess()))
            fpm:  3
            mpm:  3.0
            dpm:  3
            gpm:  3.0
            apm:  3.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  3
          dreal:  3
          ereal:  3
          qreal:  3
          oreal:  3
          mreal:  3


|cr|

.. method:: dist_laplace.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Laplace distribution:

    .. math:: \text{SupportLowerEndpoint}_X = \text{ctx.lowestvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).support_lower_endpoint()))
            fpm:  -INF
            mpm:  -inf
            dpm:  -Infinity
            gpm:  -inf
            apm: [+/- inf]
          sreal:  -∞
          dreal:  -∞
          ereal:  -inf
          qreal:  -inf
          oreal:  -inf
          mreal:  -INF


|cr|

.. method:: dist_laplace.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Laplace distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).support_upper_endpoint()))
            fpm:  INF
            mpm:  inf
            dpm:  Infinity
            gpm:  inf
            apm: [+/- inf]
          sreal:  ∞
          dreal:  ∞
          ereal:  inf
          qreal:  inf
          oreal:  inf
          mreal:  INF


|cr|

.. method:: dist_laplace.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Laplace distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).range_lower_endpoint()))
            fpm:  -INF
            mpm:  -inf
            dpm:  -Infinity
            gpm:  -inf
            apm: [+/- inf]
          sreal:  -∞
          dreal:  -∞
          ereal:  -inf
          qreal:  -inf
          oreal:  -inf
          mreal:  -INF


|cr|

.. method:: dist_laplace.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Laplace distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).range_upper_endpoint()))
            fpm:  INF
            mpm:  inf
            dpm:  Infinity
            gpm:  inf
            apm: [+/- inf]
          sreal:  ∞
          dreal:  ∞
          ereal:  inf
          qreal:  inf
          oreal:  inf
          mreal:  INF





|newpage|

.. method:: dist_laplace.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an Laplace distribution:

    .. math:: C_X(t) = \frac{e^{iat}}{1-b^2 t^2}.


    The following function from `D07_Laplace.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [-10.0], b = [3.0], tlim = [-2, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace/fpm_dist_laplace_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; t = 0.9; gui.setdps(35)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_laplace(a, b).c_x(t)))
            fpm:  (-0.0274067665492264, -0.117472573085428)
            mpm:  (-0.027406766549226424043024644937343876, -0.11747257308542764614383271156132179)
            dpm:  (-0.027406766549226424043024644937343876, -0.11747257308542764614383271156132178)
            gpm:  (-0.027406766549226424043024644937343876028, -0.11747257308542764614383271156132178636)
            apm: ([-0.027406766549226424043024644937343876 +/- 3.96e-37], [-0.11747257308542764614383271156132179 +/- 4.55e-36])




|newpage|

.. method:: dist_laplace.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an Laplace distribution:

    .. math:: M_X(t) =  \frac{e^{at}}{1-b^2 t^2}.


    The following function from `D07_Laplace.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [-3, 0, 3], b = [1, 2, 3], tlim = [-0.24, 0.24])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace/fpm_dist_laplace_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; t = 0.2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).m_x(t)))
            fpm:  1.04737507193069
            mpm:  1.0473750719306864074131764455434782374015326956418940623264223931654596486255527
            dpm:  1.0473750719306864074131764455434782374015326956418940623264223931654596486255527
            gpm:  1.047375071930686407413176445543478237401532695641894062326422393165459648625552725
            apm: [1.0473750719306864074131764455434782374015326956418940623264223931654596486255527 +/- 3.23e-80]




|newpage|

.. method:: dist_laplace.k_x(t, k = 0)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an Laplace distribution:

    .. math:: K_X(t) = at - \log(1-b^2 t^2.


    The following function from `D07_Laplace.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [-3, 0, 3], b = [1, 2, 3], tlim = [-0.24, 0.24])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D07_Laplace/fpm_dist_laplace_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 3; t = 0.2; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_laplace(a, b).k_x(t)))
            fpm:  0.0462871026284198
            mpm:  0.0462871026284195115325901806196690067492021710960144273425757449747834875365366668368144481
            dpm:  0.0462871026284195115325901806196690067492021710960144273425757449747834875365366668368144458
            gpm:  0.046287102628419511532590180619669006749202171096014427342575744974783487536536666836814448061
            apm: [0.046287102628419511532590180619669006749202171096014427342575744974783487536536666836814448 +/- 8.86e-91]







|newpage|

.. method:: dist_laplace.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an Laplace distribution. The moments are calculated from the cumulants.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_laplace(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: -2.0
            mpm, mu[1]: -2.0
            dpm, mu[1]: -2
            gpm, mu[1]: -2.0
            apm, mu[1]: -2.0000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[2]: 22.0
            mpm, mu[2]: 22.0
            dpm, mu[2]: 22.0
            gpm, mu[2]: 22.0
            apm, mu[2]: 22.000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[3]: -116.0
            mpm, mu[3]: -116.0
            dpm, mu[3]: -116.00
            gpm, mu[3]: -116.0
            apm, mu[3]: -116.00000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[4]: 2392.0
            mpm, mu[4]: 2392.0
            dpm, mu[4]: 2392.000
            gpm, mu[4]: 2392.0
            apm, mu[4]: 2392.0000000000000000000000000000000000000000000000000000000000000000000000000000




|newpage|

.. method:: dist_laplace.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following an Laplace distribution. The cumulants are calculated from the moments.

    .. math:: 

        \kappa_{X}(r) =\begin{cases}
        a & r = 1\\
        0 & r = 2k+1; k=0,1,\ldots\\
        b^r 2(r-1)! &  r = 2k; k=0,1,\ldots
        \end{cases}	


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_laplace(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: -2.0
            mpm, kappa[1]: -2.0
            dpm, kappa[1]: -2
            gpm, kappa[1]: -2.0
            apm, kappa[1]: -2.0000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[2]: 18.0
            mpm, kappa[2]: 18.0
            dpm, kappa[2]: 18.0
            gpm, kappa[2]: 18.0
            apm, kappa[2]: 18.000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[3]: 0
            mpm, kappa[3]: 0
            dpm, kappa[3]: 0
            gpm, kappa[3]: 0
            apm, kappa[3]: 0

            fpm, kappa[4]: 972.0
            mpm, kappa[4]: 972.0
            dpm, kappa[4]: 972.0
            gpm, kappa[4]: 972.0
            apm, kappa[4]: 972.00000000000000000000000000000000000000000000000000000000000000000000000000000









