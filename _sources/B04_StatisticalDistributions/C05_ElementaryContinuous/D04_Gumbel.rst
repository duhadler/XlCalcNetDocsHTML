

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_gumbel: 

Gumbel (Generalized Extreme Value distribution Type-I) distribution
-------------------------------------------------------------------------------


The Gumbel (or Extreme Value Type I )distribution is a continuous probability distribution with parameters `a \in \mathbb{R}` (location), `b > 0` (scale), and the support interval `(-\infty, +\infty)`.


See also Wikipedia :cite:p:`WikipediaDis13`, MathWorld :cite:p:`WolframDis13`, BoostMath :cite:p:`BoostDis13`, :cite:t:`CharfunDis13`, :cite:t:`Ehrhardt2018` (3.9.8).

Note: In MathWorld/Mathematica, the Gumbel (Maximum) distribution is called the ExtremeValueDistribution, and the Gumbel (Minimum) distribution is called the GumbelDistribution.

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel.cs>`__. 



|cr|

.. _Ctx_GumbelPdf:

.. method:: math53.gumbel_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Gumbel distribution:

    .. math:: \text{pdf}(x) = \frac{e^{-(x-a)/b}}{b} e^{-e^{-(x-a)/b}}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6;
        >>> print('math53:', math53.gumbel_pdf(a,b,x))
        >>> print(' dreal:', dreal.dist_gumbel(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_gumbel(a, b).pdf(x))
            math53: 0.31701327275428975
             dreal: 0.31701327275428975
               fpm: 0.31701327275428975


|cr|

.. _Ctx_GumbelCdf:

.. method:: math53.gumbel_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Gumbel distribution:

    .. math:: \text{cdf}(x) = e^{-e^{-(x-a)/b}}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6;
        >>> print('math53:', math53.gumbel_cdf(a,b,x))
        >>> print(' dreal:', dreal.dist_gumbel(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_gumbel(a, b).cdf(x))
            math53: 0.5776358442589156
             dreal: 0.5776358442589156
               fpm: 0.5776358442589157



|cr|

.. _Ctx_GumbelQtf:

.. method:: math53.gumbel_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Gumbel distribution:

    .. math:: \text{qtf}(q) =  a - b \log(-\log(q)).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; q = 0.9;
        >>> print('math53:', math53.gumbel_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_gumbel(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_gumbel(a, b).qtf(q))
            math53: 2.2503673273124454
             dreal: 2.2503673273124454
               fpm: 2.25036732731245



|cr|


.. py:class:: ctx.dist_gumbel(a, b)

    Returns an instance of the ``dist_gumbel`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_gumbel = mpm.dist_gumbel(a=0, b=1) # create a Gumbel distribution with a=0 and b=1
        >>> dist_gumbel.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.31701327275428975')


|newpage|

.. method:: dist_gumbel.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{pdf}_X(x) = \frac{e^{-(x-a)/b}}{b} e^{e^{-(x-a)/b}}.

    The following function from `D04_Gumbel.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [-5.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel/dreal_dist_gumbel_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).pdf(x)))
            fpm:  0.31701327275429
            mpm:  0.3170132727542897192629417951152406431330420345568187120917797504267062650252658
            dpm:  0.31701327275428971926294179511524064313304203455681871209177975042670626502526579
            gpm:  0.3170132727542897192629417951152406431330420345568187120917797504267062650252657973
            apm: [0.31701327275428971926294179511524064313304203455681871209177975042670626502526580 +/- 6.31e-81]
          sreal:  0.3170133
          dreal:  0.31701327275429
          ereal:  0.31701327275428971926
          qreal:  0.317013272754289719262941795115241
          oreal:  0.31701327275428971926294179511524064313304203455681871209177975042670626
          mreal:  0.3170132727542897192629417951152406431330420345568187120917797504267062650252658





|newpage|


.. method:: dist_gumbel.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{cdf}_X(x) = e^{e^{-(x-a)/b}}.


    The following function from `D04_Gumbel.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [-5.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel/dreal_dist_gumbel_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).cdf(x)))
            fpm:  0.577635844258916
            mpm:  0.57763584425891560628089138990094831995939200513864701069880859529847712988194155
            dpm:  0.57763584425891560628089138990094831995939200513864701069880859529847712988194155
            gpm:  0.5776358442589156062808913899009483199593920051386470106988085952984771298819415531
            apm: [0.57763584425891560628089138990094831995939200513864701069880859529847712988194155 +/- 4.06e-81]
          sreal:  0.5776359
          dreal:  0.577635844258916
          ereal:  0.57763584425891560626
          qreal:  0.577635844258915606280891389900948
          oreal:  0.57763584425891560628089138990094831995939200513864701069880859529847713
          mreal:  0.57763584425891560628089138990094831995939200513864701069880859529847712988194155





