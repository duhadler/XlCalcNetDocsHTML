

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_pareto: 

Pareto distribution 
-------------------------------------------------------------------------------

The Pareto distribution is a continuous probability distribution  with minimum (real) value `k > 0`, shape `a > 0`, and the support interval `(k, +\infty)`.
See also Wikipedia :cite:p:`WikipediaDis21`, MathWorld :cite:p:`WolframDis21`, BoostMath :cite:p:`BoostDis21`, :cite:t:`CharfunDis21`, :cite:t:`Ehrhardt2018` (3.9.25).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto.cs>`__. 



|cr|

.. _Ctx_ParetoPdf:

.. method:: math53.pareto_pdf(k, a, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Pareto distribution:

    .. math:: \text{pdf}(x) = \frac{a}{x} \left(\frac{k}{x}\right)^a.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; x = 8.6
        >>> print('math53:', math53.pareto_pdf(k, a, x))
        >>> print(' dreal:', dreal.dist_pareto(k, a).pdf(x))
        >>> print('   fpm:', fpm.dist_pareto(k, a).pdf(x))
            math53: 0.0003954843252351222
             dreal: 0.00039548432523512235
               fpm: 0.000395484325235122



|cr|

.. _Ctx_ParetoCdf:

.. method:: math53.pareto_cdf(k, a, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Pareto distribution:

    .. math:: \text{cdf}(x) = 1 - \left(\frac{k}{x}\right)^a = - \text{powm1}(k/x,a).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; x = 8.6;
        >>> print('math53:', math53.pareto_cdf(k, a, x))
        >>> print(' dreal:', dreal.dist_pareto(k, a).cdf(x))
        >>> print('   fpm:', fpm.dist_pareto(k, a).cdf(x))
            math53: 0.9993197669605955
             dreal: 0.9993197669605955
               fpm: 0.999319766960596



|cr|

.. _Ctx_ParetoQtf:

.. method:: math53.pareto_qtf(k, a, q)  

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Pareto distribution:

    .. math:: \text{qtf}(q) = \frac{k}{(1-q)^{1/a}}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; q = 0.9;
        >>> print('math53:', math53.pareto_qtf(k, a, q))
        >>> print(' dreal:', dreal.dist_pareto(k, a).qtf(q))
        >>> print('   fpm:', fpm.dist_pareto(k, a).qtf(q))
            math53: 3.1697863849222268
             dreal: 3.1697863849222276
               fpm: 3.1697863849222268



|newpage|


.. py:class:: ctx.dist_pareto(k, a)

    Returns an instance of the ``dist_pareto`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_pareto = mpm.dist_pareto(k=2, a=5) # create a Pareto distribution with k=2 and a=5
        >>> dist_pareto.pdf(x=8.6) # evaluate the pdf at x=8.6
            mpf('0.00039548432523512235')




|cr|

.. method:: dist_pareto.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Pareto distribution:

    .. math:: \text{pdf}_X(x) = \frac{a}{x} \left(\frac{k}{x}\right)^a.


    The following function from `D09_Pareto.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', k = [1, 1.5, 3], a = [2, 3, 4],  xlim = [0.0, 7])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto/dreal_dist_pareto_pdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; x = 8.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).pdf(x)))
            fpm:  0.000395484325235122
            mpm:  0.00039548432523512224554720397613410354213623334640402173173774946081252989587625882
            dpm:  0.00039548432523512224554720397613410354213623334640402173173774946081252989587625882
            gpm:  0.0003954843252351222455472039761341035421362333464040217317377494608125298958762588241
            apm: [0.0003954843252351222455472039761341035421362333464040217317377494608125298958762588 +/- 2.97e-83]
          sreal:  0.0003954842
          dreal:  0.000395484325235122
          ereal:  0.00039548432523512224545
          qreal:  0.000395484325235122245547203976134104
          oreal:  0.00039548432523512224554720397613410354213623334640402173173774946081252989
          mreal:  0.00039548432523512224554720397613410354213623334640402173173774946081252989587625884



|newpage|


.. method:: dist_pareto.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Pareto distribution:

    .. math:: \text{cdf}_X(x) = 1 - \left(\frac{k}{x}\right)^a = - \text{powm1}(k/x,a).


    The following function from `D09_Pareto.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', k = [1, 1.5, 3], a = [2, 3, 4],  xlim = [0.0, 7])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto/dreal_dist_pareto_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> k = 2; a = 5; x = 8.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).cdf(x)))
            fpm:  0.999319766960596
            mpm:  0.99931976696059558973765880916104934190752567864418508262141107092740244857909283
            dpm:  0.99931976696059558973765880916104934190752567864418508262141107092740244857909283
            gpm:  0.9993197669605955897376588091610493419075256786441850826214110709274024485790928347
            apm: [0.99931976696059558973765880916104934190752567864418508262141107092740244857909283 +/- 5.77e-81]
          sreal:  0.9993198
          dreal:  0.999319766960596
          ereal:  0.99931976696059558973
          qreal:  0.999319766960595589737658809161049
          oreal:  0.99931976696059558973765880916104934190752567864418508262141107092740245
          mreal:  0.99931976696059558973765880916104934190752567864418508262141107092740244857909284




