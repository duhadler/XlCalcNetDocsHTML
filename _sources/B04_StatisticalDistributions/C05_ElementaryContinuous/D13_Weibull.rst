

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_weibull: 

Weibull (Minimum-Type-III) distribution
-------------------------------------------------------------------------------

The Weibull distribution is a continuous probability distribution  with shape `a > 0`, scale `b > 0`, and the support interval `(0, +\infty)`.

See also Wikipedia :cite:p:`WikipediaDis25`, MathWorld :cite:p:`WolframDis25`, BoostMath :cite:p:`BoostDis25`, :cite:t:`CharfunDis25`, R (Statistical System) :cite:p:`RDis25`, :cite:t:`Ehrhardt2018` (3.9.33).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull.cs>`__. 





|cr|

.. _Ctx_WeibullPdf:

.. method:: math53.weibull_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Weibull distribution:

    .. math:: \text{pdf}(x) = \frac{a}{b} \left(- \frac{x}{b}\right)^a \exp(-(x/b)^a).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; x = 0.6
        >>> print('math53:', math53.weibull_pdf(a, b, x))
        >>> print(' dreal:', dreal.dist_weibull(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_weibull(a, b).pdf(x))
            math53: 0.12810525855364308
             dreal: 0.12810525855364308
               fpm: 0.128105258553643


|cr|

.. _Ctx_WeibullCdf:

.. method:: math53.weibull_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Weibull distribution:

    .. math:: \text{cdf}(x) = 1 - \exp \left(- (x/b)^a\right) = -\text{expm1} \left(- (x/b)^a\right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; x = 0.6
        >>> print('math53:', math53.weibull_cdf(a, b, x))
        >>> print(' dreal:', dreal.dist_weibull(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_weibull(a, b).cdf(x))
            math53: 0.03921056084767679
             dreal: 0.03921056084767679
               fpm: 0.0392105608476768



|cr|

.. _Ctx_WeibullQtf:

.. method:: math53.weibull_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Weibull distribution:

    .. math:: \text{qtf}(q) =  b \cdot \left(- \text{log1p}(-q)\right)^{1/a}.

    The following example shows both forms of the syntax:

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; q = 0.9;
        >>> print('math53:', math53.weibull_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_weibull(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_weibull(a, b).qtf(q))
            math53: 4.552281388155439
             dreal: 4.552281388155439
               fpm: 4.55228138815544



|cr|

.. py:class:: ctx.dist_weibull(a, b)

    Returns an instance of the ``dist_weibull`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_weibull = mpm.dist_weibull(a=2, b=3) # create a Weibull distribution with a=2 and b=3
        >>> dist_weibull.pdf(x=4) # evaluate the pdf at x=4
            mpf('0.1502340581387254')



|newpage|


.. method:: dist_weibull.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a Weibull distribution:

    .. math:: \text{pdf}_X(x) = \frac{a}{x} \left(- \frac{x}{b}\right)^a \exp(-(x/b)^a).


    The following function from `D13_Weibull.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull/dreal_dist_weibull_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).pdf(x)))
            fpm:  0.128105258553643
            mpm:  0.1281052585536430945918947588430994514703962791623888762164586178414722872561093
            dpm:  0.12810525855364309459189475884309945147039627916238887621645861784147228725610929
            gpm:  0.1281052585536430945918947588430994514703962791623888762164586178414722872561092965
            apm: [0.12810525855364309459189475884309945147039627916238887621645861784147228725610930 +/- 4.86e-81]
          sreal:  0.1281053
          dreal:  0.128105258553643
          ereal:  0.12810525855364309459
          qreal:  0.128105258553643094591894758843099
          oreal:  0.12810525855364309459189475884309945147039627916238887621645861784147229
          mreal:  0.1281052585536430945918947588430994514703962791623888762164586178414722872561093




|newpage|


.. method:: dist_weibull.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a Weibull distribution:

    .. math:: \text{cdf}_X(x) = 1 - \exp \left(- (x/b)^a\right) = -\text{expm1} \left(- (x/b)^a\right).


    The following function from `D13_Weibull.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull/dreal_dist_weibull_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = 2; b = 3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).cdf(x)))
            fpm:  0.0392105608476768
            mpm:  0.039210560847676790560789308676754113972027906282083428376560366188957845579180276
            dpm:  0.039210560847676790560789308676754113972027906282083428376560366188957845579180276
            gpm:  0.03921056084767679056078930867675411397202790628208342837656036618895784557918027574
            apm: [0.039210560847676790560789308676754113972027906282083428376560366188957845579180276 +/- 7.55e-82]
          sreal:  0.03921056
          dreal:  0.0392105608476768
          ereal:  0.039210560847676790562
          qreal:  0.0392105608476767905607893086767541
          oreal:  0.039210560847676790560789308676754113972027906282083428376560366188957846
          mreal:  0.039210560847676790560789308676754113972027906282083428376560366188957845579180276




