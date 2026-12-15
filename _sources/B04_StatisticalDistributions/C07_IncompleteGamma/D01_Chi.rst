

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




.. _rst_dist_chi: 

Chi Distribution
===============================================================================


The chi distribution is a continuous probability distribution with `n > 0` degrees of freedom and the support interval `(0,+\infty)`.

See also Wikipedia :cite:p:`WikipediaDis42`, MathWorld :cite:p:`WolframDis42`, :cite:t:`CharfunDis42`, :cite:t:`Ehrhardt2018` (3.9.5)

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi.cs>`__. 



|cr|

.. _Ctx_ChiPdf:

.. method:: math53.chi_pdf(n, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the chi distribution:


    .. math:: \text{pdf}(x) = 2x \times f_{\chi^2}\left(x^2, n\right).

    Here `f_{\chi^2}(x,n)` denotes the probability density function of a random variable following an chi  distribution with `n` degress of freedom.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; x = 3.6
        >>> print('math53:', math53.chi2_pdf(n, x))
        >>> print(' dreal:', dreal.dist_chi(n).pdf(x))
        >>> print('   fpm:', fpm.dist_chi(n).pdf(x))
            math53: 0.40566079721288084
             dreal: 0.40566079721288073
               fpm: 0.4056607972128804



|cr|

.. _Ctx_ChiCdf:

.. method:: math53.chi_cdf(n, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the chi distribution:

    .. math:: \text{cdf}(x) = P(n/2, x^2/2).

    Here `P(\cdot)` denotes the lower regularized incomplete gamma function (:ref:`RealGammaP <rst_mpm_gamma_p>`).


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; x = 3.6
        >>> print('math53:', math53.chi_cdf(n, x))
        >>> print('math53:', dreal.dist_chi(n).cdf(x))
        >>> print('   fpm:', fpm.dist_chi(n).cdf(x))
            math53: 0.7740831294977099
             dreal: 0.7740831294977099
               fpm: 0.7740831294977099



|cr|

.. _Ctx_ChiQtf:

.. method:: math53.chi_qtf(n, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the chi distribution:

    .. math:: \text{qtf}(q) =  \sqrt{2 P^{-1}(n/2, q)}.

    Here `P^{-1}(\cdot)` denotes the inverse of the lower regularized incomplete gamma function (:ref:`RealGammaPInv <rst_mpm_real_gamma_p_inv>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; q = 0.9;
        >>> print('math53:', math53.chi2_qtf(n, q))
        >>> print(' dreal:', dreal.dist_chi(n).qtf(q))
        >>> print('   fpm:', fpm.dist_chi(n).qtf(q))
            math53: 3.9983970753422255
             dreal: 3.998397075342225
               fpm: 3.99839707534223




|cr|


.. py:class:: ctx.dist_chi(n)

    Returns an instance of the ``dist_chi`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_chi = mpm.dist_chi(n=10) # create a chi distribution with 10 degrees of freedom
        >>> dist_chi.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('2.1920831428277419e-5')




|newpage|

.. method:: dist_chi.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an chi distribution:


    .. math:: \text{pdf}_X(x) = 2x \times f_{\chi^2}\left(x^2, n\right).


    Here `f_{\chi^2}(x,n)` denotes the probability density function of a random variable following an chi  distribution with `n` degress of freedom.

    The following function from `D01_Chi.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [1, 5, 12], xlim = [0.0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi/dreal_dist_chi_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).pdf(x)))
            fpm:  2.19208314282774E-05
            mpm:  0.0000219208314282774229273222312581487635490622602493056987142300281424604497641152011530693117
            dpm:  0.0000219208314282774229273222312581487635490622602493056987142300281424604497641152011530693123
            gpm:  2.192083142827742292732223125814876354906226024930569871423002814246044976411520115306931166e-05
            apm: [2.1920831428277422927322231258148763549062260249305698714230028142460449764115201153069312e-5 +/- 4.45e-94]
          sreal:  2.192084E-05
          dreal:  2.19208314282774E-05
          ereal:  2.1920831428277422933e-05
          qreal:  2.19208314282774229273222312581488e-05
          oreal:  2.1920831428277422927322231258148763549062260249305698714230028142460449e-05
          mreal:  2.19208314282774229273222312581487635490622602493056987142300281424604497641152011530693108E-05




|newpage|