|newpage|

.. method:: dist_pareto.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an Pareto distribution:

    .. math:: \text{sf}_X(x) = \left(\frac{k}{x}\right)^a = \text{pow}(k/x,a).


    The following function from `D09_Pareto.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', k = [1, 1.5, 3], a = [2, 3, 4],  xlim = [0.0, 7])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto/dreal_dist_pareto_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; x = 8.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).sf(x)))
            fpm:  0.00068023303940441
            mpm:  0.00068023303940441026234119083895065809247432135581491737858892907259755142090716518
            dpm:  0.00068023303940441026234119083895065809247432135581491737858892907259755142090716516
            gpm:  0.0006802330394044102623411908389506580924743213558149173785889290725975514209071651779
            apm: [0.0006802330394044102623411908389506580924743213558149173785889290725975514209071652 +/- 3.75e-83]
          sreal:  0.0006802329
          dreal:  0.00068023303940441
          ereal:  0.00068023303940441026207
          qreal:  0.000680233039404410262341190838950658
          oreal:  0.00068023303940441026234119083895065809247432135581491737858892907259755143
          mreal:  0.00068023303940441026234119083895065809247432135581491737858892907259755142090716519





|newpage|

.. method:: dist_pareto.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an Pareto distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D09_Pareto.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', k = [1, 1.5, 3], a = [2, 3, 4],  xlim = [0.0, 7])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto/dreal_dist_pareto_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; x = 8.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).hf(x)))
            fpm:  0.581395348837209
            mpm:  0.5813953488372093023255813953488372093023255813953488372093023255813953488372093
            dpm:  0.58139534883720930232558139534883720930232558139534883720930232558139534883720931
            gpm:  0.5813953488372093023255813953488372093023255813953488372093023255813953488372093016
            apm: [0.5813953488372093023255813953488372093023255813953488372093023255813953488372093 +/- 2.35e-80]
          sreal:  0.5813953
          dreal:  0.58139534883721
          ereal:  0.58139534883720930239
          qreal:  0.581395348837209302325581395348837
          oreal:  0.58139534883720930232558139534883720930232558139534883720930232558139534
          mreal:  0.58139534883720930232558139534883720930232558139534883720930232558139534883720931




|newpage|

.. method:: dist_pareto.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an Pareto distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D09_Pareto.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', k = [1, 1.5, 3], a = [2, 3, 4],  xlim = [0.0, 7])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto/dreal_dist_pareto_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; x = 8.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).chf(x)))
            fpm:  7.29307511349758
            mpm:  7.2930751134975836972742552933074141397901734812639121957917868197764328209781698
            dpm:  7.2930751134975836972742552933074141397901734812639121957917868197764328209781698
            gpm:  7.293075113497583697274255293307414139790173481263912195791786819776432820978169791
            apm: [7.2930751134975836972742552933074141397901734812639121957917868197764328209781698 +/- 3.53e-80]
          sreal:  7.293075
          dreal:  7.29307511349758
          ereal:  7.2930751134975836977
          qreal:  7.29307511349758369727425529330741
          oreal:  7.2930751134975836972742552933074141397901734812639121957917868197764328
          mreal:  7.2930751134975836972742552933074141397901734812639121957917868197764328209781697











|newpage|

.. method:: dist_pareto.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an Pareto distribution:

    .. math:: \text{qtf}_X(q) = \frac{k}{(1-q)^{1/a}}.


    The following function from `D09_Pareto.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', k = [1, 1.5, 3], a = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto/dreal_dist_pareto_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).qtf(q)))
            fpm:  3.16978638492223
            mpm:  3.169786384922226970404202746783014026538884267650078136632593624633313727336908
            dpm:  3.1697863849222269704042027467830140265388842676500781366325936246333137273369079
            gpm:  3.169786384922226970404202746783014026538884267650078136632593624633313727336907965
            apm: [3.1697863849222269704042027467830140265388842676500781366325936246333137273369080 +/- 7.03e-80]
          sreal:  3.169786
          dreal:  3.16978638492223
          ereal:  3.1697863849222269702
          qreal:  3.16978638492222697040420274678301
          oreal:  3.1697863849222269704042027467830140265388842676500781366325936246333138
          mreal:  3.169786384922226970404202746783014026538884267650078136632593624633313727336908