|newpage|

.. method:: dist_weibull.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a Weibull distribution:

    .. math:: \text{sf}_X(x) = \exp \left(- (x/b)^a\right).


    The following function from `D13_Weibull.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull/dreal_dist_weibull_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).sf(x)))
            fpm:  0.960789439152323
            mpm:  0.96078943915232320943921069132324588602797209371791657162343963381104215442081972
            dpm:  0.96078943915232320943921069132324588602797209371791657162343963381104215442081972
            gpm:  0.9607894391523232094392106913232458860279720937179165716234396338110421544208197243
            apm: [0.96078943915232320943921069132324588602797209371791657162343963381104215442081972 +/- 5.62e-81]
          sreal:  0.9607894
          dreal:  0.960789439152323
          ereal:  0.96078943915232320943
          qreal:  0.960789439152323209439210691323246
          oreal:  0.96078943915232320943921069132324588602797209371791657162343963381104216
          mreal:  0.96078943915232320943921069132324588602797209371791657162343963381104215442081972




|newpage|

.. method:: dist_weibull.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following a Weibull distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D13_Weibull.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull/dreal_dist_weibull_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).hf(x)))
            fpm:  0.133333333333333
            mpm:  0.13333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm:  0.13333333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm:  0.1333333333333333333333333333333333333333333333333333333333333333333333333333333333
            apm: [0.13333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 4.38e-81]
          sreal:  0.1333333
          dreal:  0.133333333333333
          ereal:  0.13333333333333333334
          qreal:  0.133333333333333333333333333333333
          oreal:  0.13333333333333333333333333333333333333333333333333333333333333333333333
          mreal:  0.13333333333333333333333333333333333333333333333333333333333333333333333333333333




|newpage|

.. method:: dist_weibull.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a Weibull distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D13_Weibull.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull/dreal_dist_weibull_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).chf(x)))
            fpm:  0.04
            mpm:  0.040000000000000000000000000000000000000000000000000000000000000000000000000000001
            dpm:  0.040000000000000000000000000000000000000000000000000000000000000000000000000000021
            gpm:  0.04000000000000000000000000000000000000000000000000000000000000000000000000000000061
            apm: [0.04000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 4.94e-81]
          sreal:  0.04
          dreal:  0.04
          ereal:  0.040000000000000000006
          qreal:  0.04
          oreal:  0.039999999999999999999999999999999999999999999999999999999999999999999996
          mreal:  0.039999999999999999999999999999999999999999999999999999999999999999999999999999998








|newpage|

.. method:: dist_weibull.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a Weibull distribution:

    .. math:: \text{qtf}_X(q) =  b \cdot \left(- \text{log1p}(-q)\right)^{1/a}.


    The following function from `D13_Weibull.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [1, 1.5, 3], b = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull/dreal_dist_weibull_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).qtf(q)))
            fpm:  4.55228138815544
            mpm:  4.5522813881554390525889171806496353721807437861307967928618226737881335803271355
            dpm:  4.5522813881554390525889171806496353721807437861307967928618226737881335803271355
            gpm:  4.552281388155439052588917180649635372180743786130796792861822673788133580327135502
            apm: [4.5522813881554390525889171806496353721807437861307967928618226737881335803271355 +/- 4.09e-80]
          sreal:  4.552281
          dreal:  4.55228138815544
          ereal:  4.5522813881554390521
          qreal:  4.55228138815543905258891718064964
          oreal:  4.5522813881554390525889171806496353721807437861307967928618226737881336
          mreal:  4.5522813881554390525889171806496353721807437861307967928618226737881335803271355




|newpage|

