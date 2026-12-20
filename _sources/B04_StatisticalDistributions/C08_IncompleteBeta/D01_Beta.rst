

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




.. _rst_dist_beta: 

Boost: Beta (Pearson Type I and II) distribution 
===============================================================================

The beta distribution is a continuous probability distribution with parameters `a > 0`,  `b > 0`, and the support interval `(0, 1)`.

See also Wikipedia :cite:p:`WikipediaDis08`, MathWorld :cite:p:`WolframDis08`, BoostMath :cite:p:`BoostDis08`, :cite:t:`CharfunDis08`, R (Statistical System) :cite:p:`RDis08`, :cite:t:`Ehrhardt2018` (3.9.2).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta.cs>`__. 




|cr|

.. _Ctx_BetaPdf:

.. method:: math53.beta_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the beta distribution:

    .. math:: \text{pdf}(x) = f_{\text{Beta}}(a,b,x) = \frac{1}{B(a,b)} x^{a-1}(1-x)^{b-1}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; x = 0.6
        >>> print('math53:', math53.beta_pdf(a, b, x))
        >>> print(' dreal:', dreal.dist_beta(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_beta(a, b).pdf(x))
            math53: 0.8408530944000009
             dreal: 0.8408530943999991
               fpm: 0.8408530944



|cr|

.. _Ctx_BetaCdf:

.. method:: math53.beta_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the beta distribution:

    .. math:: \text{cdf}(x) = I_x(a, b) = \text{ibeta}(a, b, x).

    Here `\text{ibeta}(\cdot)` denotes the real normalised incomplete beta function (:ref:`RealIBeta <rst_mpm_ibeta>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; x = 0.6;
        >>> print('math53:', math53.beta_cdf(a, b, x))
        >>> print(' dreal:', dreal.dist_beta(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_beta(a, b).cdf(x))
            math53: 0.94269007872
             dreal: 0.94269007872
               fpm: 0.94269007872



|cr|

.. _Ctx_BetaQtf:

.. method:: math53.beta_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the beta distribution:

    .. math:: \text{qtf}(q) = \mathrm{ibeta\_inv}(a, b, q).

    Here `\mathrm{ibeta\_inv}(\cdot)` denotes the inverse of the real normalised incomplete beta function (:ref:`RealIBetaInv <rst_mpm_real_ibeta_inv>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; q = 0.9;
        >>> print('math53:', math53.beta_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_beta(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_beta(a, b).qtf(q))
            math53: 0.5590033240848813
             dreal: 0.5590033240848813
               fpm: 0.5590033240848812




|cr|


.. py:class:: ctx.dist_beta(a, b)

    Returns an instance of the ``dist_beta`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_beta = mpm.dist_beta(a=1.3, b=2.7) # create a beta distribution with shape parameters 1.3 and 2.7
        >>> dist_beta.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.78205656582752969')






|newpage|


.. method:: dist_beta.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a beta  distribution:

    .. math:: \text{pdf}_X(x) = f_{\text{Beta}}(a,b,x) = \frac{1}{B(a,b)} x^{a-1}(1-x)^{b-1}.

    The following function from `D01_Beta.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [1.1, 1.5, 14], b = [7, 3, 4],  xlim = [0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta/dreal_dist_beta_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).pdf(x)))
            fpm:  0.8408530944
            mpm:  0.8408530944
            dpm:  0.8408530944
            gpm:  0.8408530944000000000000000000000000000000000000000000000000000000000000000000000003
            apm: [0.8408530944000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.83e-80]
          sreal:  0.8408529
          dreal:  0.840853094400001
          ereal:  0.84085309439999999972
          qreal:  0.8408530944
          oreal:  0.84085309439999999999999999999999999999999999999999999999999999999999995
          mreal:  0.84085309440000000000000000000000000000000000000000000000000000000000000000000011




|newpage|


.. method:: dist_beta.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a beta  distribution:

    .. math:: \text{cdf}_X(x) = I_x(a, b) = \text{ibeta}(a, b, x).


    Here `\text{ibeta}(\cdot)` denotes the real normalised incomplete beta function.


    The following function from `D01_Beta.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [1.1, 1.5, 14], b = [7, 3, 4],  xlim = [0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta/dreal_dist_beta_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = 5; b = 8; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).cdf(x)))
            fpm:  0.94269007872
            mpm:  0.94269007872
            dpm:  0.94269007872
            gpm:  0.9426900787200000000000000000000000000000000000000000000000000000000000000000000003
            apm: [0.94269007872000000000000000000000000000000000000000000000000000000000000000000 +/- 4.91e-78]
          sreal:  0.9426901
          dreal:  0.94269007872
          ereal:  0.94269007872000000004
          qreal:  0.94269007872
          oreal:  0.94269007872
          mreal:  0.94269007872




