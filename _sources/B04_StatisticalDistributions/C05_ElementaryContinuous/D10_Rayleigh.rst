

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_rayleigh: 

Rayleigh distribution 
-------------------------------------------------------------------------------

The Rayleigh distribution is a continuous probability distribution  with scale `b > 0` and the support interval `(0, +\infty)`.

See also Wikipedia :cite:p:`WikipediaDis22`, MathWorld :cite:p:`WolframDis22`, BoostMath :cite:p:`BoostDis22`, :cite:t:`CharfunDis22`, :cite:t:`Ehrhardt2018` (3.9.27).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh.cs>`__. 




|cr|

.. _Ctx_RayleighPdf:

.. method:: math53.rayleigh_pdf(b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Rayleigh distribution:

    .. math:: \text{pdf}(x) = \frac{x}{b^2} \exp \left(- \frac{x^2}{2b^2}\right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 10; x = 8.6
        >>> print('math53:', math53.rayleigh_pdf(b, x))
        >>> print(' dreal:', dreal.dist_rayleigh(b).pdf(x))
        >>> print('   fpm:', fpm.dist_rayleigh(b).pdf(x))
            math53: 0.059415034253441724
             dreal: 0.059415034253441724
               fpm: 0.059415034253441724



|cr|

.. _Ctx_RayleighCdf:

.. method:: math53.rayleigh_cdf(b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Rayleigh distribution:

    .. math:: \text{cdf}(x) = 1 - \exp \left(- \frac{x^2}{2b^2}\right) = -\text{expm1} \left(- \frac{x^2}{2b^2}\right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 10; x = 8.6
        >>> print('math53:', math53.rayleigh_cdf(b, x))
        >>> print(' dreal:', dreal.dist_rayleigh(b).cdf(x))
        >>> print('   fpm:', fpm.dist_rayleigh(b).cdf(x))
            math53: 0.3091275086809102
             dreal: 0.3091275086809102
               fpm: 0.30912750868091



|cr|

.. _Ctx_RayleighQtf:

.. method:: math53.rayleigh_qtf(b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Rayleigh distribution:

    .. math:: \text{qtf}(q) =  b \sqrt{-2 \cdot \text{log1p}(-q)}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 10; q = 0.9;
        >>> print('math53:', math53.rayleigh_qtf(b, q))
        >>> print(' dreal:', dreal.dist_rayleigh(b).qtf(q))
        >>> print('   fpm:', fpm.dist_rayleigh(b).qtf(q))
            math53: 21.459660262893472
             dreal: 21.459660262893472
               fpm: 21.4596602628935



|cr|

.. py:class:: ctx.dist_rayleigh(b)

    Returns an instance of the ``dist_rayleigh`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_rayleigh = mpm.dist_rayleigh(b=1) # create a Rayleigh distribution with scale parameter b=1
        >>> dist_rayleigh.pdf(x=0.5) # evaluate the pdf at x=0.5
            mpf('0.44124845129229773')




|newpage|


