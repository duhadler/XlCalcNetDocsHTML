

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_fisher_f: 

Boost: Central Fisher F distribution 
===============================================================================

The Fisher `F`-distribution is a continuous probability distribution with `m > 0` and  `n > 0` degrees of freedom, and the support interval `(0, +\infty)`.

See also Wikipedia :cite:p:`WikipediaDis09`, MathWorld :cite:p:`WolframDis09`, BoostMath :cite:p:`BoostDis09`, :cite:t:`CharfunDis09`, R (Statistical System) :cite:p:`RDis09`, :cite:t:`AbramowitzDis09`, :cite:t:`Butler2002`, :cite:t:`Chattamvelli1995`, :cite:t:`Witkovsky2001`, :cite:t:`Ehrhardt2018` (3.9.9).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF.cs>`__. 




|cr|

.. _Ctx_FisherFPdf:

.. method:: math53.fisher_f_pdf(m, n, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Fisher F distribution:

    .. math:: \text{pdf}(x) = \frac{m^{m/2} n^{n/2}}{B(m/2,n/2)} x^{(m-2)/2} (n+mx)^{-(m+n)/2}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; x = 0.6
        >>> print('math53:', math53.fisher_f_pdf(m, n, x))
        >>> print(' dreal:', dreal.dist_fisher_f(m, n).pdf(x))
        >>> print('   fpm:', fpm.dist_fisher_f(m, n).pdf(x))
            math53: 0.6876070027706225
             dreal: 0.6876070027706234
               fpm: 0.6876070027706231



|cr|

.. _Ctx_FisherFCdf:

.. method:: math53.fisher_f_cdf(m, n, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Fisher F distribution:

    .. math:: 
        \text{cdf}(x) =\begin{cases}
        \text{ibetac}(n/2, m/2, n/(n+mx)), & mx > n,\\
        \text{ibeta}(m/2, n/2, mx/(n+mx)) & mx \le n.
        \end{cases}

    Here `\text{ibeta}(\cdot)` denotes the real normalised incomplete beta function (:ref:`RealIBeta <rst_mpm_ibeta>`), and `\text{ibetac}(\cdot)` denotes the real normalised complementary incomplete beta function (:ref:`RealIBetac <rst_mpm_ibetac>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; x = 0.6;
        >>> print('math53:', math53.fisher_f_cdf(m, n, x))
        >>> print(' dreal:', dreal.dist_fisher_f(m, n).cdf(x))
        >>> print('   fpm:', fpm.dist_fisher_f(m, n).cdf(x))
            math53: 0.298735819626961
             dreal: 0.2987358196269608
               fpm: 0.2987358196269607



|cr|

.. _Ctx_FisherFQtf:

.. method:: math53.fisher_f_qtf(m, n, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Fisher F distribution:

    .. math:: \text{qtf}(q) = \frac{nx}{m(1-x)}, \quad \text{where } x = \mathrm{ibeta\_inv}(m/2, n/2, q).

    Here `\mathrm{ibeta\_inv}(\cdot)` denotes the inverse of the real normalised incomplete beta function (:ref:`RealIBetaInv <rst_mpm_real_ibeta_inv>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; q = 0.9;
        >>> print('math53:', math53.fisher_f_qtf(m, n, q))
        >>> print(' dreal:', dreal.dist_fisher_f(m, n).qtf(q))
        >>> print('   fpm:', fpm.dist_fisher_f(m, n).qtf(q))
            math53: 2.3940222568422347
             dreal: 2.3940222568422334
               fpm: 2.3940222568422325



|cr|


.. py:class:: ctx.dist_fisher_f(m, n)

    Returns an instance of the ``dist_fisher_f`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_fisher_f = mpm.dist_fisher_f(m=1.3, n=2.7) # create a Fisher F distribution with shape parameters 1.3 and 2.7
        >>> dist_fisher_f.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.21044679676661818')






|newpage|

.. method:: dist_fisher_f.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a central Fisher F distribution:

    .. math:: \text{pdf}_X(x) = \frac{m^{m/2} n^{n/2}}{B(m/2,n/2)} x^{(m-2)/2} (n+mx)^{-(m+n)/2},

    The following function from `D02_FisherF.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', m = [1.1, 3.5, 13], n = [2, 5, 14],  xlim = [0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF/dreal_dist_fisher_f_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).pdf(x)))
            fpm:  0.687607002770623
            mpm:  0.6876070027706233301316350491852823075868853180327333631985156534239021403842896
            dpm:  0.68760700277062333013163504918528230758688531803273336319851565342390214038428970
            gpm:  0.6876070027706233301316350491852823075868853180327333631985156534239021403842895983
            apm: [0.6876070027706233301316350491852823075868853180327333631985156534239021403842896 +/- 3.34e-80]
          sreal:  0.687607
          dreal:  0.687607002770623
          ereal:  0.68760700277062332988
          qreal:  0.687607002770623330131635049185283
          oreal:  0.68760700277062333013163504918528230758688531803273336319851565342390216
          mreal:  0.68760700277062333013163504918528230758688531803273336319851565342390214038428966



|newpage|


.. method:: dist_fisher_f.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a central Fisher F distribution:


    .. math:: 
        \text{cdf}_X(x) =\begin{cases}
        \text{ibetac}(n/2, m/2, n/(n+mx)), & mx > n,\\
        \text{ibeta}(m/2, n/2, mx/(n+mx)) & mx \le n.
        \end{cases}

    Here `\text{ibeta}(\cdot)` denotes the real normalised incomplete beta function, and `\text{ibetac}(\cdot)` denotes the real normalised complementary incomplete beta function.


    The following function from `D02_FisherF.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', m = [1.1, 3.5, 13], n = [2, 5, 14],  xlim = [0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF/dreal_dist_fisher_f_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> m = 5; n = 12; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).cdf(x)))
            fpm:  0.298735819626961
            mpm:  0.29873581962696070370945419840020252902128524885259953400966480523837147019842592
            dpm:  0.29873581962696070370945419840020252902128524885259953400966480523837147019842592
            gpm:  0.2987358196269607037094541984002025290212852488525995340096648052383714701984259201
            apm: [0.2987358196269607037094541984002025290212852488525995340096648052383714701984259 +/- 3.22e-80]
          sreal:  0.2987358
          dreal:  0.298735819626961
          ereal:  0.29873581962696070375
          qreal:  0.298735819626960703709454198400203
          oreal:  0.29873581962696070370945419840020252902128524885259953400966480523837147
          mreal:  0.29873581962696070370945419840020252902128524885259953400966480523837147019842592




|newpage|

.. method:: dist_fisher_f.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a central Fisher F distribution:


    .. math:: 
        \text{sf}_X(x) =\begin{cases}
        \text{ibeta}(n/2, m/2, n/(n+mx)), & mx > n,\\
        \text{ibetac}(m/2, n/2, mx/(n+mx)) & mx \le n.
        \end{cases}


    Here `\text{ibeta}(\cdot)` denotes the real normalised incomplete beta function, and `\text{ibetac}(\cdot)` denotes the real normalised complementary incomplete beta function.


    The following function from `D02_FisherF.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF.py>`__ produces a plot of the survival function:

    .. code-block:: python


        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', m = [1.1, 3.5, 13], n = [2, 5, 14],  xlim = [0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF/dreal_dist_fisher_f_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).sf(x)))
            fpm:  0.701264180373039
            mpm:  0.70126418037303929629054580159979747097871475114740046599033519476162852980157408
            dpm:  0.70126418037303929629054580159979747097871475114740046599033519476162852980157408
            gpm:  0.7012641803730392962905458015997974709787147511474004659903351947616285298015740805
            apm: [0.7012641803730392962905458015997974709787147511474004659903351947616285298015741 +/- 3.22e-80]
          sreal:  0.7012641
          dreal:  0.701264180373039
          ereal:  0.70126418037303929628
          qreal:  0.701264180373039296290545801599797
          oreal:  0.70126418037303929629054580159979747097871475114740046599033519476162854
          mreal:  0.70126418037303929629054580159979747097871475114740046599033519476162852980157408






|newpage|

.. method:: dist_fisher_f.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following a central Fisher F distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D02_FisherF.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', m = [1.1, 3.5, 13], n = [2, 5, 14],  xlim = [0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF/dreal_dist_fisher_f_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).hf(x)))
            fpm:  0.980524917734781
            mpm:  0.98052491773478149821442020062356839194391412187476543871067911722016547130555831
            dpm:  0.98052491773478149821442020062356839194391412187476543871067911722016547130555846
            gpm:  0.9805249177347814982144202006235683919439141218747654387106791172201654713055583158
            apm: [0.9805249177347814982144202006235683919439141218747654387106791172201654713055583 +/- 8.45e-80]
          sreal:  0.980525
          dreal:  0.980524917734782
          ereal:  0.98052491773478149789
          qreal:  0.980524917734781498214420200623569
          oreal:  0.98052491773478149821442020062356839194391412187476543871067911722016549
          mreal:  0.9805249177347814982144202006235683919439141218747654387106791172201654713055584




|newpage|

.. method:: dist_fisher_f.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a central Fisher F distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D02_FisherF.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', m = [1.1, 3.5, 13], n = [2, 5, 14],  xlim = [0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF/dreal_dist_fisher_f_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).chf(x)))
            fpm:  0.354870600783853
            mpm:  0.35487060078385264812141272727659748659346116047785409991768587587864627099728473
            dpm:  0.35487060078385264812141272727659748659346116047785409991768587587864627099728476
            gpm:  0.3548706007838526481214127272765974865934611604778540999176858758786462709972847343
            apm: [0.3548706007838526481214127272765974865934611604778540999176858758786462709972847 +/- 5.30e-80]
          sreal:  0.3548706
          dreal:  0.354870600783853
          ereal:  0.35487060078385264814
          qreal:  0.354870600783852648121412727276598
          oreal:  0.35487060078385264812141272727659748659346116047785409991768587587864627
          mreal:  0.35487060078385264812141272727659748659346116047785409991768587587864627099728473













|newpage|

.. method:: dist_fisher_f.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a central Fisher F distribution:

    .. math:: \text{qtf}_X(q) = \frac{nx}{m(1-x)}, \quad \text{where } x = \mathrm{ibeta\_inv}(m/2, n/2, q).

    Here `\mathrm{ibeta\_inv}(\cdot)` denotes the inverse of the real normalised incomplete beta function.


    The following function from `D02_FisherF.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF.py>`__ produces a plot of the quantile function:


    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', m = [1.1, 3.5, 13], n = [2, 5, 14],  xlim = [0.0, 1.0],  ylim = [0.0, 10.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF/dreal_dist_fisher_f_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).qtf(q)))
            fpm:  2.39402225684223
            mpm:  2.3940222568422323846527387150439548209579914671642371559177946439273709189490793
            dpm:  2.3940222568422323846527387150439548209579914671642371559177946439273709189490794
            gpm:  2.394022256842232384652738715043954820957991467164237155917794643927370918949079362
            apm: [2.3940222568422323846527387150439548209579914671642371559177946439273709189490794 +/- 6.44e-80]
          sreal:  2.394022
          dreal:  2.39402225684223
          ereal:  2.3940222568422323852
          qreal:  2.39402225684223238465273871504396
          oreal:  2.394022256842232384652738715043954820957991467164237155917794643873737
          mreal:  2.3940222568422323846527387150439548209579914671642371559177946438737370203883222




|newpage|

.. method:: dist_fisher_f.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a central Fisher F distribution:

    .. math:: \text{isf}_X(q) = \frac{nx}{m(1-x)}, \quad \text{where } x = \mathrm{ibetac\_inv}(m/2, n/2, q).

    Here `\mathrm{ibetac\_inv}(\cdot)` denotes the inverse of the real normalised complementary incomplete beta function.


    The following function from `D02_FisherF.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', m = [1.1, 3.5, 13], n = [2, 5, 14], xlim = [0.0, 1.0],  ylim = [0.0, 10.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF/dreal_dist_fisher_f_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).isf(q)))
            fpm:  0.305975154900693
            mpm:  0.30597515490069303549325718619503146335251104626003436613917865218132774606768222
            dpm:  0.30597515490069303549325718619503146335251104626003436613917865218132774606768221
            gpm:  0.3059751549006930354932571861950314633525110462600343661391786521813277460676822027
            apm: [0.30597515490069303549325718619503146335251104626003436613917865218132774606768220 +/- 4.56e-81]
          sreal:  0.3059752
          dreal:  0.305975154900693
          ereal:  0.30597515490069303559
          qreal:  0.305975154900693035493257186195031
          oreal:  0.30597515490069303549325718619503146335251104626003436613917865218132774
          mreal:  0.3059751549006930354932571861950314633525110462600343661391786521813277460676822





|newpage|

.. method:: dist_fisher_f.mode()

    Returns the mode of a random variable `X`, following an beta distribution. 

    .. math:: \text{mode}_X = \frac{m-2}{m} \frac{n}{n+2}, \quad \text{for } m > 2.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).mode()))
            fpm:  0.514285714285714
            mpm:  0.51428571428571428571428571428571428571428571428571428571428571428571428571428571
            dpm:  0.51428571428571428571428571428571428571428571428571428571428571428571428571428571
            gpm:  0.5142857142857142857142857142857142857142857142857142857142857142857142857142857138
            apm: [0.51428571428571428571428571428571428571428571428571428571428571428571428571428571 +/- 4.86e-81]
          sreal:  0.5142857
          dreal:  0.514285714285714
          ereal:  0.5142857142857142857
          qreal:  0.514285714285714285714285714285714
          oreal:  0.51428571428571428571428571428571428571428571428571428571428571428571428
          mreal:  0.51428571428571428571428571428571428571428571428571428571428571428571428571428571



|cr|

.. method:: dist_fisher_f.median()

    Returns the median of a random variable `X`, following an beta distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).median()))
            fpm:  0.921241509817485
            mpm:  0.92124150981748526188642142454426795671556387896333970360629319464180603994312654
            dpm:  0.92124150981748526188642142454426795671556387896333970360629319464180603994312654
            gpm:  0.9212415098174852618864214245442679567155638789633397036062931946418060399431265417
            apm: [0.92124150981748526188642142454426795671556387896333970360629319464180603994312654 +/- 6.05e-81]
          sreal:  0.9212415
          dreal:  0.921241509817486
          ereal:  0.92124150981748526208
          qreal:  0.921241509817485261886421424544269
          oreal:  0.92124150981748526188642142454426795671556387896333970360629319464180609
          mreal:  0.92124150981748526188642142454426795671556387896333970360629319464180603994312653



|cr|

.. method:: dist_fisher_f.mean()

    Returns the mean of a random variable `X`, following an beta distribution:

    .. math:: \text{mean}_X = \frac{n}{n-2}, \quad \text{for } n > 2.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).mean()))
            fpm:  1.2
            mpm:  1.2
            dpm:  1.2000000000000000000000000000000000000000000000000000000000000000000000000000000
            gpm:  1.200000000000000000000000000000000000000000000000000000000000000000000000000000002
            apm: [1.2000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.62e-80]
          sreal:  1.2
          dreal:  1.2
          ereal:  1.2
          qreal:  1.2
          oreal:  1.2
          mreal:  1.2



|cr|

.. method:: dist_fisher_f.variance()

    Returns the variance of a random variable `X`, following an beta distribution:

    .. math:: \text{variance}_X = \frac{2 n^2 (m+n-2)}{m (n-2)^2 (n-4)}, \quad \text{for } n > 4.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).variance()))
            fpm:  1.08
            mpm:  1.08
            dpm:  1.0800000000000000000000000000000000000000000000000000000000000000000000000000002
            gpm:  1.079999999999999999999999999999999999999999999999999999999999999999999999999999997
            apm: [1.0800000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 7.31e-80]
          sreal:  1.08
          dreal:  1.08
          ereal:  1.08
          qreal:  1.08
          oreal:  1.08
          mreal:  1.08



|cr|

.. method:: dist_fisher_f.stdev()

    Returns the standard deviation of a random variable `X`, following an beta distribution:

    .. math:: \text{stdev}_X = \sqrt{\text{variance}_X}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).stdev()))
            fpm:  1.03923048454133
            mpm:  1.03923048454132637611646780490352342016568315228622837683348418767115981014528
            dpm:  1.0392304845413263761164678049035234201656831522862283768334841876711598101452801
            gpm:  1.03923048454132637611646780490352342016568315228622837683348418767115981014528002
            apm: [1.0392304845413263761164678049035234201656831522862283768334841876711598101452800 +/- 5.94e-80]
          sreal:  1.03923
          dreal:  1.03923048454133
          ereal:  1.0392304845413263761
          qreal:  1.03923048454132637611646780490352
          oreal:  1.0392304845413263761164678049035234201656831522862283768334841876711598
          mreal:  1.03923048454132637611646780490352342016568315228622837683348418767115981014528



|cr|

.. method:: dist_fisher_f.skewness()

    Returns the skewness of a random variable `X`, following an beta distribution:

    .. math:: \text{skewness}_X = \frac{(2m+n-2)\sqrt{8(n-4)}}{(n-6)\sqrt{m(m+n-2)}}, \quad \text{for } n > 6.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).skewness()))
            fpm:  3.079201435678
            mpm:  3.0792014356780040773821268293437730967872093401073433387658790745812142522823112
            dpm:  3.0792014356780040773821268293437730967872093401073433387658790745812142522823103
            gpm:  3.07920143567800407738212682934377309678720934010734333876587907458121425228231118
            apm: [3.079201435678004077382126829343773096787209340107343338765879074581214252282311 +/- 8.84e-79]
          sreal:  3.079201
          dreal:  3.079201435678
          ereal:  3.0792014356780040773
          qreal:  3.07920143567800407738212682934377
          oreal:  3.0792014356780040773821268293437730967872093401073433387658790745812142
          mreal:  3.0792014356780040773821268293437730967872093401073433387658790745812142522823112


|cr|

.. method:: dist_fisher_f.kurtosis()

    Returns the kurtosis of a random variable `X`, following an beta distribution:

    .. math:: \text{kurtosis}_X = 3 +  12 \frac{m(5n-22)(m+n-2)+(n-4)(n-2)^2}{m(n-6)(n-8)(m+n-2)}, \quad \text{for } n > 8.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).kurtosis()))
            fpm:  27.3333333333333
            mpm:  27.333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm:  27.333333333333333333333333333333333333333333333333333333333333333333333333333326
            gpm:  27.33333333333333333333333333333333333333333333333333333333333333333333333333333342
            apm: [27.3333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 3.96e-77]
          sreal:  27.33333
          dreal:  27.3333333333333
          ereal:  27.333333333333333334
          qreal:  27.3333333333333333333333333333333
          oreal:  27.333333333333333333333333333333333333333333333333333333333333333333333
          mreal:  27.333333333333333333333333333333333333333333333333333333333333333333333333333333


|cr|

.. method:: dist_fisher_f.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an beta distribution:

    .. math:: \text{KurtosisExcess}_X =  12 \frac{m(5n-22)(m+n-2)+(n-4)(n-2)^2}{m(n-6)(n-8)(m+n-2)}, \quad \text{for } n > 8.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).kurtosis_excess()))
            fpm:  24.3333333333333
            mpm:  24.333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm:  24.333333333333333333333333333333333333333333333333333333333333333333333333333326
            gpm:  24.33333333333333333333333333333333333333333333333333333333333333333333333333333342
            apm: [24.3333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 3.96e-77]
          sreal:  24.33333
          dreal:  24.3333333333333
          ereal:  24.333333333333333334
          qreal:  24.3333333333333333333333333333333
          oreal:  24.333333333333333333333333333333333333333333333333333333333333333333333
          mreal:  24.333333333333333333333333333333333333333333333333333333333333333333333333333333


|cr|

.. method:: dist_fisher_f.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an beta distribution:

    .. math:: \text{SupportLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).support_lower_endpoint()))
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

.. method:: dist_fisher_f.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an beta distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).support_upper_endpoint()))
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

.. method:: dist_fisher_f.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an beta distribution:

    .. math:: \text{RangeLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).range_lower_endpoint()))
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

.. method:: dist_fisher_f.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an beta distribution:

    .. math:: \text{RangeUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 5; n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_fisher_f(m, n).range_upper_endpoint()))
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

.. method:: dist_fisher_f.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a central Fisher F distribution:

    .. math:: C_X(t) = \int_{0}^{\infty} e^{i tx} \text{pdf}_X(x) \mathrm{d} x = \frac{\Gamma(m/2+n/2)}{\Gamma(n/2)}  U \left( \frac{m}{2}, 1-\frac{n}{2}, -\frac{n}{m} it \right)

    where `U(\cdot)` denotes the confluent hypergeometric function of the second kind.


    The following function from `D02_FisherF.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', m = [13.5], n = [12.1], tlim = [-12, 12])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D02_FisherF/fpm_dist_fisher_f_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_fisher_f(m, n).c_x(t)))
            fpm:  (0.465580754834494, 0.603915504148023)
            mpm:  (0.46558075483449413138832376301606554, 0.60391550414802288826494568126563763)
            dpm:  (0.46558075483449413138832376301606554, 0.60391550414802288826494568126563761)
            gpm:  (0.46558075483449413138832376301606554423, 0.60391550414802288826494568126563762235)
            apm: ([0.4655807548344941313883237630161 +/- 5.94e-32], [0.6039155041480228882649456812656 +/- 6.16e-32])





|newpage|

.. method:: dist_fisher_f.m_x(t)

    Returns ``NaN``, since the moment generating function does not exist.




|cr|

.. method:: dist_fisher_f.k_x(t)

    Returns ``NaN``, since the cumulant generating function does not exist.






|cr|

.. method:: dist_fisher_f.moments(k)

    Returns the first `k` raw moments, `\mu'_X(r), r = 1 \ldots k`, of a random variable `X`, following a central Fisher F distribution. The `r^{\text{th}}` moment only exists for `n > 2r`.

    .. math:: \mu'_X(r) = \left( \frac{m}{n} \right)^r    \frac{\Gamma( \tfrac{1}{2}m+r)}{\Gamma( \tfrac{1}{2}m)}   \frac{\Gamma( \tfrac{1}{2}n-r)}{\Gamma( \tfrac{1}{2}n)}, \quad \text{for } n > 2r.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_fisher_f(m, n).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 1.2
            mpm, mu[1]: 1.2
            dpm, mu[1]: 1.2
            gpm, mu[1]: 1.200000000000000000000000000000000000000000000000000000000000000000000025
            apm, mu[1]: [1.200000000000000000000000000000000000000000000000000000000000000000000 +/- 1.46e-70]

            fpm, mu[2]: 2.52
            mpm, mu[2]: 2.52
            dpm, mu[2]: 2.520000000000000000000000000000000000000000000000000000000000000000000
            gpm, mu[2]: 2.520000000000000000000000000000000000000000000000000000000000000000000048
            apm, mu[2]: [2.520000000000000000000000000000000000000000000000000000000000000000000 +/- 3.40e-70]

            fpm, mu[3]: 9.072
            mpm, mu[3]: 9.072
            dpm, mu[3]: 9.072000000000000000000000000000000000000000000000000000000000000000001
            gpm, mu[3]: 9.072000000000000000000000000000000000000000000000000000000000000000000245
            apm, mu[3]: [9.07200000000000000000000000000000000000000000000000000000000000000000 +/- 1.43e-69]

            fpm, mu[4]: 59.875199999999985
            mpm, mu[4]: 59.8752
            dpm, mu[4]: 59.87520000000000000000000000000000000000000000000000000000000000000000
            gpm, mu[4]: 59.87520000000000000000000000000000000000000000000000000000000000000000234
            apm, mu[4]: [59.8752000000000000000000000000000000000000000000000000000000000000000 +/- 1.11e-68]



|newpage|

.. method:: dist_fisher_f.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following a central Fisher F distribution. The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_fisher_f(m, n).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 1.2
            mpm, kappa[1]: 1.2
            dpm, kappa[1]: 1.2
            gpm, kappa[1]: 1.200000000000000000000000000000000000000000000000000000000000000000000025
            apm, kappa[1]: [1.200000000000000000000000000000000000000000000000000000000000000000000 +/- 1.46e-70]

            fpm, kappa[2]: 1.08
            mpm, kappa[2]: 1.08
            dpm, kappa[2]: 1.080000000000000000000000000000000000000000000000000000000000000000000
            gpm, kappa[2]: 1.079999999999999999999999999999999999999999999999999999999999999999999992
            apm, kappa[2]: [1.080000000000000000000000000000000000000000000000000000000000000000000 +/- 5.87e-70]

            fpm, kappa[3]: 3.4559999999999995
            mpm, kappa[3]: 3.456
            dpm, kappa[3]: 3.456000000000000000000000000000000000000000000000000000000000000000001
            gpm, kappa[3]: 3.456000000000000000000000000000000000000000000000000000000000000000000076
            apm, kappa[3]: [3.45600000000000000000000000000000000000000000000000000000000000000000 +/- 3.57e-69]

            fpm, kappa[4]: 28.382399999999986
            mpm, kappa[4]: 28.3824
            dpm, kappa[4]: 28.38240000000000000000000000000000000000000000000000000000000000000000
            gpm, kappa[4]: 28.38240000000000000000000000000000000000000000000000000000000000000000133
            apm, kappa[4]: [28.3824000000000000000000000000000000000000000000000000000000000000000 +/- 3.17e-68]




|newpage|


Additional information
..........................



Let the density `g_{m,n}` be that of `m/n` times an `F_{m,n}` random variable. 
Let `G_{m,n}(y)` be its distribution function.

Then the following recurrence relations hold (see Chattamvelli, 1995)



.. math:: n\left[G_{m,n+2}(y)-G_{m-2,n+2}(y)\right] =  -2g_{m,n}(y)

.. math:: m(1+y)]g_{m+2,n}(y) + y(m+n)g_{m,n}(y).

.. math:: n(1+y) g_{m,n+2}(y) = (m+n)g_{m,n}(y).

.. math:: m g_{m+2,n-2}(y) = (n-2) y  g_{m,n}(y).




|cr|


.. math::
    :nowrap:

    \begin{eqnarray}
        [(m+2)(1+y)]G_{m+4,n}(y) & = & [(m+2)(1+y)+y(m+n]G_{m+2,n}(y)  \\
        & - & y(m+n)G_{m,n}(y)  \nonumber
    \end{eqnarray}

.. math:: n(1+y) :cite:t:`G_{m,n+2}(y)-G_{m+2,n+2}(y)]   =  (m+n) :cite:t:`G_{m,n}(y) - G_{m+2,n}(y)]

.. math:: (m+2) :cite:t:`G_{m+2,n}(y)-G_{m+4,n-2}(y)]   =  (n-2) :cite:t:`G_{m,n}(y) - G_{m+2,n}(y)]