.. method:: dist_chi.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an chi distribution:

    .. math:: \text{cdf}_X(x) = P(n/2, x^2/2).


    The following function from `D01_Chi.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [1, 5, 12], xlim = [0.0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi/dreal_dist_chi_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).cdf(x)))
            fpm:  1.35574529752266E-06
            mpm:  0.00000135574529752266319725216523003419922267145080374286031276966938680136114898667425966857551
            dpm:  0.00000135574529752266319725216523003419922267145080374286031276966938680136114898667425966857551
            gpm:  1.3557452975226631972521652300341992226714508037428603127696693868013611489866742596685755099e-06
            apm: [1.35574529752266319725216523003419922267145080374286031276966938680136114898667425966857551e-6 +/- 7.00e-96]
          sreal:  1.355746E-06
          dreal:  1.35574529752266E-06
          ereal:  1.3557452975226631975e-06
          qreal:  1.3557452975226631972521652300342e-06
          oreal:  1.3557452975226631972521652300341992226714508037428603127696693868013611e-06
          mreal:  1.35574529752266319725216523003419922267145080374286031276966938680136114898667425966857546E-06




|newpage|

.. method:: dist_chi.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an chi distribution:

    .. math:: \text{sf}_X(x) = Q(n/2, x^2/2).


    The following function from `D01_Chi.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [1, 5, 12], xlim = [0.0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi/dreal_dist_chi_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> n = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).sf(x)))
            fpm:  0.999998644254703
            mpm:  0.999998644254702477336802747834769965800777328549196257139687230330613198638851013325740331
            dpm:  0.999998644254702477336802747834769965800777328549196257139687230330613198638851013325740331
            gpm:  0.99999864425470247733680274783476996580077732854919625713968723033061319863885101332574033101
            apm: [0.999998644254702477336802747834769965800777328549196257139687230330613198638851013325740331 +/- 5.06e-91]
          sreal:  0.9999986
          dreal:  0.999998644254702
          ereal:  0.99999864425470247738
          qreal:  0.99999864425470247733680274783477
          oreal:  0.9999986442547024773368027478347699658007773285491962571396872303306132
          mreal:  0.999998644254702477336802747834769965800777328549196257139687230330613198638851013325740331



|newpage|

.. method:: dist_chi.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following a chi distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D01_Chi.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [1, 5, 12], xlim = [0.0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi/dreal_dist_chi_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).hf(x)))
            fpm:  2.19208611473818E-05
            mpm:  0.0000219208611473818411375045904424878343146407346766089126091843730688004486142155130703510463
            dpm:  0.0000219208611473818411375045904424878343146407346766089126091843730688004486142155130703510470
            gpm:  2.1920861147381841137504590442487834314640734676608912609184373068800448614215513070351046321e-05
            apm: [2.1920861147381841137504590442487834314640734676608912609184373068800448614215513070351046e-5 +/- 4.99e-94]
          sreal:  2.192087E-05
          dreal:  2.19208611473819E-05
          ereal:  2.1920861147381841142e-05
          qreal:  2.19208611473818411375045904424878e-05
          oreal:  2.1920861147381841137504590442487834314640734676608912609184373068800448e-05
          mreal:  2.19208611473818411375045904424878343146407346766089126091843730688004486142155130703510454E-05




|newpage|

.. method:: dist_chi.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a chi distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D01_Chi.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [1, 5, 12], xlim = [0.0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi/dreal_dist_chi_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).chf(x)))
            fpm:  1.35574621642097E-06
            mpm:  0.00000135574621654614971593339340339409844503800207938270647005751038298713633901703379065431321
            dpm:  0.00000135574621654614971593339340339409844503800207938270647005751038298713633901703379065268820
            gpm:  1.355746216546149715933393403394098445038002079382706470057510382987136339017033790654804115e-06
            apm: [1.355746216546149715933393403394098445038002079382706470057510382987136339017033790654e-6 +/- 6.82e-91]
          sreal:  1.370908E-06
          dreal:  1.35574621682762E-06
          ereal:  1.355746216546107422e-06
          qreal:  1.35574621654614971593339340342763e-06
          oreal:  1.3557462165461497159333934033940984450380020793827064700575103829817977e-06
          mreal:  1.35574621654614971593339340339409844503800207938270647005751038298713633901703379065469269E-06












|newpage|