.. method:: dist_rayleigh.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{pdf}_X(x) = \frac{x}{b^2} \exp \left(- \frac{x^2}{2b^2}\right).


    The following function from `D10_Rayleigh.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'pdf', b = [1, 2, 3], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh/dreal_dist_rayleigh_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; x = 8.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).pdf(x)))
            fpm:  0.0594150342534417
            mpm:  0.0594150342534417200817341890018607485837164287576190510017409729571133732437222162961428227
            dpm:  0.0594150342534417200817341890018607485837164287576190510017409729571133732437222162961428227
            gpm:  0.059415034253441720081734189001860748583716428757619051001740972957113373243722216296142822714
            apm: [0.0594150342534417200817341890018607485837164287576190510017409729571133732437222162961428227 +/- 6.65e-92]
          sreal:  0.05941503
          dreal:  0.0594150342534417
          ereal:  0.059415034253441720087
          qreal:  0.0594150342534417200817341890018607
          oreal:  0.059415034253441720081734189001860748583716428757619051001740972957113373
          mreal:  0.0594150342534417200817341890018607485837164287576190510017409729571133732437222162961428227


|newpage|


.. method:: dist_rayleigh.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{cdf}_X(x) = 1 - \exp \left(- \frac{x^2}{2b^2}\right) = -\text{expm1} \left(- \frac{x^2}{2b^2}\right).


    The following function from `D10_Rayleigh.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'cdf', b = [1, 2, 3], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh/dreal_dist_rayleigh_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> b = 10; x = 8.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).cdf(x)))
            fpm:  0.30912750868091
            mpm:  0.309127508680910231607741988350456411817250828399778476723942174917286357631137019812292759
            dpm:  0.309127508680910231607741988350456411817250828399778476723942174917286357631137019812292759
            gpm:  0.30912750868091023160774198835045641181725082839977847672394217491728635763113701981229275906
            apm: [0.309127508680910231607741988350456411817250828399778476723942174917286357631137019812292759 +/- 2.77e-91]
          sreal:  0.3091275
          dreal:  0.30912750868091
          ereal:  0.30912750868091023161
          qreal:  0.309127508680910231607741988350456
          oreal:  0.30912750868091023160774198835045641181725082839977847672394217491728636
          mreal:  0.30912750868091023160774198835045641181725082839977847672394217491728635763113701981229276





|newpage|

.. method:: dist_rayleigh.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{sf}_X(x) =  \exp \left(- \frac{x^2}{2b^2}\right).


    The following function from `D10_Rayleigh.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'sf', b = [1, 2, 3], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh/dreal_dist_rayleigh_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> b = 10; x = 8.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).sf(x)))
            fpm:  0.69087249131909
            mpm:  0.690872491319089768392258011649543588182749171600221523276057825082713642368862980187707241
            dpm:  0.690872491319089768392258011649543588182749171600221523276057825082713642368862980187707241
            gpm:  0.69087249131908976839225801164954358818274917160022152327605782508271364236886298018770724094
            apm: [0.690872491319089768392258011649543588182749171600221523276057825082713642368862980187707241 +/- 4.00e-91]
          sreal:  0.6908725
          dreal:  0.69087249131909
          ereal:  0.69087249131908976842
          qreal:  0.690872491319089768392258011649544
          oreal:  0.69087249131908976839225801164954358818274917160022152327605782508271364
          mreal:  0.690872491319089768392258011649543588182749171600221523276057825082713642368862980187707241




|newpage|

.. method:: dist_rayleigh.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D10_Rayleigh.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'hf', b = [1, 2, 3], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh/dreal_dist_rayleigh_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 10; x = 8.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).hf(x)))
            fpm:  0.086
            mpm:  0.086
            dpm:  0.0860000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
            gpm:  0.085999999999999999999999999999999999999999999999999999999999999999999999999999999999999999988
            apm: [0.086000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.71e-91]
          sreal:  0.086
          dreal:  0.086
          ereal:  0.086000000000000000001
          qreal:  0.086
          oreal:  0.086
          mreal:  0.086




|newpage|

.. method:: dist_rayleigh.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D10_Rayleigh.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'chf', b = [1, 2, 3], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh/dreal_dist_rayleigh_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 10; x = 8.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).chf(x)))
            fpm:  0.3698
            mpm:  0.3698
            dpm:  0.369799999999999999999999999999999999999999999999999999999999999999999999999999999999999999
            gpm:  0.36979999999999999999999999999999999999999999999999999999999999999999999999999999999999999987
            apm: [0.369800000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 9.12e-91]
          sreal:  0.3698
          dreal:  0.3698
          ereal:  0.36979999999999999997
          qreal:  0.3698
          oreal:  0.3698
          mreal:  0.3698








|newpage|

.. method:: dist_rayleigh.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{qtf}_X(q) =  b \sqrt{-2 \cdot \text{log1p}(-q)}.


    The following function from `D10_Rayleigh.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'qtf',b = [1, 2, 3], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh/dreal_dist_rayleigh_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).qtf(q)))
            fpm:  21.4596602628935
            mpm:  21.4596602628934723963618357029004740046995929308815959390850813534155754418652664838235887
            dpm:  21.4596602628934723963618357029004740046995929308815959390850813534155754418652664838235888
            gpm:  21.459660262893472396361835702900474004699592930881595939085081353415575441865266483823588749
            apm: [21.4596602628934723963618357029004740046995929308815959390850813534155754418652664838235887 +/- 5.39e-89]
          sreal:  21.45966
          dreal:  21.4596602628935
          ereal:  21.459660262893472395
          qreal:  21.4596602628934723963618357029005
          oreal:  21.459660262893472396361835702900474004699592930881595939085081353415576
          mreal:  21.4596602628934723963618357029004740046995929308815959390850813534155754418652664838235887