|newpage|

.. method:: dist_beta.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a beta  distribution:

    .. math:: \text{sf}_X(x)  = 1 - I_x(a, b) = \text{ibetac}(a, b, x).

    Here `\text{ibetac}(\cdot)` denotes the real normalised complementary incomplete beta function.


    The following function from `D01_Beta.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta.py>`__ produces a plot of the survival function:

    .. code-block:: python


        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [1.1, 1.5, 14], b = [7, 3, 4],  xlim = [0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta/dreal_dist_beta_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).sf(x)))
            fpm:  0.05730992128
            mpm:  0.05730992128
            dpm:  0.05730992128
            gpm:  0.05730992127999999999999999999999999999999999999999999999999999999999999999999999997
            apm: [0.05730992128000000000000000000000000000000000000000000000000000000000000000000 +/- 4.91e-78]
          sreal:  0.0573099
          dreal:  0.05730992128
          ereal:  0.057309921279999999983
          qreal:  0.05730992128
          oreal:  0.05730992128
          mreal:  0.057309921280000000000000000000000000000000000000000000000000000000000000000000002





|newpage|

.. method:: dist_beta.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following a beta distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D01_Beta.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [1.1, 1.5, 14], b = [7, 3, 4],  xlim = [0, 0.99], ylim = [0, 40] )
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta/dreal_dist_beta_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).hf(x)))
            fpm:  14.6720336657213
            mpm:  14.672033665721342969536181502149849053151587228981794895252035495380111609184887
            dpm:  14.672033665721342969536181502149849053151587228981794895252035495380111609184887
            gpm:  14.67203366572134296953618150214984905315158722898179489525203549538011160918488703
            apm: [14.67203366572134296953618150214984905315158722898179489525203549538011160918 +/- 5.99e-75]
          sreal:  14.67204
          dreal:  14.6720336657213
          ereal:  14.672033665721342969
          qreal:  14.6720336657213429695361815021499
          oreal:  14.672033665721342969536181502149849053151587228981794895252035495380111
          mreal:  14.672033665721342969536181502149849053151587228981794895252035495380111609184888




|newpage|

.. method:: dist_beta.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a beta distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D01_Beta.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [1.1, 1.5, 14], b = [7, 3, 4],  xlim = [0, 0.99], ylim = [0, 40] )
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta/dreal_dist_beta_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).chf(x)))
            fpm:  2.85928152400171
            mpm:  2.8592815240017061777563925724014918677144395720784128573386601376895392091552461
            dpm:  2.8592815240017061777563925724014918677144395720784128573386601376895392091552461
            gpm:  2.859281524001706177756392572401491867714439572078412857338660137689539209155246071
            apm: [2.859281524001706177756392572401491867714439572078412857338660137689539209155 +/- 3.21e-76]
          sreal:  2.859282
          dreal:  2.85928152400171
          ereal:  2.8592815240017061781
          qreal:  2.85928152400170617775639257240149
          oreal:  2.8592815240017061777563925724014918677144395720784128573386601376895392
          mreal:  2.859281524001706177756392572401491867714439572078412857338660137689539209155246











|newpage|

.. method:: dist_beta.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a beta  distribution:


    .. math:: \text{qtf}_X(q) = \mathrm{ibeta\_inv}(a, b, q).


    Here `\mathrm{ibeta\_inv}(\cdot)` denotes the inverse of the real normalised incomplete beta function.


    The following function from `D01_Beta.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta.py>`__ produces a plot of the quantile function:


    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [1.1, 1.5, 14], b = [7, 3, 4],  xlim = [0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta/dreal_dist_beta_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).qtf(q)))
            fpm:  0.559003324084881
            mpm:  0.55900332408488121467563072673549789731459870042912631845860123048295087079883354
            dpm:  0.55900332408488121467563072673549789731459870042912631845860123048295087079883354
            gpm:  0.5590033240848812146756307267354978973145987004291263184586012304829508707988335396
            apm: [0.55900332408488121467563072673549789731459870042912631845860123048295087079883354 +/- 1.48e-81]
          sreal:  0.5590033
          dreal:  0.559003324084881
          ereal:  0.55900332408488121464
          qreal:  0.559003324084881214675630726735498
          oreal:  0.55900332408488121467563072673549789731459870042912631845860123048295088
          mreal:  0.55900332408488121467563072673549789731459870042912631845860123048295087079883354





