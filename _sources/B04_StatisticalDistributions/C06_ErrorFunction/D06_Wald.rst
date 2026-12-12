

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_wald: 

Wald (or Inverse Gaussian) distribution 
===============================================================================

The Wald (or inverse Gaussian) distribution is a continuous probability distribution with mean `a>0`,  scale `b > 0`, and  the support interval `(0, +\infty)`.

See also Wikipedia :cite:p:`WikipediaDis16`, MathWorld :cite:p:`WolframDis16`, BoostMath :cite:p:`BoostDis16`, :cite:t:`CharfunDis16`, :cite:t:`Ehrhardt2018` (3.9.32).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald.cs>`__. 






|cr|

.. _Ctx_WaldPdf:

.. method:: math53.wald_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Wald distribution:

    .. math:: \text{pdf}(x) = \sqrt{\frac{b}{2\pi x^3}} \exp \left( \frac{-b(x-a)^2}{2a^2 x} \right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; x = 0.6
        >>> print('math53:', math53.wald_pdf(a, b, x))
        >>> print(' dreal:', dreal.dist_wald(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_wald(a, b).pdf(x))
            math53: 0.9297931155847731
             dreal: 0.9297931155847731
               fpm: 0.929793115584773



|cr|

.. _Ctx_WaldCdf:

.. method:: math53.wald_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Wald distribution:

    .. math:: \text{cdf}(x) =  \Phi\left(\sqrt{\frac{b}{x}} \left(\frac{x}{a}-1\right)\right) + \exp \left( \frac{2b}{a} \right) \Phi\left(-\sqrt{\frac{b}{x}} \left(\frac{x}{a}+1\right)\right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; x = 0.6;
        >>> print('math53:', math53.wald_cdf(a, b, x))
        >>> print(' dreal:', dreal.dist_wald(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_wald(a, b).cdf(x))
            math53: 0.32779641735979226
             dreal: 0.3277964173597924
               fpm: 0.3277964173597886



|cr|

.. _Ctx_WaldQtf:

.. method:: math53.wald_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Wald distribution:

    There is no known closed form for `\text{qtf}(q)`: it is computed with Newton iterations where the starting values are from the corresponding Boost functions (in double precision).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; q = 0.9;
        >>> print('math53:', math53.wald_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_wald(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_wald(a, b).qtf(q))
            math53: 1.8859953361265267
             dreal: 1.885995336126527
               fpm: 1.8859953361265274




|cr|


.. py:class:: ctx.dist_wald(a, b)


    Returns an instance of the ``dist_wald`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_wald = mpm.dist_wald(a=1, b=2) # create a Wald distribution with a=1 and b=2
        >>> dist_wald.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.92979311558477307')




|newpage|

.. method:: dist_wald.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a Wald distribution:

    .. math:: \text{pdf}_X(x) = \sqrt{\frac{b}{2\pi x^3}} \exp \left( \frac{-b(x-a)^2}{2a^2 x} \right).

    The following function from `D06_Wald.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [0, 5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald/dreal_dist_wald_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).pdf(x)))
            fpm:  0.929793115584773
            mpm:  0.92979311558477315045051774550270412999670146809141883203355714309263812642621209
            dpm:  0.92979311558477315045051774550270412999670146809141883203355714309263812642621204
            gpm:  0.9297931155847731504505177455027041299967014680914188320335571430926381264262120915
            apm: [0.9297931155847731504505177455027041299967014680914188320335571430926381264262121 +/- 2.28e-80]
          sreal:  0.9297931
          dreal:  0.929793115584773
          ereal:  0.92979311558477315046
          qreal:  0.929793115584773150450517745502704
          oreal:  0.92979311558477315045051774550270412999670146809141883203355714309263812
          mreal:  0.9297931155847731504505177455027041299967014680914188320335571430926381264262121



|newpage|


.. method:: dist_wald.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a Wald distribution:

    .. math:: \text{cdf}_X(x) =  \Phi\left(\sqrt{\frac{b}{x}} \left(\frac{x}{a}-1\right)\right) + \exp \left( \frac{2b}{a} \right) \Phi\left(-\sqrt{\frac{b}{x}} \left(\frac{x}{a}+1\right)\right).


    The following function from `D06_Wald.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [0, 5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald/dreal_dist_wald_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).cdf(x)))
            fpm:  0.327796417359789
            mpm:  0.32779641735979247953463631931040874633037441597815109878390326751271714062264668
            dpm:  0.32779641735979247953463631931040874633037441597815109878390326751271714062264667
            gpm:  0.3277964173597924795346363193104087463303744159781510987839032675127171406226466778
            apm: [0.3277964173597924795346363193104087463303744159781510987839032675127171406226467 +/- 3.32e-80]
          sreal:  0.3277963
          dreal:  0.327796417359792
          ereal:  0.32779641735979247953
          qreal:  0.327796417359792479534636319310408
          oreal:  0.32779641735979247953463631931040874633037441597815109878390326751271713
          mreal:  0.32779641735979247953463631931040874633037441597815109878390326751271714062264668




