

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_logistic: 

Logistic distribution 
-------------------------------------------------------------------------------


The logistic distribution is a continuous probability distribution  with parameters `a \in \mathbb{R}` (location), `b > 0` (scale), and the support interval `(-\infty, +\infty)`.

See also Wikipedia :cite:p:`WikipediaDis18`, MathWorld :cite:p:`WolframDis18`, BoostMath :cite:p:`BoostDis18`, :cite:t:`Ehrhardt2018` (3.9.18).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic.cs>`__. 




|cr|

.. _Ctx_LogisticPdf:

.. method:: math53.logistic_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the logistic distribution:

    .. math:: \text{pdf}(x) = \frac{1}{b} \frac{\exp \left(-\frac{x-a}{b}\right)}{\left(1+\exp \left(-\frac{x-a}{b}\right)\right)^2}.


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = -1.6
        >>> print('math53:', math53.logistic_pdf(a,b,x))
        >>> print(' dreal:', dreal.dist_logistic(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_logistic(a, b).pdf(x))
            math53: 0.12222915584537292
             dreal: 0.12222915584537293
               fpm: 0.12222915584537293


|cr|

.. _Ctx_LogisticCdf:

.. method:: math53.logistic_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the logistic distribution:

    .. math:: \text{cdf}(x) = \frac{1}{1+\exp \left(-\frac{x-a}{b}\right)}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = -1.6
        >>> print('math53:', math53.logistic_cdf(a,b,x))
        >>> print(' dreal:', dreal.dist_logistic(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_logistic(a, b).cdf(x))
            math53: 0.425557483188341
             dreal: 0.425557483188341
               fpm: 0.425557483188341



|cr|

.. _Ctx_LogisticQtf:

.. method:: math53.logistic_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the logistic distribution:

    .. math::  \text{qtf}(q) =  a + b \: \log\left( \frac{q}{1-q} \right).


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; q = 0.9;
        >>> print('math53:', math53.logistic_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_logistic(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_logistic(a, b).qtf(q))
            math53: 3.394449154672439
             dreal: 3.394449154672439
               fpm: 3.39444915467244



|newpage|


.. py:class:: ctx.dist_logistic(a, b)

    Returns an instance of the ``dist_logistic`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_logistic = mpm.dist_logistic(a=-1, b=2) # create a logistic distribution with a=-1 and b=2
        >>> dist_logistic.pdf(x=-1.6) # evaluate the pdf at x=-1.6
            mpf('0.12222915584537293')




|cr|

.. method:: dist_logistic.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an logistic distribution:

    .. math:: \text{pdf}_X(x) = \frac{1}{b} \frac{\exp \left(-\frac{x-a}{b}\right)}{\left(1+\exp \left(-\frac{x-a}{b}\right)\right)^2}.


    The following function from `D08_Logistic.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [-1, 1.5, 5], b = [2, 3, 4],  xlim = [-15.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic/dreal_dist_logistic_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).pdf(x)))
            fpm:  0.228784240456657
            mpm:  0.22878424045665730078434039535544166693674599545543819731356120264591535594448141
            dpm:  0.22878424045665730078434039535544166693674599545543819731356120264591535594448140
            gpm:  0.228784240456657300784340395355441666936745995455438197313561202645915355944481409
            apm: [0.22878424045665730078434039535544166693674599545543819731356120264591535594448141 +/- 2.82e-81]
          sreal:  0.2287842
          dreal:  0.228784240456657
          ereal:  0.22878424045665730078
          qreal:  0.228784240456657300784340395355442
          oreal:  0.22878424045665730078434039535544166693674599545543819731356120264591536
          mreal:  0.22878424045665730078434039535544166693674599545543819731356120264591535594448141



|newpage|


.. method:: dist_logistic.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an logistic distribution:

    .. math:: \text{cdf}_X(x) = \frac{1}{1+\exp \left(-\frac{x-a}{b}\right)}.


    The following function from `D08_Logistic.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [-1, 1.5, 5], b = [2, 3, 4],  xlim = [-15.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic/dreal_dist_logistic_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).cdf(x)))
            fpm:  0.645656306225795
            mpm:  0.6456563062257954529091106364118829640767984024588060872071562097990958292039168
            dpm:  0.64565630622579545290911063641188296407679840245880608720715620979909582920391679
            gpm:  0.645656306225795452909110636411882964076798402458806087207156209799095829203916798
            apm: [0.64565630622579545290911063641188296407679840245880608720715620979909582920391680 +/- 4.80e-81]
          sreal:  0.6456563
          dreal:  0.645656306225795
          ereal:  0.6456563062257954529
          qreal:  0.645656306225795452909110636411883
          oreal:  0.64565630622579545290911063641188296407679840245880608720715620979909583
          mreal:  0.6456563062257954529091106364118829640767984024588060872071562097990958292039168