.. method:: dist_chi.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an chi distribution:

    .. math:: \text{qtf}_X(q) =  \sqrt{2 P^{-1}(n/2, q)}.


    The following function from `D01_Chi.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [1, 5, 12], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi/dreal_dist_chi_qtf  .*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 10; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).qtf(q)))
            fpm:  3.99839707534223
            mpm:  3.99839707534222529661514999330182733584903574891696930250733439086512354174678290695498324
            dpm:  3.99839707534222529661514999330182733584903574891696930250733439086512354174678290695498324
            gpm:  3.9983970753422252966151499933018273358490357489169693025073343908651235417467829069549832353
            apm: [3.99839707534222529661514999330182733584903574891696930250733439086512354174678290695498323 +/- 5.54e-90]
          sreal:  3.998397
          dreal:  3.99839707534223
          ereal:  3.9983970753422252964
          qreal:  3.99839707534222529661514999330183
          oreal:  3.9983970753422252966151499933018273358490357489169693025073343908651235
          mreal:  3.99839707534222529661514999330182733584903574891696930250733439086512354174678290695498324





|newpage|

.. method:: dist_chi.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an chi distribution:

    .. math:: \text{isf}_X(q) =  \sqrt{2 Q^{-1}(n/2, q)}.


    The following function from `D01_Chi.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [1, 5, 12], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi/dreal_dist_chi_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 10; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).isf(q)))
            fpm:  2.20571576861692
            mpm:  2.20571576861691973595992070174450602044903621425401058237684138409777740367946850391132531
            dpm:  2.20571576861691973595992070174450602044903621425401058237684138409777740367946850391132531
            gpm:  2.2057157686169197359599207017445060204490362142540105823768413840977774036794685039113253101
            apm: [2.20571576861691973595992070174450602044903621425401058237684138409777740367946850391132531 +/- 1.06e-90]
          sreal:  2.205716
          dreal:  2.20571576861692
          ereal:  2.2057157686169197356
          qreal:  2.20571576861691973595992070174451
          oreal:  2.2057157686169197359599207017445060204490362142540105823768413840977774
          mreal:  2.20571576861691973595992070174450602044903621425401058237684138409777740367946850391132531





|newpage|

.. method:: dist_chi.mode()

    Returns the mode of a random variable `X`, following a chi distribution. Since the chi distribution is skewed, the mode is unique:

    .. math:: \text{mode}_X = \sqrt{n - 1} \quad \text{for } n \ge 1


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).mode()))
            fpm:  3
            mpm:  3.0
            dpm:  3
            gpm:  3.0
            apm:  3.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  3
          dreal:  3
          ereal:  3
          qreal:  3
          oreal:  3
          mreal:  3



|cr|

.. method:: dist_chi.median()

    Returns the median of a random variable `X`, following a chi distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).median()))
            fpm:  3.05643873905432
            mpm:  3.05643873905432095127335044394669629745560182404339091787572752374252000865798036401787493
            dpm:  3.05643873905432095127335044394669629745560182404339091787572752374252000865798036401787493
            gpm:  3.0564387390543209512733504439466962974556018240433909178757275237425200086579803640178749346
            apm: [3.05643873905432095127335044394669629745560182404339091787572752374252000865798036401787493 +/- 4.89e-90]
          sreal:  3.056439
          dreal:  3.05643873905432
          ereal:  3.0564387390543209513
          qreal:  3.0564387390543209512733504439467
          oreal:  3.05643873905432095127335044394669629745560182404339091787572752374252
          mreal:  3.05643873905432095127335044394669629745560182404339091787572752374252000865798036401787493



|cr|

.. method:: dist_chi.mean()

    Returns the mean of a random variable `X`, following a chi distribution:

    .. math:: \text{mean}_X = \mu'_1

    where `\mu'_1` is the first raw moment of the distribution (see below).


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).mean()))
            fpm:  3.08432775979986
            mpm:  3.0843277597998638994568986902948408386609407159848850380407262755774316453182430551100691
            dpm:  3.08432775979986389945689869029484083866094071598488503804072627557743164531824305511006909
            gpm:  3.0843277597998638994568986902948408386609407159848850380407262755774316453182430551100690977
            apm: [3.08432775979986389945689869029484083866094071598488503804072627557743164531824305511006910 +/- 3.68e-90]
          sreal:  3.084328
          dreal:  3.08432775979986
          ereal:  3.0843277597998638995
          qreal:  3.08432775979986389945689869029484
          oreal:  3.0843277597998638994568986902948408386609407159848850380407262755774309
          mreal:  3.0843277597998638994568986902948408386609407159848850380407262755774316453182430551100691