|newpage|

.. method:: dist_beta.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a beta  distribution:


    .. math:: \text{isf}_X(q) = \mathrm{ibetac\_inv}(a, b, q).


    The following function from `D01_Beta.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [1.1, 1.5, 14], b = [7, 3, 4],  xlim = [0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta/dreal_dist_beta_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).isf(q)))
            fpm:  0.218681142859793
            mpm:  0.21868114285979268204090177573289641126736056611958114400848069866987282394328379
            dpm:  0.21868114285979268204090177573289641126736056611958114400848069866987282394328379
            gpm:  0.21868114285979268204090177573289641126736056611958114400848069866987282394328379
            apm: [0.21868114285979268204090177573289641126736056611958114400848069866987282394328379 +/- 5.20e-82]
          sreal:  0.2186812
          dreal:  0.218681142859793
          ereal:  0.21868114285979268205
          qreal:  0.218681142859792682040901775732896
          oreal:  0.21868114285979268204090177573289641126736056611958114400848069866987282
          mreal:  0.21868114285979268204090177573289641126736056611958114400848069866987282394328379






|newpage|

.. method:: dist_beta.mode()

    Returns the mode of a random variable `X`, following a beta distribution. 

    .. math:: \text{mode}_X = \frac{(a - 1)}{(a + b - 2)} \quad \text{for } a > 1 \text{ and } b > 1

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).mode()))
            fpm:  0.363636363636364
            mpm:  0.36363636363636363636363636363636363636363636363636363636363636363636363636363636
            dpm:  0.36363636363636363636363636363636363636363636363636363636363636363636363636363636
            gpm:  0.3636363636363636363636363636363636363636363636363636363636363636363636363636363634
            apm: [0.36363636363636363636363636363636363636363636363636363636363636363636363636363636 +/- 3.98e-81]
          sreal:  0.3636364
          dreal:  0.363636363636364
          ereal:  0.36363636363636363637
          qreal:  0.363636363636363636363636363636364
          oreal:  0.36363636363636363636363636363636363636363636363636363636363636363636364
          mreal:  0.36363636363636363636363636363636363636363636363636363636363636363636363636363636



|cr|

.. method:: dist_beta.median()

    Returns the median of a random variable `X`, following a beta distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).median()))
            fpm:  0.378528624245202
            mpm:  0.3785286242452020237055353973278061040413218115392758284243233221106071870007315
            dpm:  0.3785286242452020237055353973278061040413218115392758284243233221106071870007315
            gpm:  0.3785286242452020237055353973278061040413218115392758284243233221106071870007314999
            apm: [0.37852862424520202370553539732780610404132181153927582842432332211060718700073150 +/- 6.73e-82]
          sreal:  0.3785286
          dreal:  0.378528624245202
          ereal:  0.37852862424520202368
          qreal:  0.378528624245202023705535397327806
          oreal:  0.37852862424520202370553539732780610404132181153927582842432332211060719
          mreal:  0.37852862424520202370553539732780610404132181153927582842432332211060718700073151



|cr|

.. method:: dist_beta.mean()

    Returns the mean of a random variable `X`, following a beta distribution:

    .. math:: \text{mean}_X = \frac{a}{a + b}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).mean()))
            fpm:  0.384615384615385
            mpm:  0.38461538461538461538461538461538461538461538461538461538461538461538461538461538
            dpm:  0.38461538461538461538461538461538461538461538461538461538461538461538461538461538
            gpm:  0.3846153846153846153846153846153846153846153846153846153846153846153846153846153848
            apm: [0.38461538461538461538461538461538461538461538461538461538461538461538461538461538 +/- 4.82e-81]
          sreal:  0.3846154
          dreal:  0.384615384615385
          ereal:  0.38461538461538461538
          qreal:  0.384615384615384615384615384615385
          oreal:  0.38461538461538461538461538461538461538461538461538461538461538461538462
          mreal:  0.38461538461538461538461538461538461538461538461538461538461538461538461538461538



|cr|

.. method:: dist_beta.variance()

    Returns the variance of a random variable `X`, following a beta distribution:

    .. math:: \text{variance}_X = \frac{ab}{(a + b)^2 (a + b + 1)}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).variance()))
            fpm:  0.0169061707523246
            mpm:  0.016906170752324598478444632290786136939983093829247675401521555367709213863060017
            dpm:  0.01690617075232459847844463229078613693998309382924767540152155536770921386306002
            gpm:  0.01690617075232459847844463229078613693998309382924767540152155536770921386306001664
            apm: [0.01690617075232459847844463229078613693998309382924767540152155536770921386306002 +/- 3.77e-81]
          sreal:  0.01690617
          dreal:  0.0169061707523246
          ereal:  0.016906170752324598478
          qreal:  0.0169061707523245984784446322907861
          oreal:  0.016906170752324598478444632290786136939983093829247675401521555367709214
          mreal:  0.016906170752324598478444632290786136939983093829247675401521555367709213863060017



|cr|

.. method:: dist_beta.stdev()

    Returns the standard deviation of a random variable `X`, following a beta distribution:

    .. math:: \text{stdev}_X = \sqrt{\text{variance}_X}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).stdev()))
            fpm:  0.130023731496695
            mpm:  0.1300237314966948580784028195947608142508901369405349521512026300910510430572671
            dpm:  0.13002373149669485807840281959476081425089013694053495215120263009105104305726711
            gpm:  0.1300237314966948580784028195947608142508901369405349521512026300910510430572670986
            apm: [0.13002373149669485807840281959476081425089013694053495215120263009105104305726710 +/- 4.52e-81]
          sreal:  0.1300237
          dreal:  0.130023731496695
          ereal:  0.13002373149669485807
          qreal:  0.130023731496694858078402819594761
          oreal:  0.13002373149669485807840281959476081425089013694053495215120263009105104
          mreal:  0.1300237314966948580784028195947608142508901369405349521512026300910510430572671



|cr|

.. method:: dist_beta.skewness()

    Returns the skewness of a random variable `X`, following a beta distribution:

    .. math:: \text{skewness}_X = \frac{2(b - a)\sqrt{a + b + 1}}{(a + b + 2)\sqrt{ab}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).skewness()))
            fpm:  0.236643191323987
            mpm:  0.23664319132398464170269313166246468193662004923177361291518878676571289836422623
            dpm:  0.23664319132398464170269313166246468193662004923177361291518878676571289836422603
            gpm:  0.2366431913239846417026931316624646819366200492317736129151887867657128983642262339
            apm: [0.236643191323984641702693131662464681936620049231773612915188786765712898364226 +/- 7.32e-79]
          sreal:  0.2366432
          dreal:  0.236643191323985
          ereal:  0.23664319132398464171
          qreal:  0.236643191323984641702693131662465
          oreal:  0.2366431913239846417026931316624646819366200492317736129151887867657129
          mreal:  0.23664319132398464170269313166246468193662004923177361291518878676571289836422612


|cr|

.. method:: dist_beta.kurtosis()

    Returns the kurtosis of a random variable `X`, following a beta distribution:

    .. math:: \text{kurtosis}_X = 3 +  \frac{6[(a - b)^2(a + b + 1) - a b (a + b + 2)]}{a b (a + b + 2)(a + b + 3)}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).kurtosis()))
            fpm:  2.70374999999998
            mpm:  2.7037499999999999999999999999999999999999999999999999999999999999999999999999994
            dpm:  2.7037499999999999999999999999999999999999999999999999999999999999999999999999960
            gpm:  2.703749999999999999999999999999999999999999999999999999999999999999999999999999405
            apm: [2.70375000000000000000000000000000000000000000000000000000000000000000000000000 +/- 8.43e-78]
          sreal:  2.70375
          dreal:  2.70375
          ereal:  2.7037500000000000001
          qreal:  2.70375
          oreal:  2.70375
          mreal:  2.70375


|cr|

.. method:: dist_beta.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following a beta distribution:

    .. math:: \text{KurtosisExcess}_X =  \frac{6[(a - b)^2(a + b + 1) - a b (a + b + 2)]}{a b (a + b + 2)(a + b + 3)}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).kurtosis_excess()))
            fpm:  -0.296250000000018
            mpm:  -0.2962500000000000000000000000000000000000000000000000000000000000000000000000006
            dpm:  -0.29625000000000000000000000000000000000000000000000000000000000000000000000000400
            gpm:  -0.2962500000000000000000000000000000000000000000000000000000000000000000000000005954
            apm: [-0.29625000000000000000000000000000000000000000000000000000000000000000000000000 +/- 8.43e-78]
          sreal:  -0.29625
          dreal:  -0.29625
          ereal:  -0.29624999999999999999
          qreal:  -0.29625
          oreal:  -0.29625
          mreal:  -0.29625


|cr|

.. method:: dist_beta.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following a beta distribution:

    .. math:: \text{SupportLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).support_lower_endpoint()))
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

.. method:: dist_beta.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following a beta distribution:

    .. math:: \text{SupportUpperEndpoint}_X = 1

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).support_upper_endpoint()))
            fpm:  1
            mpm:  1.0
            dpm:  1
            gpm:  1.0
            apm:  1.00000000000000000000000000000000000000000000000000000000000
          sreal:  1
          dreal:  1
          ereal:  1
          qreal:  1
          oreal:  1
          mreal:  1


|cr|

.. method:: dist_beta.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following a beta distribution:

    .. math:: \text{RangeLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).range_lower_endpoint()))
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

.. method:: dist_beta.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following a beta distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 5; b = 8; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).range_upper_endpoint()))
            fpm:  1
            mpm:  1.0
            dpm:  1
            gpm:  1.0
            apm:  1.00000000000000000000000000000000000000000000000000000000000
          sreal:  1
          dreal:  1
          ereal:  1
          qreal:  1
          oreal:  1
          mreal:  1














|newpage|

.. method:: dist_beta.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a beta  distribution:

    .. math:: C_X(t) = {}_1F_1 (a, a+b; it).

    where `{}_1F_1()` is Kummer's confluent hypergeometric function (of the first kind).


    The following function from `D01_Beta.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [11.5], b = [22.0], tlim = [-44, 44])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta/fpm_dist_beta_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_beta(a, b).c_x(t)))
            fpm:  (0.93428489266467, 0.336907269645603)
            mpm:  (0.93428489266467024348896479519292291, 0.33690726964560335844737055912735091)
            dpm:  (0.93428489266467024668049771664246593, 0.33690726964560335058669453275376556)
            gpm:  (0.93428489266467024348896479519292290986, 0.33690726964560335844737055912735091017)
            apm: ([0.9342848926646702434889647951929229 +/- 1.00e-35], [0.33690726964560335844737055912735090 +/- 7.16e-36])