|newpage|

.. method:: dist_gumbel.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{sf}_X(x) = 1 - e^{e^{-(x-a)/b}} = -\text{expm1}(-e^{-(x-a)/b}).


    The following function from `D04_Gumbel.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [-5.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel/dreal_dist_gumbel_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).sf(x)))
            fpm:  0.422364155741084
            mpm:  0.42236415574108439371910861009905168004060799486135298930119140470152287011805845
            dpm:  0.42236415574108439371910861009905168004060799486135298930119140470152287011805845
            gpm:  0.4223641557410843937191086100990516800406079948613529893011914047015228701180584469
            apm: [0.42236415574108439371910861009905168004060799486135298930119140470152287011805845 +/- 4.59e-81]
          sreal:  0.4223641
          dreal:  0.422364155741084
          ereal:  0.42236415574108439371
          qreal:  0.422364155741084393719108610099052
          oreal:  0.42236415574108439371910861009905168004060799486135298930119140470152287
          mreal:  0.42236415574108439371910861009905168004060799486135298930119140470152287011805845




|newpage|

.. method:: dist_gumbel.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D04_Gumbel.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [-5.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel/dreal_dist_gumbel_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).hf(x)))
            fpm:  0.750568599264905
            mpm:  0.75056859926490457963249603014724231219713728892133505724329187066882471463865324
            dpm:  0.75056859926490457963249603014724231219713728892133505724329187066882471463865321
            gpm:  0.7505685992649045796324960301472423121971372889213350572432918706688247146386532361
            apm: [0.7505685992649045796324960301472423121971372889213350572432918706688247146386532 +/- 4.28e-80]
          sreal:  0.7505687
          dreal:  0.750568599264905
          ereal:  0.75056859926490457964
          qreal:  0.750568599264904579632496030147242
          oreal:  0.7505685992649045796324960301472423121971372889213350572432918706688247
          mreal:  0.75056859926490457963249603014724231219713728892133505724329187066882471463865323




|newpage|

.. method:: dist_gumbel.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D04_Gumbel.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [-5.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel/dreal_dist_gumbel_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).chf(x)))
            fpm:  0.861887408758286
            mpm:  0.86188740875828581323877866607646741551443705756998541896912802065676533645142737
            dpm:  0.86188740875828581323877866607646741551443705756998541896912802065676533645142735
            gpm:  0.8618874087582858132387786660764674155144370575699854189691280206567653364514273716
            apm: [0.86188740875828581323877866607646741551443705756998541896912802065676533645142737 +/- 6.87e-81]
          sreal:  0.8618875
          dreal:  0.861887408758286
          ereal:  0.86188740875828581326
          qreal:  0.861887408758285813238778666076467
          oreal:  0.86188740875828581323877866607646741551443705756998541896912802065676535
          mreal:  0.86188740875828581323877866607646741551443705756998541896912802065676533645142736




|newpage|

.. method:: dist_gumbel.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{qtf}_X(q) =  a - b \log(-\log(q)).


    The following function from `D04_Gumbel.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [1, 1.5, 3], b = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel/dreal_dist_gumbel_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).qtf(q)))
            fpm:  2.25036732731245
            mpm:  2.2503673273124452863254800521260336760197862991346585818843182702531035015090664
            dpm:  2.2503673273124452863254800521260336760197862991346585818843182702531035015090663
            gpm:  2.250367327312445286325480052126033676019786299134658581884318270253103501509066383
            apm: [2.2503673273124452863254800521260336760197862991346585818843182702531035015090664 +/- 5.01e-80]
          sreal:  2.250367
          dreal:  2.25036732731245
          ereal:  2.2503673273124452862
          qreal:  2.25036732731244528632548005212603
          oreal:  2.2503673273124452863254800521260336760197862991346585818843182702531035
          mreal:  2.2503673273124452863254800521260336760197862991346585818843182702531035015090664




|newpage|