.. method:: dist_weibull.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a Weibull distribution:

    .. math:: \text{isf}_X(q) =  b \cdot \left(- \log(q)\right)^{1/a}.


    The following function from `D13_Weibull.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [1, 1.5, 3], b = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull/dreal_dist_weibull_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).isf(q)))
            fpm:  0.973778537923504
            mpm:  0.97377853792350379108563653596129330817805103350069724643691420532177663138691542
            dpm:  0.97377853792350379108563653596129330817805103350069724643691420532177663138691544
            gpm:  0.9737785379235037910856365359612933081780510335006972464369142053217766313869154156
            apm: [0.97377853792350379108563653596129330817805103350069724643691420532177663138691542 +/- 6.95e-81]
          sreal:  0.9737787
          dreal:  0.973778537923504
          ereal:  0.97377853792350379115
          qreal:  0.973778537923503791085636535961293
          oreal:  0.97377853792350379108563653596129330817805103350069724643691420532177664
          mreal:  0.9737785379235037910856365359612933081780510335006972464369142053217766313869154






|newpage|

.. method:: dist_weibull.mode()

    Returns the mode of a random variable `X`, following an Weibull distribution. 

    .. math:: \text{mode}_X = b \left(\frac{a - 1}{a}\right)^{1/a} \quad \text{for } a > 1, \text{ and } 0 \text{ for } a \leq 1.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).mode()))
            fpm:  2.12132034355964
            mpm:  2.1213203435596425732025330863145471178545078130654221097650196069860987176931606
            dpm:  2.1213203435596425732025330863145471178545078130654221097650196069860987176931606
            gpm:  2.12132034355964257320253308631454711785450781306542210976501960698609871769316056
            apm: [2.1213203435596425732025330863145471178545078130654221097650196069860987176931606 +/- 5.36e-80]
          sreal:  2.12132
          dreal:  2.12132034355964
          ereal:  2.1213203435596425731
          qreal:  2.12132034355964257320253308631455
          oreal:  2.1213203435596425732025330863145471178545078130654221097650196069860986
          mreal:  2.1213203435596425732025330863145471178545078130654221097650196069860987176931606



|cr|

.. method:: dist_weibull.median()

    Returns the median of a random variable `X`, following an Weibull distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).median()))
            fpm:  2.49766383347309
            mpm:  2.4976638334730932690594939346856031428917665567933221875004873517022383055919139
            dpm:  2.4976638334730932690594939346856031428917665567933221875004873517022383055919139
            gpm:  2.497663833473093269059493934685603142891766556793322187500487351702238305591913911
            apm: [2.4976638334730932690594939346856031428917665567933221875004873517022383055919139 +/- 1.24e-80]
          sreal:  2.497664
          dreal:  2.49766383347309
          ereal:  2.4976638334730932691
          qreal:  2.4976638334730932690594939346856
          oreal:  2.4976638334730932690594939346856031428917665567933221875004873517022383
          mreal:  2.4976638334730932690594939346856031428917665567933221875004873517022383055919139



|cr|

.. method:: dist_weibull.mean()

    Returns the mean of a random variable `X`, following an Weibull distribution:

    .. math:: \text{mean}_X = \mu'_1

    where `\mu'_1` is the first raw moment of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).mean()))
            fpm:  2.65868077635827
            mpm:  2.6586807763582740409472512250117177741963241841835806923207116847793669268865483
            dpm:  2.6586807763582740409472512250117177741963241841835806923207116847793669268865483
            gpm:  2.658680776358274040947251225011717774196324184183580692320711684779366926886548271
            apm: [2.6586807763582740409472512250117177741963241841835806923207116847793669268865483 +/- 4.08e-80]
          sreal:  2.658681
          dreal:  2.65868077635827
          ereal:  2.658680776358274041
          qreal:  2.65868077635827404094725122501172
          oreal:  2.6586807763582740409472512250117177741963241841835806923207116847793661
          mreal:  2.6586807763582740409472512250117177741963241841835806923207116847793669268865482



|cr|

.. method:: dist_weibull.variance()

    Returns the variance of a random variable `X`, following an Weibull distribution:

    .. math:: \text{variance}_X = \mu'_2 - (\mu'_1)^2

    where `\mu'_1` and `\mu'_2` are the first and second raw moments of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).variance()))
            fpm:  1.93141652942297
            mpm:  1.9314165294229652134590523876211185105563688514060119028063746673074130858560298
            dpm:  1.9314165294229652134590523876211185105563688514060119028063746673074130858560296
            gpm:  1.931416529422965213459052387621118510556368851406011902806374667307413085856029757
            apm: [1.9314165294229652134590523876211185105563688514060119028063746673074130858560298 +/- 6.69e-80]
          sreal:  1.931416
          dreal:  1.93141652942297
          ereal:  1.9314165294229652123
          qreal:  1.93141652942296521345905238762112
          oreal:  1.9314165294229652134590523876211185105563688514060119028063746673074174
          mreal:  1.9314165294229652134590523876211185105563688514060119028063746673074130858560303