|newpage|

.. method:: dist_logistic.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an logistic distribution:

    .. math:: \text{sf}_X(x) = \frac{1}{1+\exp \left(\frac{x-a}{b}\right)}.


    The following function from `D08_Logistic.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [-1, 1.5, 5], b = [2, 3, 4],  xlim = [-15.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic/dreal_dist_logistic_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).sf(x)))
            fpm:  0.354343693774205
            mpm:  0.3543436937742045470908893635881170359232015975411939127928437902009041707960832
            dpm:  0.35434369377420454709088936358811703592320159754119391279284379020090417079608321
            gpm:  0.3543436937742045470908893635881170359232015975411939127928437902009041707960832025
            apm: [0.35434369377420454709088936358811703592320159754119391279284379020090417079608320 +/- 3.05e-81]
          sreal:  0.3543437
          dreal:  0.354343693774205
          ereal:  0.3543436937742045471
          qreal:  0.354343693774204547090889363588117
          oreal:  0.35434369377420454709088936358811703592320159754119391279284379020090417
          mreal:  0.3543436937742045470908893635881170359232015975411939127928437902009041707960832





|newpage|

.. method:: dist_logistic.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D08_Logistic.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [-1, 1.5, 5], b = [2, 3, 4],  xlim = [-15.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic/dreal_dist_logistic_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).hf(x)))
            fpm:  0.645656306225795
            mpm:  0.6456563062257954529091106364118829640767984024588060872071562097990958292039168
            dpm:  0.64565630622579545290911063641188296407679840245880608720715620979909582920391676
            gpm:  0.6456563062257954529091106364118829640767984024588060872071562097990958292039167969
            apm: [0.6456563062257954529091106364118829640767984024588060872071562097990958292039168 +/- 1.02e-80]
          sreal:  0.6456563
          dreal:  0.645656306225795
          ereal:  0.64565630622579545285
          qreal:  0.645656306225795452909110636411883
          oreal:  0.64565630622579545290911063641188296407679840245880608720715620979909583
          mreal:  0.6456563062257954529091106364118829640767984024588060872071562097990958292039168




|newpage|

.. method:: dist_logistic.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D08_Logistic.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [-1, 1.5, 5], b = [2, 3, 4],  xlim = [-15.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic/dreal_dist_logistic_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).chf(x)))
            fpm:  1.03748795048589
            mpm:  1.0374879504858856264513401532202476931981130233116905194522353644985003406896155
            dpm:  1.0374879504858856264513401532202476931981130233116905194522353644985003406896155
            gpm:  1.037487950485885626451340153220247693198113023311690519452235364498500340689615534
            apm: [1.0374879504858856264513401532202476931981130233116905194522353644985003406896155 +/- 3.87e-80]
          sreal:  1.037488
          dreal:  1.03748795048589
          ereal:  1.0374879504858856265
          qreal:  1.03748795048588562645134015322025
          oreal:  1.0374879504858856264513401532202476931981130233116905194522353644985004
          mreal:  1.0374879504858856264513401532202476931981130233116905194522353644985003406896155







|newpage|

.. method:: dist_logistic.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an logistic distribution:

    .. math:: \text{qtf}_X(q) =  a + b \: \log\left( \frac{q}{1-q} \right).


    The following function from `D08_Logistic.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [-1, 1.5, 5], b = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic/dreal_dist_logistic_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).qtf(q)))
            fpm:  2.19722457733622
            mpm:  2.1972245773362193827904904738450514092949811156454989034693886672749885864372179
            dpm:  2.1972245773362193827904904738450514092949811156454989034693886672749885864372179
            gpm:  2.197224577336219382790490473845051409294981115645498903469388667274988586437217936
            apm: [2.1972245773362193827904904738450514092949811156454989034693886672749885864372179 +/- 4.12e-80]
          sreal:  2.197224
          dreal:  2.19722457733622
          ereal:  2.1972245773362193827
          qreal:  2.19722457733621938279049047384505
          oreal:  2.1972245773362193827904904738450514092949811156454989034693886672749885
          mreal:  2.197224577336219382790490473845051409294981115645498903469388667274988586437218




|newpage|