|newpage|

.. method:: dist_rayleigh.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{isf}_X(q)  =  b \sqrt{-2 \cdot \log(q)}.


    The following function from `D10_Rayleigh.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'isf', b = [1, 2, 3], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh/dreal_dist_rayleigh_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).isf(q)))
            fpm:  4.59043605026421
            mpm:  4.5904360502642077701344287785103936373994245547374564689554201472381166311573825656727802
            dpm:  4.59043605026420777013442877851039363739942455473745646895542014723811663115738256567278019
            gpm:  4.5904360502642077701344287785103936373994245547374564689554201472381166311573825656727801975
            apm: [4.59043605026420777013442877851039363739942455473745646895542014723811663115738256567278020 +/- 5.42e-90]
          sreal:  4.590437
          dreal:  4.59043605026421
          ereal:  4.5904360502642077707
          qreal:  4.59043605026420777013442877851039
          oreal:  4.5904360502642077701344287785103936373994245547374564689554201472381167
          mreal:  4.5904360502642077701344287785103936373994245547374564689554201472381166311573825656727802





|newpage|

.. method:: dist_rayleigh.mode()

    Returns the mode of a random variable `X`, following an Rayleigh distribution. 

    .. math:: \text{mode}_X = b

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).mode()))
            fpm:  10
            mpm:  10.0
            dpm:  10
            gpm:  10.0
            apm:  10.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  10
          dreal:  10
          ereal:  10
          qreal:  10
          oreal:  10
          mreal:  10



|cr|

.. method:: dist_rayleigh.median()

    Returns the median of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).median()))
            fpm:  11.7741002251547
            mpm:  11.7741002251547469101156932645969963774738568938582053852252575650002658854698492680841814
            dpm:  11.7741002251547469101156932645969963774738568938582053852252575650002658854698492680841814
            gpm:  11.774100225154746910115693264596996377473856893858205385225257565000265885469849268084181383
            apm: [11.7741002251547469101156932645969963774738568938582053852252575650002658854698492680841814 +/- 1.99e-89]
          sreal:  11.7741
          dreal:  11.7741002251547
          ereal:  11.774100225154746911
          qreal:  11.774100225154746910115693264597
          oreal:  11.774100225154746910115693264596996377473856893858205385225257565000266
          mreal:  11.7741002251547469101156932645969963774738568938582053852252575650002658854698492680841814



|cr|

.. method:: dist_rayleigh.mean()

    Returns the mean of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{mean}_X = b \sqrt{\frac{\pi}{2}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).mean()))
            fpm:  12.533141373155
            mpm:  12.5331413731550025120788264240552262650349337030496915831496178817114682730392098747329792
            dpm:  12.5331413731550025120788264240552262650349337030496915831496178817114682730392098747329791
            gpm:  12.533141373155002512078826424055226265034933703049691583149617881711468273039209874732979193
            apm: [12.5331413731550025120788264240552262650349337030496915831496178817114682730392098747329792 +/- 1.92e-89]
          sreal:  12.53314
          dreal:  12.533141373155
          ereal:  12.533141373155002513
          qreal:  12.5331413731550025120788264240552
          oreal:  12.533141373155002512078826424055226265034933703049691583149617881711468
          mreal:  12.5331413731550025120788264240552262650349337030496915831496178817114682730392098747329792



|cr|

.. method:: dist_rayleigh.variance()

    Returns the variance of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{variance}_X = b^2 \left(2 - \frac{\pi}{2} \right)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).variance()))
            fpm:  42.9203673205103
            mpm:  42.9203673205103380768678308360248557901415300312447089512527703846091796856895500685982587
            dpm:  42.920367320510338076867830836024855790141530031244708951252770384609179685689550068598261
            gpm:  42.920367320510338076867830836024855790141530031244708951252770384609179685689550068598258707
            apm: [42.920367320510338076867830836024855790141530031244708951252770384609179685689550068598259 +/- 3.35e-88]
          sreal:  42.92036
          dreal:  42.9203673205103
          ereal:  42.920367320510338077
          qreal:  42.9203673205103380768678308360249
          oreal:  42.92036732051033807686783083602485579014153003124470895125277038460918
          mreal:  42.9203673205103380768678308360248557901415300312447089512527703846091796856895500685982587



|cr|

.. method:: dist_rayleigh.stdev()

    Returns the standard deviation of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{stdev}_X = b \sqrt{2 - \frac{\pi}{2}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).stdev()))
            fpm:  6.55136377562033
            mpm:  6.55136377562033553093935885624661710541018285195530704577967470396560567458740400648539686
            dpm:  6.55136377562033553093935885624661710541018285195530704577967470396560567458740400648539703
            gpm:  6.5513637756203355309393588562466171054101828519553070457796747039656056745874040064853968567
            apm: [6.5513637756203355309393588562466171054101828519553070457796747039656056745874040064853969 +/- 4.76e-89]
          sreal:  6.551363
          dreal:  6.55136377562034
          ereal:  6.5513637756203355307
          qreal:  6.55136377562033553093935885624662
          oreal:  6.5513637756203355309393588562466171054101828519553070457796747039656057
          mreal:  6.55136377562033553093935885624661710541018285195530704577967470396560567458740400648539686



|cr|

.. method:: dist_rayleigh.skewness()

    Returns the skewness of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{skewness}_X = \frac{2 \sqrt{\pi} (\pi - 3)}{(4 - \pi)^{3/2}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).skewness()))
            fpm:  0.631110657818943
            mpm:  0.631110657818937138191899351544227779844042203134719497658094585692926819617473725459905029
            dpm:  0.631110657818937138191899351544227779844042203134719497658094585692926819617473725459904834
            gpm:  0.63111065781893713819189935154422777984404220313471949765809458569292681961747372545990502947
            apm: [0.6311106578189371381918993515442277798440422031347194976580945856929268196174737254599050 +/- 5.48e-89]
          sreal:  0.6311107
          dreal:  0.631110657818937
          ereal:  0.63111065781893713818
          qreal:  0.631110657818937138179363199874672
          oreal:  0.63111065781893713817936319987467186365392990410327911376953125
          mreal:  0.63111065781893713817936319987467186365392990410327911376953125


|cr|

.. method:: dist_rayleigh.kurtosis()

    Returns the kurtosis of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{kurtosis}_X = 3 - \frac{6 \pi^2 - 24 \pi + 16}{(4 - \pi)^2}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).kurtosis()))
            fpm:  3.24508930068762
            mpm:  3.2450893006876380628486604106197544154170667317892093617713376449336790454087415905149062
            dpm:  3.24508930068763806284866041061975441541706673178920936177133764493367904540874159051490657
            gpm:  3.2450893006876380628486604106197544154170667317892093617713376449336790454087415905149061951
            apm: [3.245089300687638062848660410619754415417066731789209361771337644933679045408741590514906 +/- 5.56e-88]
          sreal:  3.245089
          dreal:  3.24508930068764
          ereal:  3.2450893006876380628
          qreal:  3.24508930068763806276246897120075
          oreal:  3.2450893006876380627624689712007466368959285318851470947265625
          mreal:  3.2450893006876380627624689712007466368959285318851470947265625


|cr|

.. method:: dist_rayleigh.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{KurtosisExcess}_X = - \frac{6 \pi^2 - 24 \pi + 16}{(4 - \pi)^2}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).kurtosis_excess()))
            fpm:  0.24508930068762
            mpm:  0.245089300687638062848660410619754415417066731789209361771337644933679045408741590514906195
            dpm:  0.245089300687638062848660410619754415417066731789209361771337644933679045408741590514906567
            gpm:  0.245089300687638062848660410619754415417066731789209361771337644933679045408741590514906195
            apm: [0.245089300687638062848660410619754415417066731789209361771337644933679045408741590514906 +/- 5.55e-88]
          sreal:  0.2450893
          dreal:  0.245089300687638
          ereal:  0.24508930068763806284
          qreal:  0.245089300687638062843784134137159
          oreal:  0.24508930068763806284378413413715946944648749195039272308349609375
          mreal:  0.24508930068763806284378413413715946944648749195039272308349609375


|cr|

.. method:: dist_rayleigh.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{SupportLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).support_lower_endpoint()))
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

.. method:: dist_rayleigh.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).support_upper_endpoint()))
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

.. method:: dist_rayleigh.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{RangeLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).range_lower_endpoint()))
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

.. method:: dist_rayleigh.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Rayleigh distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).range_upper_endpoint()))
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

.. method:: dist_rayleigh.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an Rayleigh distribution:

    .. math:: C_X(t) = 1 - b t e^{-b^2 t^2 /2} \sqrt{\frac{\pi}{2}} \left(\text{erfi} \left( \frac{bt}{\sqrt{2}} \right) -i  \right).


    The following function from `D10_Rayleigh.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            #from xlcalcnet import *
            gui_plot(ctx = fpm, target = 'c_x', b = [2], tlim = [-3, 3])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh/fpm_dist_rayleigh_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; t = 0.9; gui.setdps(40)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_rayleigh(b).c_x(t)))
            fpm:  (-0.0128339058725607, 2.90653750199894E-17)
            mpm:  (-0.01283390587291349031765018843010319541629, 2.906537501998941535341065759224676274035e-17)
            dpm:  (-0.012833905872913490317650188430103195396, 2.906537501998941535341065759224676274033E-17)
            gpm:  (-0.0128339058729134903176501884301031954163848, 2.90653750199894153534106575922467627403505e-17)
            apm: ([-0.0128339058729134903176501884301031954 +/- 2.32e-38], [2.90653750199894153534106575922467627404e-17 +/- 8.18e-56])