|cr|

.. method:: dist_weibull.stdev()

    Returns the standard deviation of a random variable `X`, following an Weibull distribution:

    .. math:: \text{stdev}_X = \sigma_X = \sqrt{\text{variance}_X}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).stdev()))
            fpm:  1.38975412552831
            mpm:  1.3897541255283127287641395013837096100992989950968174157080697088333554311457096
            dpm:  1.3897541255283127287641395013837096100992989950968174157080697088333554311457095
            gpm:  1.389754125528312728764139501383709610099298995096817415708069708833355431145709573
            apm: [1.3897541255283127287641395013837096100992989950968174157080697088333554311457096 +/- 3.82e-80]
          sreal:  1.389754
          dreal:  1.38975412552831
          ereal:  1.3897541255283127284
          qreal:  1.38975412552831272876413950138371
          oreal:  1.389754125528312728764139501383709610099298995096817415708069708833357
          mreal:  1.3897541255283127287641395013837096100992989950968174157080697088333554311457098



|cr|

.. method:: dist_weibull.skewness()

    Returns the skewness of a random variable `X`, following an Weibull distribution:

    .. math:: \text{skewness}_X = \frac{\mu'_3 - 3\mu'_1\mu'_2 + 2{\mu'_1}^3}{\sigma_X^3}

    where `\mu'_1`, `\mu'_2`, and `\mu'_3` are the first, second, and third raw moments of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).skewness()))
            fpm:  0.631110657818938
            mpm:  0.63111065781893713819189935154422777984404220313471949765809458569292681961747372
            dpm:  0.63111065781893713819189935154422777984404220313471949765809458569292681961747367
            gpm:  0.6311106578189371381918993515442277798440422031347194976580945856929268196174737246
            apm: [0.631110657818937138191899351544227779844042203134719497658094585692926819617474 +/- 5.52e-79]
          sreal:  0.6311098
          dreal:  0.631110657818934
          ereal:  0.63111065781893714132
          qreal:  0.631110657818937138191899351544226
          oreal:  0.63111065781893713819189935154422777984404220313471949765809458569291753
          mreal:  0.63111065781893713819189935154422777984404220313471949765809458569292681961747272


|cr|

.. method:: dist_weibull.kurtosis()

    Returns the kurtosis of a random variable `X`, following an Weibull distribution:

    .. math:: \text{kurtosis}_X = \frac{\mu'_4 - 4\mu'_1\mu'_3 + 6{\mu'_1}^2\mu'_2 - 3{\mu'_1}^4}{\sigma_X^4}

    where `\mu'_1`, `\mu'_2`, `\mu'_3`, and `\mu'_4` are the first, second, third, and fourth raw moments of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).kurtosis()))
            fpm:  3.24508930068762
            mpm:  3.2450893006876380628486604106197544154170667317892093617713376449336790454087416
            dpm:  3.2450893006876380628486604106197544154170667317892093617713376449336790454087432
            gpm:  3.245089300687638062848660410619754415417066731789209361771337644933679045408741641
            apm: [3.24508930068763806284866041061975441541706673178920936177133764493367904540874 +/- 3.53e-78]
          sreal:  3.245087
          dreal:  3.24508930068761
          ereal:  3.2450893006876380554
          qreal:  3.24508930068763806284866041061972
          oreal:  3.245089300687638062848660410619754415417066731789209361771337644933703
          mreal:  3.2450893006876380628486604106197544154170667317892093617713376449336790454087418


|cr|