.. method:: dist_logistic.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an logistic distribution:

    .. math:: \text{isf}_X(q) =  a - b \: \log\left( \frac{q}{1-q} \right).


    The following function from `D08_Logistic.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [-1, 1.5, 5], b = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic/dreal_dist_logistic_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).isf(q)))
            fpm:  -2.19722457733622
            mpm:  -2.1972245773362193827904904738450514092949811156454989034693886672749885864372179
            dpm:  -2.1972245773362193827904904738450514092949811156454989034693886672749885864372179
            gpm:  -2.197224577336219382790490473845051409294981115645498903469388667274988586437217936
            apm: [-2.1972245773362193827904904738450514092949811156454989034693886672749885864372179 +/- 4.12e-80]
          sreal:  -2.197224
          dreal:  -2.19722457733622
          ereal:  -2.1972245773362193827
          qreal:  -2.19722457733621938279049047384505
          oreal:  -2.1972245773362193827904904738450514092949811156454989034693886672749885
          mreal:  -2.197224577336219382790490473845051409294981115645498903469388667274988586437218








|newpage|

.. method:: dist_logistic.mode()

    Returns the mode of a random variable `X`, following an Gumbel distribution. 

    .. math:: \text{mode}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).mode()))
            fpm:  5
            mpm:  5.0
            dpm:  5
            gpm:  5.0
            apm:  5.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  5
          dreal:  5
          ereal:  5
          qreal:  5
          oreal:  5
          mreal:  5



|cr|

.. method:: dist_logistic.median()

    Returns the median of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{median}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).median()))
            fpm:  5
            mpm:  5.0
            dpm:  5
            gpm:  5.0
            apm:  5.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  5
          dreal:  5
          ereal:  5
          qreal:  5
          oreal:  5
          mreal:  5



|cr|

.. method:: dist_logistic.mean()

    Returns the mean of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{mean}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).mean()))
            fpm:  5
            mpm:  5.0
            dpm:  5
            gpm:  5.0
            apm:  5.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  5
          dreal:  5
          ereal:  5
          qreal:  5
          oreal:  5
          mreal:  5



|cr|

.. method:: dist_logistic.variance()

    Returns the variance of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{variance}_X = \frac{b^2 \pi^2}{3}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).variance()))
            fpm:  3.28986813369645
            mpm:  3.2898681336964528729448303332920503784378998024135968754711164587400149408064017
            dpm:  3.2898681336964528729448303332920503784378998024135968754711164587400149408064019
            gpm:  3.289868133696452872944830333292050378437899802413596875471116458740014940806401813
            apm: [3.2898681336964528729448303332920503784378998024135968754711164587400149408064017 +/- 5.61e-80]
          sreal:  3.289868
          dreal:  3.28986813369645
          ereal:  3.2898681336964528731
          qreal:  3.28986813369645287294483033329205
          oreal:  3.2898681336964528729448303332920503784378998024135968754711164587400149
          mreal:  3.2898681336964528729448303332920503784378998024135968754711164587400149408064017



|cr|

.. method:: dist_logistic.stdev()

    Returns the standard deviation of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{stdev}_X = \frac{b \pi}{\sqrt{3}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).stdev()))
            fpm:  1.81379936423422
            mpm:  1.8137993642342178505940782576421557322840662480927405755698849353881231811263539
            dpm:  1.8137993642342178505940782576421557322840662480927405755698849353881231811263539
            gpm:  1.813799364234217850594078257642155732284066248092740575569884935388123181126353902
            apm: [1.8137993642342178505940782576421557322840662480927405755698849353881231811263539 +/- 2.69e-80]
          sreal:  1.813799
          dreal:  1.81379936423422
          ereal:  1.8137993642342178506
          qreal:  1.81379936423421785059407825764216
          oreal:  1.8137993642342178505940782576421557322840662480927405755698849353881232
          mreal:  1.8137993642342178505940782576421557322840662480927405755698849353881231811263539



|cr|

.. method:: dist_logistic.skewness()

    Returns the skewness of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{skewness}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).skewness()))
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

.. method:: dist_logistic.kurtosis()

    Returns the kurtosis of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{kurtosis}_X = \frac{21}{5}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).kurtosis()))
            fpm:  4.2
            mpm:  4.2
            dpm:  4.1999999999999999999999999999999999999999999999999999999999999999999999999999996
            gpm:  4.199999999999999999999999999999999999999999999999999999999999999999999999999999782
            apm: [4.200000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.19e-79]
          sreal:  4.2
          dreal:  4.2
          ereal:  4.1999999999999999998
          qreal:  4.2
          oreal:  4.2
          mreal:  4.2


|cr|

.. method:: dist_logistic.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{KurtosisExcess}_X =  \frac{6}{5}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).kurtosis_excess()))
            fpm:  1.2
            mpm:  1.2
            dpm:  1.1999999999999999999999999999999999999999999999999999999999999999999999999999996
            gpm:  1.199999999999999999999999999999999999999999999999999999999999999999999999999999785
            apm: [1.200000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.17e-79]
          sreal:  1.2
          dreal:  1.2
          ereal:  1.2
          qreal:  1.2
          oreal:  1.2
          mreal:  1.2


|cr|

.. method:: dist_logistic.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{SupportLowerEndpoint}_X = \text{ctx.lowestvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).support_lower_endpoint()))
            fpm:  -1.79769313486232E+308
            mpm:  -2.09857871646738769240435811688383907063809796547335262778665e+323228496
            dpm:  -9E+999999999999999999
            gpm:  -2.09857871646738769240435811688383907063809796547335262778664002e+323228496
            apm: [-2.09857871646738769240435811688383907063809796547335262778665e+323228496 +/- 4.11e+323228436]
          sreal:  -3.402823E+38
          dreal:  -1.79769313486232E+308
          ereal:  -1.189731495357231765e+4932
          qreal:  -1.18973149535723176508575932662801e+4932
          oreal:  -1.6113257174857604736195721184520050106440238745496695174763712504960718e+78913
          mreal:  -1.04928935823369384620217905844191953531904898273667631389332E+323228496


|cr|

.. method:: dist_logistic.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).support_upper_endpoint()))
            fpm:  1.79769313486232E+308
            mpm:  2.09857871646738769240435811688383907063809796547335262778665e+323228496
            dpm:  9E+999999999999999999
            gpm:  2.09857871646738769240435811688383907063809796547335262778664002e+323228496
            apm: [2.09857871646738769240435811688383907063809796547335262778665e+323228496 +/- 4.11e+323228436]
          sreal:  3.402823E+38
          dreal:  1.79769313486232E+308
          ereal:  1.189731495357231765e+4932
          qreal:  1.18973149535723176508575932662801e+4932
          oreal:  1.6113257174857604736195721184520050106440238745496695174763712504960718e+78913
          mreal:  1.04928935823369384620217905844191953531904898273667631389332E+323228496


|cr|

.. method:: dist_logistic.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).range_lower_endpoint()))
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

.. method:: dist_logistic.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).range_upper_endpoint()))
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

.. method:: dist_logistic.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an logistic distribution:

    .. math::  C_X(t) = e^{ita} \frac{\pi b t}{\sinh(\pi b t)}.


    The following function from `D08_Logistic.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [15], b = [2.0], tlim = [-1.2, 1.2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic/fpm_dist_logistic_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; t = 0.9; gui.setdps(35)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_logistic(a, b).c_x(t)))
            fpm:  (-0.0707731458227468, -0.328198577725249)
            mpm:  (-0.070773145822746796167982528614506801, -0.32819857772524897894716963279305447)
            dpm:  (-0.070773145822746796167982528614506798, -0.32819857772524897894716963279305446)
            gpm:  (-0.070773145822746796167982528614506800934, -0.32819857772524897894716963279305447385)
            apm: ([-0.07077314582274679616798252861450680 +/- 7.27e-36], [-0.32819857772524897894716963279305447 +/- 9.07e-36])




