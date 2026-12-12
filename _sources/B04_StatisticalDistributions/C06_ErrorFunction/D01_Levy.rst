

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




.. _rst_dist_levy: 

Lévy distribution
===============================================================================


The following functions return the pdf, cdf, qtf or boost class of the Lévy distribution with location `a \in \mathbb{R}`,  scale `b > 0` and the support interval `(a, +\infty)`.

See also  Wikipedia :cite:p:`WikipediaDis40`, :cite:t:`Ehrhardt2018` (3.9.16).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy.cs>`__. 




|cr|

.. _Ctx_LevyPdf:

.. method:: math53.levy_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Lévy distribution:

    .. math:: \text{pdf}(x) = \sqrt{\frac{b}{2\pi}} \frac{e^ {-\frac{b}{2(x-a)}}}{(x-a)^{3/2}}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6
        >>> print('math53:', math53.levy_pdf(a, b, x))
        >>> print(' dreal:', dreal.dist_levy(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_levy(a, b).pdf(x))
            math53: 0.14921450360423644
             dreal: 0.14921450360423652
               fpm: 0.149214503604236



|cr|

.. _Ctx_LevyCdf:

.. method:: math53.levy_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Lévy distribution:

    .. math:: \text{cdf}(x) = \text{erfc} \left( \sqrt{\frac{b}{2(x-a)}} \right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6;
        >>> print('math53:', math53.levy_cdf(a, b, x))
        >>> print(' dreal:', dreal.dist_levy(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_levy(a, b).cdf(x))
            math53: 0.2635524772829727
             dreal: 0.2635524772829727
               fpm: 0.26355247728297565



|cr|

.. _Ctx_LevyQtf:

.. method:: math53.levy_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Lévy distribution:

    .. math:: \text{qtf}(q) = a + \frac{b}{2 (\text{erfc}^{-1}(q))^2}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; q = 0.9;
        >>> print('math53:', math53.levy_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_levy(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_levy(a, b).qtf(q))
            math53: 125.65623535403354
             dreal: 125.65623535403354
               fpm: 125.65623535403348




|cr|


.. py:class:: ctx.dist_levy(a, b)

    Returns an instance of the ``dist_levy`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_levy = mpm.dist_levy(a=-1, b=2) # create a Lévy distribution with a=-1 and b=2
        >>> dist_levy.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.14921450360423641')




|newpage|

.. method:: dist_levy.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a Lévy distribution:

    .. math:: \text{pdf}_X(x) = \sqrt{\frac{b}{2\pi}} \frac{e^ {-\frac{b}{2(x-a)}}}{(x-a)^{3/2}}.

    The following function from `D01_Levy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        print('<H2 Title="demo_manual_plot_pdf()">')
        gui_plot(ctx = dreal, target = 'pdf', a = [1, 2, 3], b = [4, 6, 8],  xlim = [0, 20])
        print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy/dreal_dist_levy_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).pdf(x)))
            fpm:  0.149214503604236
            mpm:  0.14921450360423642807000791599879119222023077777626941198330487196850120559966102
            dpm:  0.14921450360423642807000791599879119222023077777626941198330487196850120559966101
            gpm:  0.1492145036042364280700079159987911922202307777762694119833048719685012055996610158
            apm: [0.14921450360423642807000791599879119222023077777626941198330487196850120559966102 +/- 7.08e-81]
          sreal:  0.1492145
          dreal:  0.149214503604237
          ereal:  0.14921450360423642806
          qreal:  0.149214503604236428070007915998791
          oreal:  0.14921450360423642807000791599879119222023077777626941198330487196850121
          mreal:  0.14921450360423642807000791599879119222023077777626941198330487196850120559966101



|newpage|


.. method:: dist_levy.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a Lévy distribution:

    .. math:: \text{cdf}_X(x) = \text{erfc} \left( \sqrt{\frac{b}{2(x-a)}} \right).


    The following function from `D01_Levy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [1, 2, 3], b = [4, 6, 8],  xlim = [0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy/dreal_dist_levy_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).cdf(x)))
            fpm:  0.263552477282976
            mpm:  0.26355247728297273037377594644737647834912521134362548455610158729864661277559342
            dpm:  0.26355247728297273037377594644737647834912521134362548455610158729864661277559341
            gpm:  0.2635524772829727303737759464473764783491252113436254845561015872986466127755934199
            apm: [0.26355247728297273037377594644737647834912521134362548455610158729864661277559342 +/- 6.35e-81]
          sreal:  0.2635525
          dreal:  0.263552477282973
          ereal:  0.26355247728297273037
          qreal:  0.263552477282972730373775946447376
          oreal:  0.26355247728297273037377594644737647834912521134362548455610158729864661
          mreal:  0.26355247728297273037377594644737647834912521134362548455610158729864661277559342




|newpage|