.. method:: dist_weibull.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an Weibull distribution:

    .. math:: \text{KurtosisExcess}_X =  \sqrt{\text{Kurtosis}_X} - 3

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).kurtosis_excess()))
            fpm:  0.245089300687623
            mpm:  0.24508930068763806284866041061975441541706673178920936177133764493367904540874164
            dpm:  0.24508930068763806284866041061975441541706673178920936177133764493367904540874322
            gpm:  0.245089300687638062848660410619754415417066731789209361771337644933679045408741643
            apm: [0.24508930068763806284866041061975441541706673178920936177133764493367904540874 +/- 3.53e-78]
          sreal:  0.2450868
          dreal:  0.24508930068761
          ereal:  0.24508930068763805538
          qreal:  0.24508930068763806284866041061972
          oreal:  0.245089300687638062848660410619754415417066731789209361771337644933703
          mreal:  0.2450893006876380628486604106197544154170667317892093617713376449336790454087418


|cr|

.. method:: dist_weibull.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Weibull distribution:

    .. math:: \text{SupportLowerEndpoint}_X = \text{ctx.minposvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).support_lower_endpoint()))
            fpm:  2.2250738585072E-308
            mpm:  2.38256490488795107321616978173267452041519612555923978795502e-323228497
            dpm:  9E-999999999999999999
            gpm:  2.3825649048879510732161697817326745204151961255592397879550199e-323228496
            apm: [2.38256490488795107321616978173267452041519612555923978795502e-323228497 +/- 4.13e-323228557]
          sreal:  1.175494E-38
          dreal:  2.2250738585072E-308
          ereal:  3.3621031431120935063e-4932
          qreal:  3.36210314311209350626267781732175e-4932
          oreal:  2.4824279514643497882993282229138717236776877060796468692709532979137876e-78913
          mreal:  2.38256490488795107321616978173267452041519612555923978795502E-323228497


|cr|

.. method:: dist_weibull.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Weibull distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).support_upper_endpoint()))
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

.. method:: dist_weibull.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Weibull distribution:

    .. math:: \text{RangeLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).range_lower_endpoint()))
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

.. method:: dist_weibull.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Weibull distribution:

    .. math:: \text{RangeUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).range_upper_endpoint()))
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









|newpage|

.. method:: dist_weibull.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a Weibull distribution:

    .. math::   C_X(t) =  \int_{0}^{1} e^{itx} \text{pdf}_X(x) \mathrm{d} x, \quad \text{or} \quad C_X(t) = \sum_{n=0}^{\infty} \frac{(itb)^n}{n!} \Gamma(1+n/a), a \ge 1.


    The following function from `D13_Weibull.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [3], b = [4], tlim = [-2, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull/fpm_dist_weibull_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; t = 0.9; gui.setdps(35)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_weibull(a, b).c_x(t)))
            fpm:  (-0.269590986128138, 0.386729241713728)
            mpm:  (-0.26959098612813788836814094239063051, 0.38672924171372837862809414522078294)
            dpm:  (-0.26959098612813788836814092656196726972197, 0.38672924171372837862809419014132414389323)
            gpm:  (-0.26959098612813788836814092656196726977, 0.38672924171372837862809419014132414411)
            apm: ([-0.26959098612813788836814094239063051 +/- 5.51e-37], [0.38672924171372837862809414522078294 +/- 4.66e-36])




|newpage|

.. method:: dist_weibull.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a Weibull distribution:

    .. math:: M_X(t) =  \int_{0}^{1} e^{tx} \text{pdf}_X(x) \mathrm{d} x, \quad \text{or} \quad M_X(t) = \sum_{n=0}^{\infty} \frac{t^n b^n}{n!} \Gamma(1+n/a), a \ge 1.


    The following function from `D13_Weibull.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [1.0, 1.5, 3], b = [2, 3, 4], tlim = [-2, 0.7], ylim = [0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull/fpm_dist_weibull_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; t = 0.1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).m_x(t)))
            fpm:  1.31759902907531
            mpm:  1.3175990290753070993779143673898328878693018877941821061099066285234199069502044
            dpm:  1.3175990290753070993779143673898328878693018877941821061106024746923830823879637
            gpm:  1.317599029075307099377914367389832887869301887794182106110602474692383082387963702
            apm: [1.3175990290753070993779143673898328878693018877941821061099066285234199069502044 +/- 3.99e-81]




|newpage|