.. method:: dist_gumbel.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{isf}_X(q) =  a - b \log(-\text{log1p}(-q)).


    The following function from `D04_Gumbel.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [1, 1.5, 3], b = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel/dreal_dist_gumbel_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).isf(q)))
            fpm:  -0.834032445247956
            mpm:  -0.83403244524795579980321304785753909550687112836567991736480173924393825237964547
            dpm:  -0.83403244524795579980321304785753909550687112836567991736480173924393825237964548
            gpm:  -0.8340324452479557998032130478575390955068711283656799173648017392439382523796454686
            apm: [-0.8340324452479557998032130478575390955068711283656799173648017392439382523796455 +/- 4.52e-80]
          sreal:  -0.8340324
          dreal:  -0.834032445247956
          ereal:  -0.83403244524795579971
          qreal:  -0.834032445247955799803213047857539
          oreal:  -0.83403244524795579980321304785753909550687112836567991736480173924393827
          mreal:  -0.83403244524795579980321304785753909550687112836567991736480173924393825237964548






|newpage|

.. method:: dist_gumbel.mode()

    Returns the mode of a random variable `X`, following an Gumbel distribution. 

    .. math:: \text{mode}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).mode()))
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

.. method:: dist_gumbel.median()

    Returns the median of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).median()))
            fpm:  0.366512920581664
            mpm:  0.36651292058166432701243915823266946945426344783710526305367771367056161531935274
            dpm:  0.36651292058166432701243915823266946945426344783710526305367771367056161531935273
            gpm:  0.3665129205816643270124391582326694694542634478371052630536777136705616153193527385
            apm: [0.36651292058166432701243915823266946945426344783710526305367771367056161531935274 +/- 2.20e-81]
          sreal:  0.3665129
          dreal:  0.366512920581664
          ereal:  0.36651292058166432702
          qreal:  0.366512920581664327012439158232669
          oreal:  0.36651292058166432701243915823266946945426344783710526305367771367056161
          mreal:  0.36651292058166432701243915823266946945426344783710526305367771367056161531935274



|cr|

.. method:: dist_gumbel.mean()

    Returns the mean of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{mean}_X = a + \gamma b,

    where `\gamma` is the Euler-Mascheroni constant.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).mean()))
            fpm:  0.577215664901533
            mpm:  0.57721566490153286060651209008240243104215933593992359880576723488486772677766467
            dpm:  0.57721566490153286060651209008240243104215933593992359880576723488486772677766467
            gpm:  0.5772156649015328606065120900824024310421593359399235988057672348848677267776646705
            apm: [0.57721566490153286060651209008240243104215933593992359880576723488486772677766467 +/- 1.03e-81]
          sreal:  0.5772157
          dreal:  0.577215664901533
          ereal:  0.57721566490153286062
          qreal:  0.577215664901532860606512090082402
          oreal:  0.57721566490153286060651209008240243104215933593992359880576723488486773
          mreal:  0.57721566490153286060651209008240243104215933593992359880576723488486772677766467



|cr|

.. method:: dist_gumbel.variance()

    Returns the variance of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{variance}_X = \frac{\pi^2}{6} b^2

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).variance()))
            fpm:  1.64493406684823
            mpm:  1.6449340668482264364724151666460251892189499012067984377355582293700074704032009
            dpm:  1.6449340668482264364724151666460251892189499012067984377355582293700074704032009
            gpm:  1.6449340668482264364724151666460251892189499012067984377355582293700074704032009
            apm: [1.6449340668482264364724151666460251892189499012067984377355582293700074704032009 +/- 3.02e-80]
          sreal:  1.644934
          dreal:  1.64493406684823
          ereal:  1.6449340668482264365
          qreal:  1.64493406684822643647241516664602
          oreal:  1.6449340668482264364724151666460251892189499012067984377355582293700075
          mreal:  1.6449340668482264364724151666460251892189499012067984377355582293700074704032009



|cr|

.. method:: dist_gumbel.stdev()

    Returns the standard deviation of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{stdev}_X = \frac{\pi b}{\sqrt{6}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).stdev()))
            fpm:  1.28254983016186
            mpm:  1.2825498301618640955440363596710064114672606675640923231013896067563988235130221
            dpm:  1.2825498301618640955440363596710064114672606675640923231013896067563988235130221
            gpm:  1.282549830161864095544036359671006411467260667564092323101389606756398823513022112
            apm: [1.2825498301618640955440363596710064114672606675640923231013896067563988235130221 +/- 3.98e-81]
          sreal:  1.28255
          dreal:  1.28254983016186
          ereal:  1.2825498301618640956
          qreal:  1.28254983016186409554403635967101
          oreal:  1.2825498301618640955440363596710064114672606675640923231013896067563988
          mreal:  1.2825498301618640955440363596710064114672606675640923231013896067563988235130221



|cr|

.. method:: dist_gumbel.skewness()

    Returns the skewness of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{skewness}_X = \frac{12 \sqrt{6} \zeta(3)}{\pi^3}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).skewness()))
            fpm:  1.13954709940465
            mpm:  1.1395470994046486574927930193898461120875997958365518247216557100852480077060707
            dpm:  1.1395470994046486574927930193898461120875997958365518247216557100852480077060707
            gpm:  1.139547099404648657492793019389846112087599795836551824721655710085248007706070669
            apm: [1.1395470994046486574927930193898461120875997958365518247216557100852480077060707 +/- 2.49e-80]
          sreal:  1.139547
          dreal:  1.13954709940465
          ereal:  1.1395470994046486575
          qreal:  1.13954709940464865753923656699342
          oreal:  1.139547099404648657539236566993423593885381706058979034423828125
          mreal:  1.139547099404648657539236566993423593885381706058979034423828125


|cr|

.. method:: dist_gumbel.kurtosis()

    Returns the kurtosis of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{kurtosis}_X = \frac{27}{5}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).kurtosis()))
            fpm:  5.4
            mpm:  5.4
            dpm:  5.3999999999999999999999999999999999999999999999999999999999999999999999999999998
            gpm:  5.399999999999999999999999999999999999999999999999999999999999999999999999999999818
            apm: [5.4000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 3.32e-80]
          sreal:  5.4
          dreal:  5.4
          ereal:  5.4000000000000000001
          qreal:  5.4
          oreal:  5.4
          mreal:  5.4


|cr|

.. method:: dist_gumbel.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{KurtosisExcess}_X =  \frac{12}{5}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).kurtosis_excess()))
            fpm:  2.4
            mpm:  2.4
            dpm:  2.3999999999999999999999999999999999999999999999999999999999999999999999999999998
            gpm:  2.399999999999999999999999999999999999999999999999999999999999999999999999999999822
            apm: [2.4000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.06e-80]
          sreal:  2.4
          dreal:  2.4
          ereal:  2.4000000000000000001
          qreal:  2.4
          oreal:  2.4
          mreal:  2.4


|cr|

.. method:: dist_gumbel.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{SupportLowerEndpoint}_X = \text{ctx.lowestvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).support_lower_endpoint()))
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

.. method:: dist_gumbel.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).support_upper_endpoint()))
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

.. method:: dist_gumbel.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).range_lower_endpoint()))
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

.. method:: dist_gumbel.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Gumbel distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).range_upper_endpoint()))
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

.. method:: dist_gumbel.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an Gumbel distribution:

    .. math:: C_X(t) = \Gamma(1 - i b t) e^{i a t}.


    The following function from `D04_Gumbel.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [0.5], b = [2.0], tlim = [-4, 4])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel/fpm_dist_gumbel_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_gumbel(a, b).c_x(t)))
            fpm:  (0.552328332922556, 0.175145907186571)
            mpm:  (0.55232833292255638831413551206446219, 0.17514590718657089697556751619812549)
            dpm:  (0.55232833292255638831413551206446219, 0.17514590718657089697556751619812549)
            gpm:  (0.55232833292255638831413551206446218981, 0.17514590718657089697556751619812549002)
            apm: ([0.55232833292255638831413551206446219 +/- 2.97e-36], [0.17514590718657089697556751619812549 +/- 1.18e-36])