|newpage|

.. method:: dist_beta.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a beta  distribution:

    .. math:: M_X(t) = {}_1F_1 (a, a+b; t).

    where `{}_1F_1()` is Kummer's confluent hypergeometric function (of the first kind).


    The following function from `D01_Beta.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [1.1, 1.5, 14], b = [7, 3, 4], tlim = [-2, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta/fpm_dist_beta_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).m_x(t)))
            fpm:  1.42341889624664
            mpm:  1.423418896246644026511389482750921063419626836763733092892961327373544419195654
            dpm:  1.423418896246644026511389482750921063419626836763733092892961327373544419195654
            gpm:  1.423418896246644026511389482750921063419626836763733092892961327373544419195654001
            apm: [1.4234188962466440265113894827509210634196268367637330928929613273735444191956540 +/- 4.31e-80]




|newpage|

.. method:: dist_beta.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following a beta  distribution:

    .. math:: K_X(t) = \log ( {}_1F_1 (a, a+b; t) ),


    The following function from `D01_Beta.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [1.1, 1.5, 14], b = [7, 3, 4], tlim = [-2, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D01_Beta/fpm_dist_beta_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_beta(a, b).k_x(t)))
            fpm:  0.353061651224622
            mpm:  0.353061651224622300549557116537504384177165054775911083836397938029304462086254085415788351
            dpm:  0.353061651224622300549557116537504384177165054775911083836397938029304462086254085415788348
            gpm:  0.35306165122462230054955711653750438417716505477591108383639793802930446208625408541578834794
            apm: [0.353061651224622300549557116537504384177165054775911083836397938029304462086254085415788351 +/- 5.48e-91]