|cr|

.. method:: dist_chi.variance()

    Returns the variance of a random variable `X`, following a chi distribution:


    .. math:: \text{variance}_X = \mu'_2 - (\mu'_1)^2

    where `\mu'_1` and `\mu'_2` are the first and second raw moments of the distribution (see below).


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).variance()))
            fpm:  0.486922270127952
            mpm:  0.486922270127953061326422433291361276719234202484287259331088953499051424751309573704017472
            dpm:  0.48692227012795306132642243329136127671923420248428725933108895349905142475130957370401752
            gpm:  0.48692227012795306132642243329136127671923420248428725933108895349905142475130957370401747158
            apm: [0.4869222701279530613264224332913612767192342024842872593310889534990514247513095737040175 +/- 3.72e-89]
          sreal:  0.4869213
          dreal:  0.486922270127952
          ereal:  0.48692227012795306126
          qreal:  0.486922270127953061326422433291362
          oreal:  0.48692227012795306132642243329136127671923420248428725933108895349905624
          mreal:  0.486922270127953061326422433291361276719234202484287259331088953499051424751309573704017462



|cr|

.. method:: dist_chi.stdev()

    Returns the standard deviation of a random variable `X`, following a chi distribution:

    .. math:: \text{stdev}_X = \sigma_X = \sqrt{\text{variance}_X}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).stdev()))
            fpm:  0.69779815858739
            mpm:  0.697798158587390556698341676614868284606444709233189454973399179974174793018086932345966155
            dpm:  0.697798158587390556698341676614868284606444709233189454973399179974174793018086932345966190
            gpm:  0.6977981585873905566983416766148682846064447092331894549733991799741747930180869323459661551
            apm: [0.6977981585873905566983416766148682846064447092331894549733991799741747930180869323459662 +/- 5.14e-89]
          sreal:  0.6977975
          dreal:  0.69779815858739
          ereal:  0.69779815858739055662
          qreal:  0.697798158587390556698341676614869
          oreal:  0.69779815858739055669834167661486828460644470923318945497339917997417824
          mreal:  0.697798158587390556698341676614868284606444709233189454973399179974174793018086932345966148



|cr|

.. method:: dist_chi.skewness()

    Returns the skewness of a random variable `X`, following a chi distribution:

    .. math:: \text{skewness}_X = \frac{\mu'_3 - 3\mu'_1\mu'_2 + 2{\mu'_1}^3}{\sigma_X^3}

    where `\mu'_1`, `\mu'_2`, and `\mu'_3` are the first, second, and third raw moments of the distribution (see below).


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).skewness()))
            fpm:  0.237428814290138
            mpm:  0.237428814290101426274906799760810531821077860447543961647346837680700997445834775736801875
            dpm:  0.237428814290101426274906799760810531821077860447543961647346837680700997445834775736801236
            gpm:  0.23742881429010142627490679976081053182107786044754396164734683768070099744583477573680187507
            apm: [0.237428814290101426274906799760810531821077860447543961647346837680700997445834775736802 +/- 5.26e-88]
          sreal:  0.2374469
          dreal:  0.237428814290124
          ereal:  0.23742881429010142759
          qreal:  0.237428814290101426274906799760788
          oreal:  0.23742881429010142627490679976081053182107786044754396164734683768060995
          mreal:  0.237428814290101426274906799760810531821077860447543961647346837680700997445834775736802054


|cr|

.. method:: dist_chi.kurtosis()

    Returns the kurtosis of a random variable `X`, following a chi distribution:

    .. math:: \text{kurtosis}_X = \frac{\mu'_4 - 4\mu'_1\mu'_3 + 6{\mu'_1}^2\mu'_2 - 3{\mu'_1}^4}{\sigma_X^4}

    where `\mu'_1`, `\mu'_2`, `\mu'_3`, and `\mu'_4` are the first, second, third, and fourth raw moments of the distribution (see below).



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).kurtosis()))
            fpm:  3.0085202862114
            mpm:  3.00852028621176173644007950265957768923892466849348718073959794450132842546672616164150019
            dpm:  3.00852028621176173644007950265957768923892466849348718073959794450132842546672616164149945
            gpm:  3.0085202862117617364400795026595776892389246684934871807395979445013284254667261616415001901
            apm: [3.00852028621176173644007950265957768923892466849348718073959794450132842546672616164150 +/- 7.41e-87]
          sreal:  3.008366
          dreal:  3.00852028621157
          ereal:  3.0085202862117617253
          qreal:  3.00852028621176173644007950265977
          oreal:  3.0085202862117617364400795026595776892389246684934871807395979445021035
          mreal:  3.00852028621176173644007950265957768923892466849348718073959794450132842546672616164149876