|newpage|

.. method:: dist_gumbel.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an Gumbel distribution:

    .. math:: M_X(t) =  \Gamma(1 - b t) e^{a t}.


    The following function from `D04_Gumbel.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [0.5, 1.5, 3], b = [2, 3, 4], tlim = [-2, 0.24])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel/fpm_dist_gumbel_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).m_x(t)))
            fpm:  9.51350769866873
            mpm:  9.513507698668731836292487177265402192550578626088377343050000770434265383322821
            dpm:  9.513507698668731836292487177265402192550578626088377343050000770434265383322821
            gpm:  9.513507698668731836292487177265402192550578626088377343050000770434265383322821033
            apm: [9.513507698668731836292487177265402192550578626088377343050000770434265383322821 +/- 2.25e-79]





|newpage|

.. method:: dist_gumbel.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an Gumbel distribution:

    .. math:: K_X(t) = a t + \log (\Gamma(1 - b t)).


    The following function from `D04_Gumbel.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [0.5, 1.5, 3], b = [2, 3, 4], tlim = [-2, 0.24])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D04_Gumbel/fpm_dist_gumbel_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gumbel(a, b).k_x(t)))
            fpm:  2.25271265173421
            mpm:  2.25271265173420595986970164636849511861562722229495376504173983007887029828946187029840543
            dpm:  2.25271265173420595986970164636849511861562722229495376504173983007887029828946187029840543
            gpm:  2.2527126517342059598697016463684951186156272222949537650417398300788702982894618702984054328
            apm: [2.25271265173420595986970164636849511861562722229495376504173983007887029828946187029840543 +/- 3.47e-90]