|newpage|

.. method:: dist_beta.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following a beta  distribution:

    .. math:: \mu'_{h} = \frac{\Gamma(a+h)\Gamma(a+b)}{\Gamma(a)\Gamma(a+b+h)}


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_beta(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 0.38461538461538464
            mpm, mu[1]: 0.3846153846153846153846153846153846153846153846153846153846153846153846
            dpm, mu[1]: 0.3846153846153846153846153846153846153846153846153846153846153846153846
            gpm, mu[1]: 0.3846153846153846153846153846153846153846153846153846153846153846153846157
            apm, mu[1]: [0.3846153846153846153846153846153846153846153846153846153846153846153846 +/- 1.58e-71]

            fpm, mu[2]: 0.16483516483516483
            mpm, mu[2]: 0.1648351648351648351648351648351648351648351648351648351648351648351648
            dpm, mu[2]: 0.1648351648351648351648351648351648351648351648351648351648351648351648
            gpm, mu[2]: 0.1648351648351648351648351648351648351648351648351648351648351648351648356
            apm, mu[2]: [0.1648351648351648351648351648351648351648351648351648351648351648351648 +/- 3.57e-71]

            fpm, mu[3]: 0.07692307692307693
            mpm, mu[3]: 0.07692307692307692307692307692307692307692307692307692307692307692307692
            dpm, mu[3]: 0.07692307692307692307692307692307692307692307692307692307692307692307692
            gpm, mu[3]: 0.0769230769230769230769230769230769230769230769230769230769230769230769236
            apm, mu[3]: [0.07692307692307692307692307692307692307692307692307692307692307692307692 +/- 3.60e-72]

            fpm, mu[4]: 0.038461538461538464
            mpm, mu[4]: 0.03846153846153846153846153846153846153846153846153846153846153846153846
            dpm, mu[4]: 0.03846153846153846153846153846153846153846153846153846153846153846153846
            gpm, mu[4]: 0.0384615384615384615384615384615384615384615384615384615384615384615384618
            apm, mu[4]: [0.03846153846153846153846153846153846153846153846153846153846153846153846 +/- 1.80e-72]



|newpage|

.. method:: dist_beta.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following a beta  distribution: The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_beta(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 0.38461538461538464
            mpm, kappa[1]: 0.3846153846153846153846153846153846153846153846153846153846153846153846
            dpm, kappa[1]: 0.3846153846153846153846153846153846153846153846153846153846153846153846
            gpm, kappa[1]: 0.3846153846153846153846153846153846153846153846153846153846153846153846157
            apm, kappa[1]: [0.3846153846153846153846153846153846153846153846153846153846153846153846 +/- 1.58e-71]

            fpm, kappa[2]: 0.01690617075232459
            mpm, kappa[2]: 0.01690617075232459847844463229078613693998309382924767540152155536770921
            dpm, kappa[2]: 0.0169061707523245984784446322907861369399830938292476754015215553677092
            gpm, kappa[2]: 0.01690617075232459847844463229078613693998309382924767540152155536770921351
            apm, kappa[2]: [0.0169061707523245984784446322907861369399830938292476754015215553677092 +/- 2.38e-71]

            fpm, kappa[3]: 0.000520189869302301
            mpm, kappa[3]: 0.0005201898693022953377982963781780349827687105793614669354314324728525916
            dpm, kappa[3]: 0.00052018986930229533779829637817803498276871057936146693543143247285261
            gpm, kappa[3]: 0.0005201898693022953377982963781780349827687105793614669354314324728525916376
            apm, kappa[3]: [0.0005201898693022953377982963781780349827687105793614669354314324728526 +/- 1.99e-71]

            fpm, kappa[4]: -8.46737630663813e-05
            mpm, kappa[4]: -0.00008467376306637637023227763848090267233254423578892009869316586268273696
            dpm, kappa[4]: -0.00008467376306637637023227763848090267233254423578892009869316586268275
            gpm, kappa[4]: -8.467376306637637023227763848090267233254423578892009869316586268273695619e-05
            apm, kappa[4]: [-8.46737630663763702322776384809026723325442357889200986931658626827e-5 +/- 5.72e-71]



|newpage|


Additional information
..........................


The following relations hold:

.. math::
    :nowrap:

    \begin{eqnarray}
        I(a,b;x) & = & 1-I(b,a;1-x)  \\
        I(a,b;x) & = &  \binom{n}{a} x^a (1-x)^{b-1} + I(a+1,b-1; x)  \\
        I(a,b;x) & = &  \binom{n}{a} x^a (1-x)^{b} + I(a+1,b; x)  \\
        I(a,b+1;x) & = &  \binom{n}{a} x^a (1-x)^{b} + I(a,b; x)  \\
        I(a,b;x) & = &  \binom{n}{a+b} x^a (1-x)^{b} \frac{a}{a+b-x} + I(a+1,b+1; x)  \\
        I(a,b;x) & = &  F\left(2a,2b, \frac{nx}{m-mx}\right)
    \end{eqnarray}








	