|newpage|

.. method:: dist_logistic.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an logistic distribution:

    .. math:: M_X(t) =  e^{ta} B(1-bt, 1+bt), \quad t \in (-1/b, 1/b),

    where `B(x, y)` is the beta function.


    The following function from `D08_Logistic.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [0.5, 1.5, 3], b = [2, 3, 4], tlim = [-.24, 0.24], ylim = [0.5, 4])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic/fpm_dist_logistic_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; t = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).m_x(t)))
            fpm:  823.635745557192
            mpm:  823.63574555719205111637374201872077443323727549034377527383208883902595324322836
            dpm:  823.63574555719205111637374201872077443323727549034377527383208883902595324322836
            gpm:  823.6357455571920511163737420187207744332372754903437752738320888390259532432283626
            apm: [823.6357455571920511163737420187207744332372754903437752738320888390259532432283 +/- 7.67e-77]





|newpage|

.. method:: dist_logistic.k_x(t, k = 0)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an logistic distribution:

    .. math:: K_X(t) = \log(M_X(t)), \quad t \in (-1/b, 1/b).


    The following function from `D08_Logistic.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [0.5, 1.5, 3], b = [2, 3, 4], tlim = [-.24, 0.24])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D08_Logistic/fpm_dist_logistic_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_logistic(a, b).k_x(t)))
            fpm:  6.71372837581112
            mpm:  6.71372837581112262983091740539629090455185890867795327273138201611311123622260802331273033
            dpm:  6.71372837581112262983091740539629090455185890867795327273138201611311123622260802331273033
            gpm:  6.7137283758111226298309174053962909045518589086779532727313820161131112362226080233127303317
            apm: [6.71372837581112262983091740539629090455185890867795327273138201611311123622260802331273033 +/- 8.26e-90]