|newpage|

.. method:: dist_gumbel.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, 
    following an Gumbel distribution. The moments are calculated from the cumulants.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_gumbel(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 0.5772156649015329
            mpm, mu[1]: 0.57721566490153286060651209008240243104215933593992359880576723488486772677766467
            dpm, mu[1]: 0.57721566490153286060651209008240243104215933593992359880576723488486772677766467
            gpm, mu[1]: 0.5772156649015328606065120900824024310421593359399235988057672348848677267776646705
            apm, mu[1]: [0.57721566490153286060651209008240243104215933593992359880576723488486772677766467 +/- 1.03e-81]

            fpm, mu[2]: 1.978111990655945
            mpm, mu[2]: 1.9781119906559451107907913030012694158783670414564281808863915673722732640989575
            dpm, mu[2]: 1.9781119906559451107907913030012694158783670414564281808863915673722732640989576
            gpm, mu[2]: 1.978111990655945110790791303001269415878367041456428180886391567372273264098957569
            apm, mu[2]: [1.9781119906559451107907913030012694158783670414564281808863915673722732640989575 +/- 4.54e-80]

            fpm, mu[3]: 5.4448744564853175
            mpm, mu[3]: 5.4448744564853177340993610041376506895716686944353825656479869243027910942333842
            dpm, mu[3]: 5.4448744564853177340993610041376506895716686944353825656479869243027910942333841
            gpm, mu[3]: 5.44487445648531773409936100413765068957166869443538256564798692430279109423338423
            apm, mu[3]: [5.4448744564853177340993610041376506895716686944353825656479869243027910942333841 +/- 7.51e-80]

            fpm, mu[4]: 23.5614740840256
            mpm, mu[4]: 23.561474084025604496073127056524420408653768313363169969718978934252564141968643
            dpm, mu[4]: 23.561474084025604496073127056524420408653768313363169969718978934252564141968643
            gpm, mu[4]: 23.56147408402560449607312705652442040865376831336316996971897893425256414196864291
            apm, mu[4]: [23.561474084025604496073127056524420408653768313363169969718978934252564141968643 +/- 4.85e-79]



|newpage|

.. method:: dist_gumbel.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, 
    following an Gumbel distribution:  

    .. math:: \kappa_{X}(n) = (n-1)! \zeta(n).


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_gumbel(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 0.5772156649015329
            mpm, kappa[1]: 0.57721566490153286060651209008240243104215933593992359880576723488486772677766467
            dpm, kappa[1]: 0.57721566490153286060651209008240243104215933593992359880576723488486772677766467
            gpm, kappa[1]: 0.5772156649015328606065120900824024310421593359399235988057672348848677267776646705
            apm, kappa[1]: [0.57721566490153286060651209008240243104215933593992359880576723488486772677766467 +/- 1.03e-81]

            fpm, kappa[2]: 1.6449340668482264
            mpm, kappa[2]: 1.6449340668482264364724151666460251892189499012067984377355582293700074704032009
            dpm, kappa[2]: 1.6449340668482264364724151666460251892189499012067984377355582293700074704032009
            gpm, kappa[2]: 1.6449340668482264364724151666460251892189499012067984377355582293700074704032009
            apm, kappa[2]: [1.6449340668482264364724151666460251892189499012067984377355582293700074704032009 +/- 3.02e-80]

            fpm, kappa[3]: 2.4041138063191885
            mpm, kappa[3]: 2.4041138063191885707994763230228999815299725846809977635845431106836764115726262
            dpm, kappa[3]: 2.4041138063191885707994763230228999815299725846809977635845431106836764115726262
            gpm, kappa[3]: 2.404113806319188570799476323022899981529972584680997763584543110683676411572626202
            apm, kappa[3]: [2.4041138063191885707994763230228999815299725846809977635845431106836764115726262 +/- 2.77e-80]

            fpm, kappa[4]: 6.493939402266829
            mpm, kappa[4]: 6.4939394022668291490960221792470074166485057115123614460978572926647236971218131
            dpm, kappa[4]: 6.4939394022668291490960221792470074166485057115123614460978572926647236971218128
            gpm, kappa[4]: 6.493939402266829149096022179247007416648505711512361446097857292664723697121812803
            apm, kappa[4]: [6.4939394022668291490960221792470074166485057115123614460978572926647236971218131 +/- 3.70e-80]