|newpage|

.. method:: dist_rayleigh.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an Rayleigh distribution:

    .. math:: M_X(t) = 1 + b t e^{b^2 t^2 /2} \sqrt{\frac{\pi}{2}} \left(\text{erf} \left( \frac{bt}{\sqrt{2}} \right) +1  \right).


    The following function from `D10_Rayleigh.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            #from xlcalcnet import *
            gui_plot(ctx = fpm, target = 'm_x', b = [1, 2, 3], tlim = [-2, 0.25])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh/fpm_dist_rayleigh_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).m_x(t)))
            fpm:  8.75505665300258E+18
            mpm:  8755056653002577411.65598473284171418188230585254779918860810770750896901398037772676910601
            dpm:  8755056653002577411.65598473284171418188230585254779918860810770750896901398037772676910600
            gpm:  8755056653002577411.6559847328417141818823058525477991886081077075089690139803777267691060067
            apm: [8755056653002577411.655984732841714181882305852547799188608107707508969013980377726769106 +/- 3.79e-70]




|newpage|

.. method:: dist_rayleigh.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an Rayleigh distribution:

    .. math:: K_X(t) = \log(M_X(t)).


    The following function from `D10_Rayleigh.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            #from xlcalcnet import *
            gui_plot(ctx = fpm, target = 'k_x', b = [1, 2, 3], tlim = [-2, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D10_Rayleigh/fpm_dist_rayleigh_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_rayleigh(b).k_x(t)))
            fpm:  43.6161631105409
            mpm:  43.6161631105408921245721810760071618154417373819862656738616310489979458896467962595875705
            dpm:  43.6161631105408921245721810760071618154417373819862656738616310489979458896467962595875705
            gpm:  43.61616311054089212457218107600716181544173738198626567386163104899794588964679625958757047
            apm: [43.6161631105408921245721810760071618154417373819862656738616310489979458896467962595875705 +/- 8.05e-89]