|newpage|

.. method:: dist_wald.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a Wald distribution:

    .. math:: \text{sf}_X(x)  =  \Phi\left(-\sqrt{\frac{b}{x}} \left(\frac{x}{a}-1\right)\right) - \exp \left( \frac{2b}{a} \right) \Phi\left(-\sqrt{\frac{b}{x}} \left(\frac{x}{a}+1\right)\right).


    The following function from `D06_Wald.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [0, 5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald/dreal_dist_wald_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).sf(x)))
            fpm:  0.672203582640211
            mpm:  0.67220358264020752046536368068959125366962558402184890121609673248728285937735332
            dpm:  0.67220358264020752046536368068959125366962558402184890121609673248728285937735333
            gpm:  0.6722035826402075204653636806895912536696255840218489012160967324872828593773533227
            apm: [0.6722035826402075204653636806895912536696255840218489012160967324872828593773533 +/- 3.30e-80]
          sreal:  0.6722037
          dreal:  0.672203582640208
          ereal:  0.67220358264020752047
          qreal:  0.672203582640207520465363680689592
          oreal:  0.67220358264020752046536368068959125366962558402184890121609673248728287
          mreal:  0.67220358264020752046536368068959125366962558402184890121609673248728285937735333




|newpage|

.. method:: dist_wald.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following a Wald distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D06_Wald.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [0, 5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald/dreal_dist_wald_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).hf(x)))
            fpm:  1.3832016662762
            mpm:  1.383201666276210116030393026923354238285433784934732995581782578327150195084719
            dpm:  1.3832016662762101160303930269233542382854337849347329955817825783271501950847189
            gpm:  1.383201666276210116030393026923354238285433784934732995581782578327150195084718973
            apm: [1.3832016662762101160303930269233542382854337849347329955817825783271501950847190 +/- 7.26e-80]
          sreal:  1.383201
          dreal:  1.38320166627621
          ereal:  1.383201666276210116
          qreal:  1.38320166627621011603039302692335
          oreal:  1.3832016662762101160303930269233542382854337849347329955817825783271502
          mreal:  1.383201666276210116030393026923354238285433784934732995581782578327150195084719




|newpage|

.. method:: dist_wald.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a Wald distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D06_Wald.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [0, 5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald/dreal_dist_wald_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).chf(x)))
            fpm:  0.397194033981724
            mpm:  0.3971940339817293343728617648424609415048828094110933386707463408624313426068058
            dpm:  0.39719403398172933437286176484246094150488280941109333867074634086243134260680576
            gpm:  0.3971940339817293343728617648424609415048828094110933386707463408624313426068057967
            apm: [0.3971940339817293343728617648424609415048828094110933386707463408624313426068058 +/- 2.23e-80]
          sreal:  0.3971938
          dreal:  0.397194033981729
          ereal:  0.39719403398172933438
          qreal:  0.39719403398172933437286176484246
          oreal:  0.39719403398172933437286176484246094150488280941109333867074634086243132
          mreal:  0.39719403398172933437286176484246094150488280941109333867074634086243134260680579









|newpage|

.. method:: dist_wald.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a Wald distribution:

    There is no known closed form for `\text{qtf}_X(q)` or `\text{isf}_X(q)`: These functions are computed with Newton iterations where the starting values are from the corresponding Boost functions (in double precision).


    The following function from `D06_Wald.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [1, 1.5, 3], b = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald/dreal_dist_wald_qtf  .*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).qtf(q)))
            fpm:  1.88599533612653
            mpm:  1.88599533612652742716987034653333
            dpm:  1.88599533612652742716987034653333
            gpm:  1.885995336126527427169870346533329999999999999999999999999999999999999999999999999
            apm: [1.8859953361265274271698703465333300000000000000000000000000000000000000000000000 +/- 3.01e-81]
          sreal:  1.885995
          dreal:  1.88599533612653
          ereal:  1.8859953361265274275
          qreal:  1.88599533612652742716987034653333
          oreal:  1.8859953361265274271698703465333309173036348422492455847439680684191607
          mreal:  1.8859953361265274271698703465333309173036348422492455847439680684191606985708834




|newpage|