.. method:: dist_levy.sf(x)

    Returns `\text{sf}_X(x)`, the survival function function (sf) of a random variable `X`, following a Lévy distribution:

    .. math:: \text{sf}_X(x) = \text{erf} \left( \sqrt{\frac{b}{2(x-a)}} \right).


    The following function from `D01_Levy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [1, 2, 3], b = [4, 6, 8],  xlim = [0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy/dreal_dist_levy_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).sf(x)))
            fpm:  0.736447522717024
            mpm:  0.73644752271702726962622405355262352165087478865637451544389841270135338722440658
            dpm:  0.73644752271702726962622405355262352165087478865637451544389841270135338722440659
            gpm:  0.7364475227170272696262240535526235216508747886563745154438984127013533872244065795
            apm: [0.73644752271702726962622405355262352165087478865637451544389841270135338722440658 +/- 6.32e-81]
          sreal:  0.7364475
          dreal:  0.736447522717027
          ereal:  0.73644752271702726963
          qreal:  0.736447522717027269626224053552624
          oreal:  0.73644752271702726962622405355262352165087478865637451544389841270135339
          mreal:  0.73644752271702726962622405355262352165087478865637451544389841270135338722440658





|newpage|

.. method:: dist_levy.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following a Lévy distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D01_Levy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [1, 2, 3], b = [4, 6, 8],  xlim = [0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy/dreal_dist_levy_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).hf(x)))
            fpm:  0.202613898480817
            mpm:  0.2026138984808163121960823842128785218225450088877090832599736928884998753990295
            dpm:  0.20261389848081631219608238421287852182254500888770908325997369288849987539902949
            gpm:  0.2026138984808163121960823842128785218225450088877090832599736928884998753990295049
            apm: [0.20261389848081631219608238421287852182254500888770908325997369288849987539902950 +/- 7.00e-81]
          sreal:  0.2026139
          dreal:  0.202613898480816
          ereal:  0.20261389848081631219
          qreal:  0.202613898480816312196082384212879
          oreal:  0.20261389848081631219608238421287852182254500888770908325997369288849988
          mreal:  0.2026138984808163121960823842128785218225450088877090832599736928884998753990295




|newpage|

.. method:: dist_levy.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a Lévy distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D01_Levy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [1, 2, 3], b = [4, 6, 8],  xlim = [0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy/dreal_dist_levy_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).chf(x)))
            fpm:  0.305917297869169
            mpm:  0.30591729786916535024439368350099243823896341175777543619866388897501317891245677
            dpm:  0.30591729786916535024439368350099243823896341175777543619866388897501317891245680
            gpm:  0.3059172978691653502443936835009924382389634117577754361986638889750131789124567813
            apm: [0.3059172978691653502443936835009924382389634117577754361986638889750131789124568 +/- 3.06e-80]
          sreal:  0.3059173
          dreal:  0.305917297869165
          ereal:  0.30591729786916535024
          qreal:  0.305917297869165350244393683500992
          oreal:  0.30591729786916535024439368350099243823896341175777543619866388897501319
          mreal:  0.30591729786916535024439368350099243823896341175777543619866388897501317891245677











|newpage|

.. method:: dist_levy.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function function (qtf) of a random variable `X`, following a Lévy distribution:

    .. math:: \text{qtf}_X(q) = a + \frac{b}{2 (\text{erfc}^{-1}(q))^2}.

    where  `\text{erfc}(\cdot)` and  `\text{erfc}^{-1}(\cdot)` denote the complementary error function and its functional inverse, respectively. 


    The following function from `D01_Levy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [1, 2, 3], b = [4, 6, 8], xlim = [0.0, 1.0], ylim = [0, 60])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy/dreal_dist_levy_qtf  .*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).qtf(q)))
            fpm:  125.656235354033
            mpm:  125.65623535403348776211373298846903771426373234045320085357840622612203589043848
            dpm:  125.65623535403348776211373298846903771426373234045320085357840622612203589043848
            gpm:  125.6562353540334877621137329884690377142637323404532008535784062261220358904384785
            apm: [125.65623535403348776211373298846903771426373234045320085357840622612203589043848 +/- 6.91e-78]
          sreal:  125.6562
          dreal:  125.656235354034
          ereal:  125.65623535403348771
          qreal:  125.656235354033487762113732988469
          oreal:  125.65623535403348776211373298846903771426373234045320085357840622612204
          mreal:  125.65623535403348776211373298846903771426373234045320085357840622612203589043849





|newpage|