|newpage|

.. method:: dist_logistic.moments(k)

    Returns the first `j` central moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an logistic distribution (Wikipedia). The raw moments are calculated from the central moments, which are given by:

    .. math::  \mu_{X}(n) = b^n \pi^n (2^n -2) \cdot |B_n|,

    where `B_n` is the `n`-th Bernoulli number.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; k=4; gui.setdps(80)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_logistic(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 5.0
            mpm, mu[1]: 5.0
            dpm, mu[1]: 5
            gpm, mu[1]: 5.0
            apm, mu[1]: 5.0000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[2]: 28.28986813369645
            mpm, mu[2]: 28.289868133696452872944830333292050378437899802413596875471116458740014940806402
            dpm, mu[2]: 28.289868133696452872944830333292050378437899802413596875471116458740014940806402
            gpm, mu[2]: 28.28986813369645287294483033329205037843789980241359687547111645874001494080640181
            apm, mu[2]: [28.289868133696452872944830333292050378437899802413596875471116458740014940806402 +/- 3.47e-79]

            fpm, mu[3]: 174.3480220054468
            mpm, mu[3]: 174.34802200544679309417245499938075567656849703620395313206674688110022411209603
            dpm, mu[3]: 174.34802200544679309417245499938075567656849703620395313206674688110022411209603
            gpm, mu[3]: 174.3480220054467930941724549993807556765684970362039531320667468811002241120960272
            apm, mu[3]: [174.34802200544679309417245499938075567656849703620395313206674688110022411209603 +/- 4.88e-78]

            fpm, mu[4]: 1163.9377958703358
            mpm, mu[4]: 1163.937795870335734985396705248536608682224510342626061443352469859655307000813
            dpm, mu[4]: 1163.9377958703357349853967052485366086822245103426260614433524698596553070008130
            gpm, mu[4]: 1163.937795870335734985396705248536608682224510342626061443352469859655307000812964
            apm, mu[4]: [1163.9377958703357349853967052485366086822245103426260614433524698596553070008129 +/- 5.63e-77]





|newpage|

.. method:: dist_logistic.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, 
    following an logistic distribution.  The cumulants are calculated from the central moments, which are given by:

    .. math::  \mu_{X}(n) = b^n \pi^n (2^n -2) \cdot |B_n|,

    where `B_n` is the `n`-th Bernoulli number.



    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 1; k=4; gui.setdps(80)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_logistic(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 5.0
            mpm, kappa[1]: 5.0
            dpm, kappa[1]: 5
            gpm, kappa[1]: 5.0
            apm, kappa[1]: 5.0000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[2]: 3.2898681336964524
            mpm, kappa[2]: 3.2898681336964528729448303332920503784378998024135968754711164587400149408064017
            dpm, kappa[2]: 3.2898681336964528729448303332920503784378998024135968754711164587400149408064019
            gpm, kappa[2]: 3.289868133696452872944830333292050378437899802413596875471116458740014940806401813
            apm, kappa[2]: [3.2898681336964528729448303332920503784378998024135968754711164587400149408064017 +/- 5.61e-80]

            fpm, kappa[3]: 0.0
            mpm, kappa[3]: 0.0
            dpm, kappa[3]: 0
            gpm, kappa[3]: 0.0
            apm, kappa[3]: 0

            fpm, kappa[4]: 12.987878804533658
            mpm, kappa[4]: 12.987878804533658298192044358494014833297011423024722892195714585329447394243626
            dpm, kappa[4]: 12.987878804533658298192044358494014833297011423024722892195714585329447394243622
            gpm, kappa[4]: 12.98787880453365829819204435849401483329701142302472289219571458532944739424362436
            apm, kappa[4]: [12.98787880453365829819204435849401483329701142302472289219571458532944739424363 +/- 4.64e-78]