|newpage|

.. method:: dist_pareto.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an Pareto distribution:

    .. math:: \text{isf}_X(q) = \frac{k}{q^{1/a}}.


    The following function from `D09_Pareto.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', k = [1, 1.5, 3], a = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto/dreal_dist_pareto_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).isf(q)))
            fpm:  2.04259137520027
            mpm:  2.042591375200270133146385807768027602842711596173297632600970927982413344305947
            dpm:  2.0425913752002701331463858077680276028427115961732976326009709279824133443059469
            gpm:  2.04259137520027013314638580776802760284271159617329763260097092798241334430594695
            apm: [2.0425913752002701331463858077680276028427115961732976326009709279824133443059470 +/- 5.70e-80]
          sreal:  2.042591
          dreal:  2.04259137520027
          ereal:  2.0425913752002701331
          qreal:  2.04259137520027013314638580776803
          oreal:  2.0425913752002701331463858077680276028427115961732976326009709279824133
          mreal:  2.0425913752002701331463858077680276028427115961732976326009709279824133443059469






|newpage|

.. method:: dist_pareto.mode()

    Returns the mode of a random variable `X`, following an Pareto distribution. 

    .. math:: \text{mode}_X = k

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).mode()))
            fpm:  2
            mpm:  2.0
            dpm:  2
            gpm:  2.0
            apm:  2.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  2
          dreal:  2
          ereal:  2
          qreal:  2
          oreal:  2
          mreal:  2



|cr|

.. method:: dist_pareto.median()

    Returns the median of a random variable `X`, following an Pareto distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).median()))
            fpm:  2.29739670999407
            mpm:  2.2973967099940700135972538935558551788877017781955950110274222369872064125070261
            dpm:  2.2973967099940700135972538935558551788877017781955950110274222369872064125070261
            gpm:  2.297396709994070013597253893555855178887701778195595011027422236987206412507026115
            apm: [2.2973967099940700135972538935558551788877017781955950110274222369872064125070261 +/- 1.92e-80]
          sreal:  2.297397
          dreal:  2.29739670999407
          ereal:  2.2973967099940700136
          qreal:  2.29739670999407001359725389355586
          oreal:  2.2973967099940700135972538935558551788877017781955950110274222369872064
          mreal:  2.2973967099940700135972538935558551788877017781955950110274222369872064125070261



|cr|

.. method:: dist_pareto.mean()

    Returns the mean of a random variable `X`, following an Pareto distribution:

    .. math:: \text{mean}_X = \frac{a k}{a - 1} \quad \text{for } a > 1, \text{otherwise undefined.}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).mean()))
            fpm:  1.25
            mpm:  1.25
            dpm:  1.25
            gpm:  1.25
            apm:  1.2500000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  2.5
          dreal:  2.5
          ereal:  2.5
          qreal:  2.5
          oreal:  2.5
          mreal:  2.5



|cr|

.. method:: dist_pareto.variance()

    Returns the variance of a random variable `X`, following an Pareto distribution:

    .. math:: \text{variance}_X = \frac{k^2 a}{(a - 1)^2 (a - 2)} \quad \text{for } a > 2, \text{otherwise undefined.}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).variance()))
            fpm:  0.416666666666667
            mpm:  0.41666666666666666666666666666666666666666666666666666666666666666666666666666667
            dpm:  0.4166666666666666666666666666666666666666666666666666666666666666666666666666667
            gpm:  0.4166666666666666666666666666666666666666666666666666666666666666666666666666666695
            apm: [0.4166666666666666666666666666666666666666666666666666666666666666666666666666667 +/- 4.74e-80]
          sreal:  0.4166667
          dreal:  0.416666666666667
          ereal:  0.41666666666666666666
          qreal:  0.416666666666666666666666666666667
          oreal:  0.41666666666666666666666666666666666666666666666666666666666666666666667
          mreal:  0.41666666666666666666666666666666666666666666666666666666666666666666666666666667



|cr|

.. method:: dist_pareto.stdev()

    Returns the standard deviation of a random variable `X`, following an Pareto distribution:

    .. math:: \text{stdev}_X = \sqrt{\text{variance}_X}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).stdev()))
            fpm:  0.645497224367903
            mpm:  0.64549722436790281419654423329706660180548695088193180443126229435224718198949651
            dpm:  0.64549722436790281419654423329706660180548695088193180443126229435224718198949653
            gpm:  0.6454972243679028141965442332970666018054869508819318044312622943522471819894965076
            apm: [0.64549722436790281419654423329706660180548695088193180443126229435224718198949650 +/- 7.81e-81]
          sreal:  0.6454972
          dreal:  0.645497224367903
          ereal:  0.6454972243679028142
          qreal:  0.645497224367902814196544233297067
          oreal:  0.64549722436790281419654423329706660180548695088193180443126229435224718
          mreal:  0.64549722436790281419654423329706660180548695088193180443126229435224718198949651



|cr|

.. method:: dist_pareto.skewness()

    Returns the skewness of a random variable `X`, following an Pareto distribution:

    .. math:: \text{skewness}_X = \frac{2(1+a)}{a-3} \sqrt{\frac{a-2}{a}} \quad \text{for } a > 3, \text{otherwise undefined.}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).skewness()))
            fpm:  4.6475800154489
            mpm:  4.6475800154489002622151184797388795329995060463499089919050885193361797103243748
            dpm:  4.6475800154489002622151184797388795329995060463499089919050885193361797103243748
            gpm:  4.647580015448900262215118479738879532999506046349908991905088519336179710324374844
            apm: [4.6475800154489002622151184797388795329995060463499089919050885193361797103243748 +/- 4.92e-80]
          sreal:  4.64758
          dreal:  4.6475800154489
          ereal:  4.6475800154489002626
          qreal:  4.64758001544890026221511847973888
          oreal:  4.6475800154489002622151184797388795329995060463499089919050885193361797
          mreal:  4.6475800154489002622151184797388795329995060463499089919050885193361797103243748


|cr|

.. method:: dist_pareto.kurtosis()

    Returns the kurtosis of a random variable `X`, following an Pareto distribution:

    .. math:: \text{kurtosis}_X = 3 + \frac{6 (a^3 + a^2 -6a-2)}{a (a-3) (a-4)} \quad \text{for } a > 4, \text{otherwise undefined.}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).kurtosis()))
            fpm:  73.8
            mpm:  73.8
            dpm:  73.800000000000000000000000000000000000000000000000000000000000000000000000000019
            gpm:  73.80000000000000000000000000000000000000000000000000000000000000000000000000000011
            apm: [73.8000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.18e-77]
          sreal:  73.8
          dreal:  73.8
          ereal:  73.800000000000000003
          qreal:  73.8
          oreal:  73.8
          mreal:  73.8


|cr|

.. method:: dist_pareto.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an Pareto distribution:

    .. math:: \text{KurtosisExcess}_X =  \frac{6 (a^3 + a^2 -6a-2)}{a (a-3) (a-4)} \quad \text{for } a > 4, \text{otherwise undefined.}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).kurtosis_excess()))
            fpm:  70.8
            mpm:  70.8
            dpm:  70.800000000000000000000000000000000000000000000000000000000000000000000000000019
            gpm:  70.80000000000000000000000000000000000000000000000000000000000000000000000000000011
            apm: [70.8000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.18e-77]
          sreal:  70.8
          dreal:  70.8
          ereal:  70.800000000000000003
          qreal:  70.8
          oreal:  70.8
          mreal:  70.8


|cr|

.. method:: dist_pareto.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Pareto distribution:

    .. math:: \text{SupportLowerEndpoint}_X = k

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).support_lower_endpoint()))
            fpm:  2
            mpm:  2.0
            dpm:  2
            gpm:  2.0
            apm:  2.00000000000000000000000000000000000000000000000000000000000
          sreal:  2
          dreal:  2
          ereal:  2
          qreal:  2
          oreal:  2
          mreal:  2


|cr|

.. method:: dist_pareto.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Pareto distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).support_upper_endpoint()))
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

.. method:: dist_pareto.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Pareto distribution:

    .. math:: \text{RangeLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).range_lower_endpoint()))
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

.. method:: dist_pareto.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Pareto distribution:

    .. math:: \text{RangeUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_pareto(k, a).range_upper_endpoint()))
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

.. method:: dist_pareto.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an Pareto distribution:

    .. math:: C_X(t) = a(-ikt)^a \Gamma(-a, -ikt).


    The following function from `D09_Pareto.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', k = [1.5], a = [5.0], tlim = [-14, 14])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D09_Pareto/fpm_dist_pareto_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; t = 0.9; gui.setdps(35)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_pareto(k, a).c_x(t)))
            fpm:  (-0.517981881517832, 0.730182352272091)
            mpm:  (-0.51798188151783211722596004540291398, 0.73018235227209103761328472792644927)
            dpm:  (-0.51798188151783211722596004540291398, 0.73018235227209103761328472792644926)
            gpm:  (-0.5179818815178321172259600454029139783, 0.73018235227209103761328472792644926222)
            apm: ([-0.5179818815178321172259600454029140 +/- 7.03e-35], [0.7301823522720910376132847279264493 +/- 7.22e-35])