|cr|

.. method:: dist_chi.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following a chi distribution:

    .. math:: \text{KurtosisExcess}_X =  \sqrt{\text{Kurtosis}_X} - 3


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).kurtosis_excess()))
            fpm:  0.00852028621139699
            mpm:  0.00852028621176173644007950265957768923892466849348718073959794450132842546672616164150019035
            dpm:  0.00852028621176173644007950265957768923892466849348718073959794450132842546672616164149945198
            gpm:  0.008520286211761736440079502659577689238924668493487180739597944501328425466726161641500190349
            apm: [0.00852028621176173644007950265957768923892466849348718073959794450132842546672616164150 +/- 7.41e-87]
          sreal:  0.008365829
          dreal:  0.0085202862115691
          ereal:  0.0085202862117617252232
          qreal:  0.00852028621176173644007950265976661
          oreal:  0.0085202862117617364400795026595776892389246684934871807395979445021035529
          mreal:  0.00852028621176173644007950265957768923892466849348718073959794450132842546672616164149876024


|cr|

.. method:: dist_chi.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following a chi distribution:

    .. math:: \text{SupportLowerEndpoint}_X = 0



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).support_lower_endpoint()))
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

.. method:: dist_chi.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following a chi distribution:

    .. math:: \text{SupportUpperEndpoint}_X = \text{ctx.maxvalue()}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).support_upper_endpoint()))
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

.. method:: dist_chi.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following a chi distribution:

    .. math:: \text{RangeLowerEndpoint}_X = 0


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).range_lower_endpoint()))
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

.. method:: dist_chi.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following a chi distribution:

    .. math:: \text{RangeUpperEndpoint}_X =  +\infty


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).range_upper_endpoint()))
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

.. method:: dist_chi.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an chi distribution:

    .. math::  C_X(t) = {}_1F_1\left( \frac{k}{2},  \frac{1}{2}, \frac{-t^2}{2} \right) + i t \sqrt{2} \frac{\Gamma\left( (k+1)/2 \right)}{\Gamma(k/2)} {}_1F_1\left( \frac{k+1}{2},  \frac{3}{2}, \frac{-t^2}{2} \right).


    The following function from `D01_Chi.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', n = [12], tlim = [-5.0, 5.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi/fpm_dist_chi_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 10; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_chi(n).c_x(t)))
            fpm:  (-0.76385201029067, 0.30113985263096)
            mpm:  (-0.763852010290670268847555770775, 0.301139852630960181885930061845)
            dpm:  (-0.763852010290670268847555770775, 0.301139852630960181885930061847)
            gpm:  (-0.763852010290670268847555770774996, 0.301139852630960181885930061846503)
            apm: ([-0.76385201029067026884755577077 +/- 9.12e-30], [0.30113985263096018188593006185 +/- 8.71e-30])











|newpage|

.. method:: dist_chi.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an chi distribution:

    .. math:: M_X(t) =  {}_1F_1\left( \frac{k}{2},  \frac{1}{2}, \frac{t^2}{2} \right) + t \sqrt{2} \frac{\Gamma\left( (k+1)/2 \right)}{\Gamma(k/2)} {}_1F_1\left( \frac{k+1}{2},  \frac{3}{2}, \frac{t^2}{2} \right).


    The following function from `D01_Chi.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', n = [1, 5, 12], tlim = [-2, 0.5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi/fpm_dist_chi_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 10; t = 0.9; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).m_x(t)))
            fpm:  19.7454814006803
            mpm:  19.74548140068033757098156502383841227689284250261257546672964554094584
            dpm:  19.74548140068033757098156502383841227689284250261257546672964554094584
            gpm:  19.74548140068033757098156502383841227689284250261257546672964554094584169
            apm: [19.74548140068033757098156502383841227689284250261257546672964554094584 +/- 4.66e-69]





|newpage|