.. method:: dist_levy.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function function (isf) of a random variable `X`, following a Lévy distribution:

    .. math:: \text{isf}_X(q) = a + \frac{b}{2 (\text{erf}^{-1}(q))^2}.


    where  `\text{erfc}(\cdot)` and  `\text{erfc}^{-1}(\cdot)` denote the complementary error function and its functional inverse, respectively. 


    The following function from `D01_Levy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [1, 2, 3], b = [4, 6, 8], xlim = [0.0, 1.0], ylim = [0, 60])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy/dreal_dist_levy_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).isf(q)))
            fpm:  -0.26077698106361
            mpm:  -0.26077698106361024069592916850552386561892080415443725982449444451222571711513726
            dpm:  -0.26077698106361024069592916850552386561892080415443725982449444451222571711513723
            gpm:  -0.2607769810636102406959291685055238656189208041544372598244944445122257171151372182
            apm: [-0.2607769810636102406959291685055238656189208041544372598244944445122257171151373 +/- 6.38e-80]
          sreal:  -0.2607769
          dreal:  -0.26077698106361
          ereal:  -0.26077698106361024065
          qreal:  -0.260776981063610240695929168505524
          oreal:  -0.26077698106361024069592916850552386561892080415443725982449444451222572
          mreal:  -0.26077698106361024069592916850552386561892080415443725982449444451222571711513724




|newpage|

.. method:: dist_levy.mode()

    Returns the mode of a random variable `X`, following an Lévy distribution. 

    .. math:: \text{mode}_X = a + \frac{b}{3}.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).mode()))
            fpm:  -0.333333333333333
            mpm:  -0.33333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm:  -0.33333333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm:  -0.3333333333333333333333333333333333333333333333333333333333333333333333333333333337
            apm: [-0.33333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 4.74e-81]
          sreal:  -0.3333333
          dreal:  -0.333333333333333
          ereal:  -0.33333333333333333332
          qreal:  -0.333333333333333333333333333333333
          oreal:  -0.33333333333333333333333333333333333333333333333333333333333333333333333
          mreal:  -0.33333333333333333333333333333333333333333333333333333333333333333333333333333333



|cr|

.. method:: dist_levy.median()

    Returns the median of a random variable `X`, following an Lévy distribution:

    .. math:: \text{median}_X =  \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).median()))
            fpm:  3.39621867663546
            mpm:  3.3962186766354648079993559061593544466430476501719510918469083743980351015258813
            dpm:  3.3962186766354648079993559061593544466430476501719510918469083743980351015258814
            gpm:  3.396218676635464807999355906159354446643047650171951091846908374398035101525881383
            apm: [3.3962186766354648079993559061593544466430476501719510918469083743980351015258813 +/- 4.72e-80]
          sreal:  3.396218
          dreal:  3.39621867663546
          ereal:  3.3962186766354648089
          qreal:  3.39621867663546480799935590615935
          oreal:  3.3962186766354648079993559061593544466430476501719510918469083743980352
          mreal:  3.3962186766354648079993559061593544466430476501719510918469083743980351015258814



|cr|

.. method:: dist_levy.mean()

    Returns ``NaN``, since the mean does not exist.



|cr|

.. method:: dist_levy.variance()

    Returns ``NaN``, since the variance does not exist.



|cr|

.. method:: dist_levy.stdev()

    Returns ``NaN``, since the standard deviation does not exist.



|cr|

.. method:: dist_levy.skewness()

    Returns ``NaN``, since the skewness does not exist.


|cr|

.. method:: dist_levy.kurtosis()

    Returns ``NaN``, since the kurtosis does not exist.


|cr|

.. method:: dist_levy.kurtosis_excess()

    Returns ``NaN``, since the kurtosis excess does not exist.



|cr|

.. method:: dist_levy.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Lévy distribution:

    .. math:: \text{SupportLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).support_lower_endpoint()))
            fpm:  -1
            mpm:  -1.0
            dpm:  -1
            gpm:  -1.0
            apm:  -1.00000000000000000000000000000000000000000000000000000000000
          sreal:  -1
          dreal:  -1
          ereal:  -1
          qreal:  -1
          oreal:  -1
          mreal:  -1


|cr|

.. method:: dist_levy.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Lévy distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).support_upper_endpoint()))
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

.. method:: dist_levy.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Lévy distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).range_lower_endpoint()))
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

.. method:: dist_levy.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Lévy distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_levy(a, b).range_upper_endpoint()))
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

.. method:: dist_levy.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a Lévy distribution:

    .. math:: C_X(t) = e^{i \mu t - \sqrt{-2 i bt}}.


    The following function from `D01_Levy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [6], b = [8], tlim = [-2, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D01_Levy/fpm_dist_levy_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 4; t = 0.5; gui.setdps(35)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_levy(a, b).c_x(t)))
            fpm:  (0.222557111019439, 0.0978472222223887)
            mpm:  (0.22255711101943859565177718274593022, 0.097847222222388722149542844806464042)
            dpm:  (0.22255711101943859565177718274593022, 0.097847222222388722149542844806464044)
            gpm:  (0.22255711101943859565177718274593022384, 0.097847222222388722149542844806464041669)
            apm: ([0.22255711101943859565177718274593022 +/- 5.08e-36], [0.09784722222238872214954284480646404 +/- 2.15e-36])





|newpage|

.. method:: dist_levy.m_x(t)

    Returns ``NaN``, since the moment generating function does not exist.




|cr|

.. method:: dist_levy.k_x(t, k = 0)

    Returns ``NaN``, since the cumulant generating function does not exist.





|cr|

.. method:: dist_levy.moments(k)

    Returns ``NaN``, since moments do not exist.



|cr|

.. method:: dist_levy.cumulants(k)

    Returns ``NaN``, since cumulants do not exist.