.. method:: dist_weibull.k_x(t, k = 0)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following a Weibull distribution:

    .. math:: K_X(t) =  \log(M_X(t)).


    The following function from `D13_Weibull.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [1.0, 1.5, 3], b = [2, 3, 4], tlim = [-2, 2], ylim = [-5, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D13_Weibull/fpm_dist_weibull_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; t = 0.1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_weibull(a, b).k_x(t)))
            fpm:  0.275811162992214
            mpm:  0.275811162992214407218071396110039401136885691689268515384874283464859550760741325727316982
            dpm:  0.275811162992214407218071396110039401136885691689268515385402400254268177817505912550612299
            gpm:  0.27581116299221440721807139611003940113688569168926851538540240025426817781750591255061230008
            apm: [0.275811162992214407218071396110039401136885691689268515384874283464859550760741325727316985 +/- 5.01e-91]








|newpage|

.. method:: dist_weibull.moments(k)

    Returns the first `j` raw moments, `\mu'_j, j = 1 \ldots k`, of a random variable `X`, 
    following a Weibull distribution. 

    .. math:: \mu'_{X}(r) = b^r \Gamma \left( 1 + \frac{r}{a} \right).


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_weibull(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 2.658680776358274
            mpm, mu[1]: 2.6586807763582740409472512250117177741963241841835806923207116847793669268865483
            dpm, mu[1]: 2.6586807763582740409472512250117177741963241841835806923207116847793669268865483
            gpm, mu[1]: 2.658680776358274040947251225011717774196324184183580692320711684779366926886548271
            apm, mu[1]: [2.6586807763582740409472512250117177741963241841835806923207116847793669268865483 +/- 4.08e-80]

            fpm, mu[2]: 9.0
            mpm, mu[2]: 9.0
            dpm, mu[2]: 9.0
            gpm, mu[2]: 9.0
            apm, mu[2]: 9.0000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[3]: 35.8921904808367
            mpm, mu[3]: 35.892190480836699552787891537658189951650376486478339346329607744521453512968402
            dpm, mu[3]: 35.892190480836699552787891537658189951650376486478339346329607744521453512968401
            gpm, mu[3]: 35.89219048083669955278789153765818995165037648647833934632960774452145351296840165
            apm, mu[3]: [35.892190480836699552787891537658189951650376486478339346329607744521453512968402 +/- 4.75e-79]

            fpm, mu[4]: 162.0
            mpm, mu[4]: 162.0
            dpm, mu[4]: 162.0
            gpm, mu[4]: 162.0
            apm, mu[4]: 162.00000000000000000000000000000000000000000000000000000000000000000000000000000



|newpage|

.. method:: dist_weibull.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, 
    following a Weibull distribution. The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2; b = 3; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_weibull(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 2.658680776358274
            mpm, kappa[1]: 2.6586807763582740409472512250117177741963241841835806923207116847793669268865483
            dpm, kappa[1]: 2.6586807763582740409472512250117177741963241841835806923207116847793669268865483
            gpm, kappa[1]: 2.658680776358274040947251225011717774196324184183580692320711684779366926886548271
            apm, kappa[1]: [2.6586807763582740409472512250117177741963241841835806923207116847793669268865483 +/- 4.08e-80]

            fpm, kappa[2]: 1.9314165294229655
            mpm, kappa[2]: 1.9314165294229652134590523876211185105563688514060119028063746673074130858560298
            dpm, kappa[2]: 1.9314165294229652134590523876211185105563688514060119028063746673074130858560296
            gpm, kappa[2]: 1.931416529422965213459052387621118510556368851406011902806374667307413085856029757
            apm, kappa[2]: [1.9314165294229652134590523876211185105563688514060119028063746673074130858560298 +/- 6.69e-80]

            fpm, kappa[3]: 1.69402349777733
            mpm, kappa[3]: 1.6940234977773284028846298416439510369415881479335570512577040325793288391542193
            dpm, kappa[3]: 1.694023497777328402884629841643951036941588147933557051257704032579328839154219
            gpm, kappa[3]: 1.694023497777328402884629841643951036941588147933557051257704032579328839154219318
            apm, kappa[3]: [1.694023497777328402884629841643951036941588147933557051257704032579328839154219 +/- 8.19e-79]

            fpm, kappa[4]: 0.9142737280705546
            mpm, kappa[4]: 0.91427372807061042611350694722150969480246252913634197115028066271583188279103428
            dpm, kappa[4]: 0.91427372807061042611350694722150969480246252913634197115028066271583188279104
            gpm, kappa[4]: 0.9142737280706104261135069472215096948024625291363419711502806627158318827910342759
            apm, kappa[4]: [0.9142737280706104261135069472215096948024625291363419711502806627158318827910 +/- 4.13e-77]