.. method:: dist_chi.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an chi distribution:

    .. math:: K_X(t) = \log \left( M_X(t) \right).


    The following function from `D01_Chi.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi  .py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', n = [1, 5, 12], tlim = [-2, 0.5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D01_Chi/fpm_dist_chi_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 10; t = 0.9; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi(n).k_x(t)))
            fpm:  2.98292467533177
            mpm:  2.982924675331772747241820611587114672043009976325421581342295087798629
            dpm:  2.982924675331772747241820611587114672043009976325421581342295087798629
            gpm:  2.982924675331772747241820611587114672043009976325421581342295087798629162
            apm: [2.982924675331772747241820611587114672043009976325421581342295087798629 +/- 3.34e-70]







|newpage|

.. method:: dist_chi.moments(k)

    Returns the first `j` central moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an chi distribution (Wikipedia). The raw moments are calculated from the central moments.

    .. math::  \mu_{X}(j) = 2^{2j} \frac{\Gamma\left( (k+j)/2 \right)}{\Gamma(k/2)} .


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 10; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_chi(n).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 3.084327759799864
            mpm, mu[1]: 3.084327759799863899456898690294840838660940715984885038040726275577432
            dpm, mu[1]: 3.084327759799863899456898690294840838660940715984885038040726275577431
            gpm, mu[1]: 3.084327759799863899456898690294840838660940715984885038040726275577431639
            apm, mu[1]: [3.084327759799863899456898690294840838660940715984885038040726275577432 +/- 5.02e-70]

            fpm, mu[2]: 10.0
            mpm, mu[2]: 10.0
            dpm, mu[2]: 10
            gpm, mu[2]: 10.0
            apm, mu[2]: 10.00000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[3]: 33.927605357798505
            mpm, mu[3]: 33.92760535779850289402588559324324922527034787583373541844798903135175
            dpm, mu[3]: 33.92760535779850289402588559324324922527034787583373541844798903135175
            gpm, mu[3]: 33.92760535779850289402588559324324922527034787583373541844798903135174777
            apm, mu[3]: [33.92760535779850289402588559324324922527034787583373541844798903135175 +/- 4.28e-69]

            fpm, mu[4]: 120.0
            mpm, mu[4]: 120.0
            dpm, mu[4]: 120
            gpm, mu[4]: 120.0
            apm, mu[4]: 120.0000000000000000000000000000000000000000000000000000000000000000000




|newpage|

.. method:: dist_chi.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following an chi distribution. The cumulants are calculated from the moments.



    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 10; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_chi(n).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 3.084327759799864
            mpm, kappa[1]: 3.084327759799863899456898690294840838660940715984885038040726275577432
            dpm, kappa[1]: 3.084327759799863899456898690294840838660940715984885038040726275577431
            gpm, kappa[1]: 3.084327759799863899456898690294840838660940715984885038040726275577431639
            apm, kappa[1]: [3.084327759799863899456898690294840838660940715984885038040726275577432 +/- 5.02e-70]

            fpm, kappa[2]: 0.48692227012795186
            mpm, kappa[2]: 0.4869222701279530613264224332913612767192342024842872593310889534990515
            dpm, kappa[2]: 0.486922270127953061326422433291361276719234202484287259331088953499055
            gpm, kappa[2]: 0.4869222701279530613264224332913612767192342024842872593310889534990514607
            apm, kappa[2]: [0.48692227012795306132642243329136127671923420248428725933108895349905 +/- 2.54e-69]

            fpm, kappa[3]: 0.0806720105590486
            mpm, kappa[3]: 0.08067201055903659022677072393631656569082670080545186488295242749097227
            dpm, kappa[3]: 0.08067201055903659022677072393631656569082670080545186488295242749096
            gpm, kappa[3]: 0.08067201055903659022677072393631656569082670080545186488295242749097227018
            apm, kappa[3]: [0.08067201055903659022677072393631656569082670080545186488295242749097 +/- 8.62e-69]

            fpm, kappa[4]: 0.0020201027504924696
            mpm, kappa[4]: 0.002020102750578957370225283037238403779887470592926048962450868735910148
            dpm, kappa[4]: 0.0020201027505789573702252830372384037798874705929260489624508687360
            gpm, kappa[4]: 0.002020102750578957370225283037238403779887470592926048962450868735910147914
            apm, kappa[4]: [0.002020102750578957370225283037238403779887470592926048962450868736 +/- 1.89e-67]