.. method:: dist_wald.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a Wald distribution:

    There is no known closed form for `\text{qtf}_X(q)` or `\text{isf}_X(q)`: These functions are computed with Newton iterations where the starting values are from the corresponding Boost functions (in double precision).


    The following function from `D06_Wald.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [1, 1.5, 3], b = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald/dreal_dist_wald_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).isf(q)))
            fpm:  0.356985116853069
            mpm:  0.356985116853068837867606953509792
            dpm:  0.356985116853068837867606953509792
            gpm:  0.3569851168530688378676069535097919999999999999999999999999999999999999999999999999
            apm: [0.35698511685306883786760695350979200000000000000000000000000000000000000000000000 +/- 5.93e-82]
          sreal:  0.3569852
          dreal:  0.356985116853069
          ereal:  0.35698511685306883793
          qreal:  0.356985116853068837867606953509792
          oreal:  0.3569851168530688378676069535097923475674510862497858986614207114149284
          mreal:  0.35698511685306883786760695350979234756745108624978589866142071141492839440287741





|newpage|

.. method:: dist_wald.mode()

    Returns the mode of a random variable `X`, following a Wald distribution. 

    .. math:: \text{mode}_X = a \left( \sqrt{1 + \frac{9 a^2}{4 b^2}} - \frac{3 a}{2 b} \right)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).mode()))
            fpm:  0.5
            mpm:  0.5
            dpm:  0.50
            gpm:  0.5
            apm:  0.50000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  0.5
          dreal:  0.5
          ereal:  0.5
          qreal:  0.5
          oreal:  0.5
          mreal:  0.5



|cr|

.. method:: dist_wald.median()

    Returns the median of a random variable `X`, following a Wald distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).median()))
            fpm:  0.804339041296002
            mpm:  0.804339041296001619206819283129706
            dpm:  0.804339041296001619206819283129706
            gpm:  0.8043390412960016192068192831297060000000000000000000000000000000000000000000000005
            apm: [0.80433904129600161920681928312970600000000000000000000000000000000000000000000000 +/- 1.60e-81]
          sreal:  0.8043392
          dreal:  0.804339041296001
          ereal:  0.80433904129600161925
          qreal:  0.804339041296001619206819283129706
          oreal:  0.80433904129600161920681928312970596083724012305559987610357242879628102
          mreal:  0.80433904129600161920681928312970596083724012305559987610357242879628101770508783



|cr|

.. method:: dist_wald.mean()

    Returns the mean of a random variable `X`, following a Wald distribution:

    .. math:: \text{mean}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).mean()))
            fpm:  1
            mpm:  1.0
            dpm:  1
            gpm:  1.0
            apm:  1.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  1
          dreal:  1
          ereal:  1
          qreal:  1
          oreal:  1
          mreal:  1



|cr|

.. method:: dist_wald.variance()

    Returns the variance of a random variable `X`, following a Wald distribution:

    .. math:: \text{variance}_X = \frac{a^3}{b}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).variance()))
            fpm:  0.5
            mpm:  0.5
            dpm:  0.5
            gpm:  0.5
            apm:  0.50000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  0.5
          dreal:  0.5
          ereal:  0.49999999999999999997
          qreal:  0.5
          oreal:  0.5
          mreal:  0.5



|cr|

.. method:: dist_wald.stdev()

    Returns the standard deviation of a random variable `X`, following a Wald distribution:

    .. math:: \text{stdev}_X = \sqrt{\frac{a^3}{b}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).stdev()))
            fpm:  0.707106781186548
            mpm:  0.70710678118654752440084436210484903928483593768847403658833986899536623923105352
            dpm:  0.70710678118654752440084436210484903928483593768847403658833986899536623923105352
            gpm:  0.7071067811865475244008443621048490392848359376884740365883398689953662392310535199
            apm: [0.70710678118654752440084436210484903928483593768847403658833986899536623923105352 +/- 2.23e-81]
          sreal:  0.7071068
          dreal:  0.707106781186548
          ereal:  0.70710678118654752438
          qreal:  0.707106781186547524400844362104849
          oreal:  0.70710678118654752440084436210484903928483593768847403658833986899536624
          mreal:  0.70710678118654752440084436210484903928483593768847403658833986899536623923105352



|cr|

.. method:: dist_wald.skewness()

    Returns the skewness of a random variable `X`, following a Wald distribution:

    .. math:: \text{skewness}_X =  3 \sqrt{ \frac{a}{b} }

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).skewness()))
            fpm:  2.12132034355964
            mpm:  2.1213203435596425732025330863145471178545078130654221097650196069860987176931606
            dpm:  2.1213203435596425732025330863145471178545078130654221097650196069860987176931606
            gpm:  2.121320343559642573202533086314547117854507813065422109765019606986098717693160555
            apm: [2.1213203435596425732025330863145471178545078130654221097650196069860987176931606 +/- 4.78e-80]
          sreal:  2.12132
          dreal:  2.12132034355964
          ereal:  2.1213203435596425731
          qreal:  2.12132034355964257320253308631455
          oreal:  2.1213203435596425732025330863145471178545078130654221097650196069860987
          mreal:  2.1213203435596425732025330863145471178545078130654221097650196069860987176931606


|cr|

.. method:: dist_wald.kurtosis()

    Returns the kurtosis of a random variable `X`, following a Wald distribution:

    .. math:: \text{kurtosis}_X =  \frac{15a}{b} + 3

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).kurtosis()))
            fpm:  10.5
            mpm:  10.5
            dpm:  10.5
            gpm:  10.5
            apm:  10.500000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  10.5
          dreal:  10.5
          ereal:  10.5
          qreal:  10.5
          oreal:  10.5
          mreal:  10.5


|cr|

.. method:: dist_wald.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following a Wald distribution:

    .. math:: \text{KurtosisExcess}_X =  \frac{15a}{b}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).kurtosis_excess()))
            fpm:  7.5
            mpm:  7.5
            dpm:  7.5
            gpm:  7.5
            apm:  7.5000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  7.5
          dreal:  7.5
          ereal:  7.5
          qreal:  7.5
          oreal:  7.5
          mreal:  7.5


|cr|

.. method:: dist_wald.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following a Wald distribution:

    .. math:: \text{SupportLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).support_lower_endpoint()))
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

.. method:: dist_wald.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following a Wald distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).support_upper_endpoint()))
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

.. method:: dist_wald.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following a Wald distribution:

    .. math:: \text{RangeLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).range_lower_endpoint()))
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

.. method:: dist_wald.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following a Wald distribution:

    .. math:: \text{RangeUpperEndpoint}_X = \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).range_upper_endpoint()))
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

.. method:: dist_wald.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a Wald distribution:

    .. math:: C_X(t) = \exp \left[  \frac{b}{a} \left( 1 - \sqrt{1 - \frac{2 a^2 it}{b}} \right)  \right] .


    The following function from `D06_Wald.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [6.0], b = [12.0], tlim = [-3, 3])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald/fpm_dist_wald_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_wald(a, b).c_x(t)))
            fpm:  (0.0117994188309059, -0.0828345744682636)
            mpm:  (0.011799418830905945947854083418, -0.0828345744682635732404955961328)
            dpm:  (0.0117994188309059459478540834181, -0.0828345744682635732404955961329)
            gpm:  (0.0117994188309059459478540834180708, -0.0828345744682635732404955961327315)
            apm: ([0.011799418830905945947854083418 +/- 2.11e-31], [-0.082834574468263573240495596133 +/- 4.33e-31])