|cr|

.. method:: dist_pareto.m_x(t)

    Returns ``NaN``, since the moment generating function does not exist.



|cr|

.. method:: dist_pareto.k_x(t)

    Returns ``NaN``, since the cumulant generating function does not exist.







|newpage|

.. method:: dist_pareto.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an Pareto distribution. The rth moments only exists for `a > r`.

    .. math:: \mu'_{X}(r) = \frac{a k^r}{a - r} \quad \text{for } a>r.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; k1=4; gui.setdps(70)
        >>> for i in range(1, k1+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_pareto(k, a).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 1.25
            mpm, mu[1]: 1.25
            dpm, mu[1]: 1.25
            gpm, mu[1]: 1.25
            apm, mu[1]: 1.250000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[2]: 6.666666666666667
            mpm, mu[2]: 6.666666666666666666666666666666666666666666666666666666666666666666667
            dpm, mu[2]: 6.666666666666666666666666666666666666666666666666666666666666666666667
            gpm, mu[2]: 6.666666666666666666666666666666666666666666666666666666666666666666666643
            apm, mu[2]: [6.666666666666666666666666666666666666666666666666666666666666666666667 +/- 4.30e-70]

            fpm, mu[3]: 67.5
            mpm, mu[3]: 67.5
            dpm, mu[3]: 67.5
            gpm, mu[3]: 67.5
            apm, mu[3]: 67.50000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[4]: 1280.0
            mpm, mu[4]: 1280.0
            dpm, mu[4]: 1280
            gpm, mu[4]: 1280.0
            apm, mu[4]: 1280.000000000000000000000000000000000000000000000000000000000000000000



|newpage|

.. method:: dist_pareto.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following an Pareto distribution. The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> k = 2; a = 5; k1=4; gui.setdps(70)
        >>> for i in range(1, k1+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_pareto(k, a).cumulants(i)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 1.25
            mpm, kappa[1]: 1.25
            dpm, kappa[1]: 1.25
            gpm, kappa[1]: 1.25
            apm, kappa[1]: 1.250000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[2]: 0.41666666666666696
            mpm, kappa[2]: 0.4166666666666666666666666666666666666666666666666666666666666666666666
            dpm, kappa[2]: 0.416666666666666666666666666666666666666666666666666666666666666666667
            gpm, kappa[2]: 0.4166666666666666666666666666666666666666666666666666666666666666666666425
            apm, kappa[2]: [0.416666666666666666666666666666666666666666666666666666666666666666667 +/- 4.30e-70]

            fpm, kappa[3]: 4.21875
            mpm, kappa[3]: 4.21875
            dpm, kappa[3]: 4.218750
            gpm, kappa[3]: 4.21875
            apm, kappa[3]: 4.218750000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[4]: 196.66666666666697
            mpm, kappa[4]: 196.6666666666666666666666666666666666666666666666666666666666666666666
            dpm, kappa[4]: 196.666666666666666666666666666666666666666666666666666666666666666668
            gpm, kappa[4]: 196.6666666666666666666666666666666666666666666666666666666666666666666419
            apm, kappa[4]: [196.666666666666666666666666666666666666666666666666666666666666666667 +/- 5.31e-67]