|newpage|

.. method:: dist_rayleigh.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an Rayleigh distribution. 

    .. math:: \mu'_{X}(j) = b^j 2^{j/2} \Gamma(1+j/2).


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_rayleigh(b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 12.533141373155004
            mpm, mu[1]: 12.53314137315500251207882642405522626503493370304969158314961788171147
            dpm, mu[1]: 12.53314137315500251207882642405522626503493370304969158314961788171146
            gpm, mu[1]: 12.53314137315500251207882642405522626503493370304969158314961788171146833
            apm, mu[1]: [12.53314137315500251207882642405522626503493370304969158314961788171147 +/- 2.45e-69]

            fpm, mu[2]: 200.0
            mpm, mu[2]: 200.0
            dpm, mu[2]: 200.0
            gpm, mu[2]: 200.0
            apm, mu[2]: 200.0000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[3]: 3759.942411946501
            mpm, mu[3]: 3759.94241194650075362364792721656787951048011091490747494488536451344
            dpm, mu[3]: 3759.942411946500753623647927216567879510480110914907474944885364513439
            gpm, mu[3]: 3759.942411946500753623647927216567879510480110914907474944885364513440438
            apm, mu[3]: [3759.942411946500753623647927216567879510480110914907474944885364513440 +/- 5.99e-67]

            fpm, mu[4]: 80000.0
            mpm, mu[4]: 80000.0
            dpm, mu[4]: 80000.0
            gpm, mu[4]: 80000.0
            apm, mu[4]: 80000.00000000000000000000000000000000000000000000000000000000000000000



|newpage|

.. method:: dist_rayleigh.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following an Rayleigh distribution. The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 10; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_rayleigh(b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 12.533141373155004
            mpm, kappa[1]: 12.53314137315500251207882642405522626503493370304969158314961788171147
            dpm, kappa[1]: 12.53314137315500251207882642405522626503493370304969158314961788171146
            gpm, kappa[1]: 12.53314137315500251207882642405522626503493370304969158314961788171146833
            apm, kappa[1]: [12.53314137315500251207882642405522626503493370304969158314961788171147 +/- 2.45e-69]

            fpm, kappa[2]: 42.92036732051028
            mpm, kappa[2]: 42.92036732051033807686783083602485579014153003124470895125277038460918
            dpm, kappa[2]: 42.9203673205103380768678308360248557901415300312447089512527703846094
            gpm, kappa[2]: 42.92036732051033807686783083602485579014153003124470895125277038460917843
            apm, kappa[2]: [42.9203673205103380768678308360248557901415300312447089512527703846092 +/- 2.69e-68]

            fpm, kappa[3]: 177.46007448410546
            mpm, kappa[3]: 177.4600744841041824490135714002332560674412347847759896194415680882872
            dpm, kappa[3]: 177.460074484104182449013571400233256067441234784775989619441568088283
            gpm, kappa[3]: 177.4600744841041824490135714002332560674412347847759896194415680882871595
            apm, kappa[3]: [177.460074484104182449013571400233256067441234784775989619441568088287 +/- 8.07e-67]

            fpm, kappa[4]: 451.4931990471814
            mpm, kappa[4]: 451.493199047215025241237998627906022124672853894489862296434895168314
            dpm, kappa[4]: 451.49319904721502524123799862790602212467285389448986229643489516839
            gpm, kappa[4]: 451.4931990472150252412379986279060221246728538944898622964348951683140342
            apm, kappa[4]: [451.4931990472150252412379986279060221246728538944898622964348951683 +/- 6.43e-65]