|newpage|

.. method:: dist_wald.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a Wald distribution:

    .. math:: M_X(t) = \exp \left[  \frac{b}{a} \left( 1 - \sqrt{1 - \frac{2 a^2 t}{b}} \right)  \right].


    The following function from `D06_Wald.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [1, 1.5, 3], b = [2, 3, 4], tlim = [-2, 0.2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald/fpm_dist_wald_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; t = 0.1; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).m_x(t)))
            fpm:  1.32950090948527
            mpm:  1.32950090948526792157423499988662116274203142446891687862001929775705
            dpm:  1.329500909485267921574234999886621162742031424468916878620019297757051
            gpm:  1.329500909485267921574234999886621162742031424468916878620019297757050592
            apm: [1.329500909485267921574234999886621162742031424468916878620019297757050 +/- 5.92e-70]




|newpage|

.. method:: dist_wald.k_x(t)

    Returns `K_X(t)`, the cumulant generating function, and its `j^{\text{th}}` derivatives, `K_X^{(j)}(t), j = 1 \ldots k`, 
    of a random variable `X`, following a Wald distribution:

    .. math:: K_X(t) = \frac{b}{a} \left( 1 - \sqrt{1 - \frac{2 a^2 t}{b}} \right).


    The following function from `D06_Wald.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald  .py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [1, 1.5, 3], b = [2, 3, 4], tlim = [-2, 0.2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D06_Wald/fpm_dist_wald_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; t = 0.1; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_wald(a, b).k_x(t)))
            fpm:  0.284803615781386
            mpm:  0.2848036157813863727220080424019426090064010174344965700576761055635072
            dpm:  0.2848036157813863727220080424019426090064010174344965700576761055635076
            gpm:  0.2848036157813863727220080424019426090064010174344965700576761055635073107
            apm: [0.284803615781386372722008042401942609006401017434496570057676105563507 +/- 3.11e-70]







|newpage|

.. method:: dist_wald.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following a Wald distribution. The moments are calculated from the cumulants.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         a = ctx.dist_wald(a, b).moments(i)
        ...         print(ctx.fmtname + ', a['+ str(i) + ']:', a[i])
        ...     print()
            fpm, a[1]: 1.540725690922956349933318727942448198645278222822073008241360018986787
            mpm, a[1]: 1.540725690922956340047488423081157998235318940600357705852894488756523
            dpm, a[1]: 1.540725690922956340047488423081157998235318940600357705852894488756522
            gpm, a[1]: 1.540725690922956340047488423081157998235318940600357705852894488756522691
            apm, a[1]: [1.540725690922956340047488423081157998235318940600357705852894488756523 +/- 3.39e-70]

            fpm, a[2]: 22.11304445684873720364351657789029089860477481996367947089054516227942
            mpm, a[2]: 22.11304445684873842623991287222361551860862929708741945002575243304269
            dpm, a[2]: 22.11304445684873842623991287222361551860862929708741945002575243304268
            gpm, a[2]: 22.11304445684873842623991287222361551860862929708741945002575243304268078
            apm, a[2]: [22.11304445684873842623991287222361551860862929708741945002575243304269 +/- 4.49e-69]

            fpm, a[3]: 229.5259210930814862986702485809217720268097434200338228065239164866392
            mpm, a[3]: 229.5259210930814933429981372564080501706196636042364846099120189163343
            dpm, a[3]: 229.5259210930814933429981372564080501706196636042364846099120189163343
            gpm, a[3]: 229.5259210930814933429981372564080501706196636042364846099120189163342884
            apm, a[3]: [229.5259210930814933429981372564080501706196636042364846099120189163343 +/- 4.55e-68]

            fpm, a[4]: 3843.949369351854812722526444186108246577354241753172054815700281809621
            mpm, a[4]: 3843.949369351855106882581535847961756855580224902471116036015618611867
            dpm, a[4]: 3843.949369351855106882581535847961756855580224902471116036015618611865
            gpm, a[4]: 3843.949369351855106882581535847961756855580224902471116036015618611866258
            apm, a[4]: [3843.949369351855106882581535847961756855580224902471116036015618611867 +/- 6.70e-67]




|newpage|

.. method:: dist_wald.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, 
    following a Wald distribution. 

    .. math:: \kappa_X(n+1) =\kappa_{X, n+1} = \frac{(2n)!}{2^n n! a^{2n+1} b^n}



    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1; b = 2; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_wald(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 1.540725690922956349933318727942448198645278222822073008241360018986787
            mpm, kappa[1]: 1.540725690922956340047488423081157998235318940600357705852894488756523
            dpm, kappa[1]: 1.540725690922956340047488423081157998235318940600357705852894488756522
            gpm, kappa[1]: 1.540725690922956340047488423081157998235318940600357705852894488756522691
            apm, kappa[1]: [1.540725690922956340047488423081157998235318940600357705852894488756523 +/- 3.39e-70]

            fpm, kappa[2]: 19.739208802178716
            mpm, kappa[2]: 19.73920880217871723766898199975230227062739881448158125282669875244009
            dpm, kappa[2]: 19.73920880217871723766898199975230227062739881448158125282669875244008
            gpm, kappa[2]: 19.73920880217871723766898199975230227062739881448158125282669875244008401
            apm, kappa[2]: [19.73920880217871723766898199975230227062739881448158125282669875244009 +/- 8.39e-70]

            fpm, kappa[3]: 134.63037315387456
            mpm, kappa[3]: 134.6303731538745599647706740892823989656784647421358747607344141982859
            dpm, kappa[3]: 134.6303731538745599647706740892823989656784647421358747607344141982859
            gpm, kappa[3]: 134.6303731538745599647706740892823989656784647421358747607344141982858561
            apm, kappa[3]: [134.6303731538745599647706740892823989656784647421358747607344141982859 +/- 2.74e-68]

            fpm, kappa[4]: 1558.5454565440389
            mpm, kappa[4]: 1558.545456544038995783045323019281779995641370762966747063485750239534
            dpm, kappa[4]: 1558.545456544038995783045323019281779995641370762966747063485750239534
            gpm, kappa[4]: 1558.545456544038995783045323019281779995641370762966747063485750239534244
            apm, kappa[4]: [1558.545456544038995783045323019281779995641370762966747063485750239534 +/- 3.54e-67]









