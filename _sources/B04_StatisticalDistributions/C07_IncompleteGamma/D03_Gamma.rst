

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_gamma: 

Gamma (Pearson Type III, Erlang) distribution
===============================================================================

The gamma distribution is a continuous probability distribution with shape `a > 0`, scale `b > 0`, and the support interval `[0,+\infty)`. In some sources (including Wikipedia) `a` is called `\alpha`, and `b` is called `\theta`. The version using a rate parameter `\beta = 1/\theta` instead of the scale parameter is also common.

See also Wikipedia :cite:p:`WikipediaDis14`, MathWorld :cite:p:`WolframDis14`, BoostMath :cite:p:`BoostDis14`, :cite:t:`CharfunDis14`, R (Statistical System) :cite:p:`RDis14`, :cite:t:`Ehrhardt2018` (3.9.10).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma.cs>`__. 




|cr|

.. _Ctx_GammaPdf:

.. method:: math53.gamma_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the gamma distribution:

    .. math:: \text{pdf}(x) = \frac{x^{a-1}e^{-x/b}}{\Gamma(a) b^a}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 0.6
        >>> print('math53:', math53.gamma_pdf(a, b, x))
        >>> print(' dreal:', dreal.dist_gamma(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_gamma(a, b).pdf(x))
            math53: 0.2104467967666182
             dreal: 0.21044679676661812
               fpm: 0.210446796766618



|cr|

.. _Ctx_GammaCdf:

.. method:: math53.gamma_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the gamma distribution:

    .. math:: \text{cdf}(x) = P(a,x/b).

    Here `P(\cdot)` denotes the lower regularized incomplete gamma function (:ref:`RealGammaP <rst_mpm_gamma_p>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 0.6;
        >>> print('math53:', math53.gamma_cdf(a, b, x))
        >>> print(' dreal:', dreal.dist_gamma(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_gamma(a, b).cdf(x))
            math53: 0.10717979249891577
             dreal: 0.10717979249891571
               fpm: 0.10717979249891452



|cr|

.. _Ctx_GammaQtf:

.. method:: math53.gamma_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the gamma distribution:

    .. math:: \text{qtf}(q) =  b \cdot P^{-1}(a,q).

    Here `P^{-1}(\cdot)` denotes the inverse of the lower regularized incomplete gamma function (:ref:`RealGammaPInv <rst_mpm_real_gamma_p_inv>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; q = 0.9;
        >>> print('math53:', math53.gamma_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_gamma(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_gamma(a, b).qtf(q))
            math53: 7.575248926836487
             dreal: 7.575248926836486
               fpm: 7.575248926836485





|cr|


.. py:class:: ctx.dist_gamma(a, b)

    Returns an instance of the ``dist_gamma`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_gamma = mpm.dist_gamma(a=1.3, b=2.7) # create a gamma distribution with shape parameter 1.3 and scale parameter 2.7
        >>> dist_gamma.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.21044679676661818')




|newpage|

.. method:: dist_gamma.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a gamma  distribution:

    .. math:: \text{pdf}_X(x) = \frac{x^{a-1}e^{-x/b}}{\Gamma(a) b^a}.

    The following function from `D03_Gamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [1.2, 3.5, 8.4], b = [4, 3, 2],  xlim = [0, 30])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma/dreal_dist_gamma_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).pdf(x)))
            fpm:  0.210446796766618
            mpm:  0.21044679676661818088432423920861775302791530102826295741868464678697192555272242
            dpm:  0.21044679676661818088432423920861775302791530102826295741868464678697192555272242
            gpm:  0.210446796766618180884324239208617753027915301028262957418684646786971925552722419
            apm: [0.21044679676661818088432423920861775302791530102826295741868464678697192555272242 +/- 5.12e-81]
          sreal:  0.2104468
          dreal:  0.210446796766618
          ereal:  0.21044679676661818089
          qreal:  0.210446796766618180884324239208618
          oreal:  0.21044679676661818088432423920861775302791530102826295741868464678697191
          mreal:  0.21044679676661818088432423920861775302791530102826295741868464678697192555272314




|newpage|


.. method:: dist_gamma.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a gamma  distribution:

    .. math:: \text{cdf}_X(x) = P(a,x/b).


    The following function from `D03_Gamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [1.2, 3.5, 8.4], b = [4, 3, 2],  xlim = [0, 30])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma/dreal_dist_gamma_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).cdf(x)))
            fpm:  0.107179792498915
            mpm:  0.10717979249891577352389812773567136407596598494202204495446303967491915306449213
            dpm:  0.10717979249891577352389812773567136407596598494202204495446303967491915306449213
            gpm:  0.10717979249891577352389812773567136407596598494202204495446303967491915306449213
            apm: [0.1071797924989157735238981277356713640759659849420220449544630396749191530644921 +/- 7.54e-80]
          sreal:  0.1071798
          dreal:  0.107179792498916
          ereal:  0.10717979249891577352
          qreal:  0.107179792498915773523898127735671
          oreal:  0.10717979249891577352389812773567136407596598494202204495446303967491914
          mreal:  0.1071797924989157735238981277356713640759659849420220449544630396749191530644925




|newpage|

.. method:: dist_gamma.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a gamma  distribution:

    .. math:: \text{sf}_X(x)  = Q(a,x/b).


    The following function from `D03_Gamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma.py>`__ produces a plot of the survival function:

    .. code-block:: python


        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [1.2, 3.5, 8.4], b = [4, 3, 2],  xlim = [0, 30])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma/dreal_dist_gamma_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).sf(x)))
            fpm:  0.892820207501085
            mpm:  0.89282020750108422647610187226432863592403401505797795504553696032508084693550787
            dpm:  0.89282020750108422647610187226432863592403401505797795504553696032508084693550787
            gpm:  0.8928202075010842264761018722643286359240340150579779550455369603250808469355078705
            apm: [0.8928202075010842264761018722643286359240340150579779550455369603250808469355079 +/- 6.72e-80]
          sreal:  0.8928202
          dreal:  0.892820207501084
          ereal:  0.89282020750108422654
          qreal:  0.892820207501084226476101872264328
          oreal:  0.89282020750108422647610187226432863592403401505797795504553696032508085
          mreal:  0.89282020750108422647610187226432863592403401505797795504553696032508084693550749




|newpage|

.. method:: dist_gamma.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an gamma distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D03_Gamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [1.2, 3.5, 8.4], b = [4, 3, 2],  xlim = [0, 30])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma/dreal_dist_gamma_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).hf(x)))
            fpm:  0.235710163142071
            mpm:  0.23571016314207092774024081912510626741709142151466100147744881223221711709091711
            dpm:  0.23571016314207092774024081912510626741709142151466100147744881223221711709091711
            gpm:  0.2357101631420709277402408191251062674170914215146610014774488122322171170909171093
            apm: [0.2357101631420709277402408191251062674170914215146610014774488122322171170909171 +/- 2.61e-80]
          sreal:  0.2357102
          dreal:  0.235710163142071
          ereal:  0.23571016314207092773
          qreal:  0.235710163142070927740240819125106
          oreal:  0.2357101631420709277402408191251062674170914215146610014774488122322171
          mreal:  0.23571016314207092774024081912510626741709142151466100147744881223221711709091802




|newpage|

.. method:: dist_gamma.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a gamma distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D03_Gamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [1.2, 3.5, 8.4], b = [4, 3, 2],  xlim = [0, 30])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma/dreal_dist_gamma_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).chf(x)))
            fpm:  0.11337005376145
            mpm:  0.11337005376145155362020531466255427349305134356848014950909326398632682239644727
            dpm:  0.11337005376145155362020531466255427349305134356848014950909326398632682239644723
            gpm:  0.1133700537614515536202053146625542734930513435684801495090932639863268223964472607
            apm: [0.1133700537614515536202053146625542734930513435684801495090932639863268223964473 +/- 7.40e-80]
          sreal:  0.1133701
          dreal:  0.113370053761452
          ereal:  0.11337005376145155355
          qreal:  0.113370053761451553620205314662555
          oreal:  0.11337005376145155362020531466255427349305134356848014950909326398632682
          mreal:  0.11337005376145155362020531466255427349305134356848014950909326398632682239644768










|newpage|

.. method:: dist_gamma.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a gamma  distribution:

    .. math:: \text{qtf}_X(q) =  b \cdot P^{-1}(a,q).


    The following function from `D03_Gamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma.py>`__ produces a plot of the quantile function:


    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [1.2, 3.5, 8.4], b = [4, 3, 2],  xlim = [0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma/dreal_dist_gamma_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).qtf(q)))
            fpm:  7.57524892683649
            mpm:  7.5752489268364846660114396562205589413228753518064514533881204656125196245778471
            dpm:  7.5752489268364846660114396562205589413228753518064514533881204656125196245778471
            gpm:  7.575248926836484666011439656220558941322875351806451453388120465612519624577847098
            apm: [7.5752489268364846660114396562205589413228753518064514533881204656125196245778471 +/- 5.91e-80]
          sreal:  7.575247
          dreal:  7.57524892683649
          ereal:  7.5752489268364846652
          qreal:  7.57524892683648466601143965622056
          oreal:  7.5752489268364846660114396562205589413228753518064514533881204656125197
          mreal:  7.5752489268364846660114396562205589413228753518064514533881204656125196245778522





|newpage|

.. method:: dist_gamma.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a gamma  distribution:

    .. math:: \text{isf}_X(q) =  b \cdot Q^{-1}(a,q).


    The following function from `D03_Gamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [1.2, 3.5, 8.4], b = [4, 3, 2], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma/dreal_dist_gamma_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).isf(q)))
            fpm:  0.565801709608578
            mpm:  0.56580170960857819366162783992653096285303855524082496621322246961708848134671615
            dpm:  0.56580170960857819366162783992653096285303855524082496621322246961708848134671614
            gpm:  0.5658017096085781936616278399265309628530385552408249662132224696170884813467161426
            apm: [0.56580170960857819366162783992653096285303855524082496621322246961708848134671614 +/- 3.10e-81]
          sreal:  0.5658017
          dreal:  0.56580170960858
          ereal:  0.56580170960857819435
          qreal:  0.565801709608578193661627839926533
          oreal:  0.56580170960857819366162783992653096285303855524082496621322246961708849
          mreal:  0.5658017096085781936616278399265309628530385552408249662132224696170884813467149





|newpage|

.. method:: dist_gamma.mode()

    Returns the mode of a random variable `X`, following an gamma distribution. 

    .. math:: \text{mode}_X = (a - 1) b

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).mode()))
            fpm:  0.81
            mpm:  0.81
            dpm:  0.81
            gpm:  0.8100000000000000000000000000000000000000000000000000000000000000000000000000000013
            apm: [0.8100000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.41e-80]
          sreal:  0.8099999
          dreal:  0.81
          ereal:  0.80999999999999999989
          qreal:  0.81
          oreal:  0.81000000000000000000000000000000000000000000000000000000000000000000001
          mreal:  0.81000000000000000000000000000000000000000000000000000000000000000000000000000002



|cr|

.. method:: dist_gamma.median()

    Returns the median of a random variable `X`, following an gamma distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).median()))
            fpm:  2.66219743350085
            mpm:  2.6621974335008517059646123355997713170158186057807126722758398045898195638121939
            dpm:  2.6621974335008517059646123355997713170158186057807126722758398045898195638121939
            gpm:  2.66219743350085170596461233559977131701581860578071267227583980458981956381219392
            apm: [2.6621974335008517059646123355997713170158186057807126722758398045898195638121939 +/- 2.25e-80]
          sreal:  2.662197
          dreal:  2.66219743350085
          ereal:  2.6621974335008517069
          qreal:  2.66219743350085170596461233559977
          oreal:  2.6621974335008517059646123355997713170158186057807126722758398045898196
          mreal:  2.6621974335008517059646123355997713170158186057807126722758398045898195638121854



|cr|

.. method:: dist_gamma.mean()

    Returns the mean of a random variable `X`, following an gamma distribution:

    .. math:: \text{mean}_X = a \cdot b,

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).mean()))
            fpm:  3.51
            mpm:  3.51
            dpm:  3.5100000000000000000000000000000000000000000000000000000000000000000000000000000
            gpm:  3.510000000000000000000000000000000000000000000000000000000000000000000000000000003
            apm: [3.5100000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 5.53e-80]
          sreal:  3.51
          dreal:  3.51
          ereal:  3.51
          qreal:  3.51
          oreal:  3.51
          mreal:  3.51



|cr|

.. method:: dist_gamma.variance()

    Returns the variance of a random variable `X`, following an gamma distribution:

    .. math:: \text{variance}_X = a \cdot b^2

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).variance()))
            fpm:  9.477
            mpm:  9.477
            dpm:  9.477000000000000000000000000000000000000000000000000000000000000000000000000000
            gpm:  9.477000000000000000000000000000000000000000000000000000000000000000000000000000006
            apm: [9.477000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 7.29e-79]
          sreal:  9.477
          dreal:  9.477
          ereal:  9.4770000000000000004
          qreal:  9.477
          oreal:  9.477
          mreal:  9.477



|cr|

.. method:: dist_gamma.stdev()

    Returns the standard deviation of a random variable `X`, following an gamma distribution:

    .. math:: \text{stdev}_X = \sqrt{a \cdot b^2}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).stdev()))
            fpm:  3.07847364776767
            mpm:  3.0784736477676725436673323690302370935052143394743080133031674265738153037821955
            dpm:  3.0784736477676725436673323690302370935052143394743080133031674265738153037821955
            gpm:  3.078473647767672543667332369030237093505214339474308013303167426573815303782195479
            apm: [3.078473647767672543667332369030237093505214339474308013303167426573815303782195 +/- 5.72e-79]
          sreal:  3.078474
          dreal:  3.07847364776767
          ereal:  3.0784736477676725437
          qreal:  3.07847364776767254366733236903024
          oreal:  3.0784736477676725436673323690302370935052143394743080133031674265738153
          mreal:  3.0784736477676725436673323690302370935052143394743080133031674265738153037821955



|cr|

.. method:: dist_gamma.skewness()

    Returns the skewness of a random variable `X`, following an gamma distribution:

    .. math:: \text{skewness}_X = \frac{2}{\sqrt{a}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).skewness()))
            fpm:  1.75411603861406
            mpm:  1.7541160386140584294400754239488530447323158629483236543037991034608634209585159
            dpm:  1.7541160386140584294400754239488530447323158629483236543037991034608634209585159
            gpm:  1.754116038614058429440075423948853044732315862948323654303799103460863420958515922
            apm: [1.754116038614058429440075423948853044732315862948323654303799103460863420958516 +/- 5.95e-79]
          sreal:  1.754116
          dreal:  1.75411603861406
          ereal:  1.7541160386140584294
          qreal:  1.75411603861405842944007542394885
          oreal:  1.7541160386140584294400754239488530447323158629483236543037991034608634
          mreal:  1.7541160386140584294400754239488530447323158629483236543037991034608634209585159


|cr|

.. method:: dist_gamma.kurtosis()

    Returns the kurtosis of a random variable `X`, following an gamma distribution:

    .. math:: \text{kurtosis}_X = 3 + \frac{6}{a}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).kurtosis()))
            fpm:  7.61538461538461
            mpm:  7.6153846153846153846153846153846153846153846153846153846153846153846153846153846
            dpm:  7.6153846153846153846153846153846153846153846153846153846153846153846153846153846
            gpm:  7.615384615384615384615384615384615384615384615384615384615384615384615384615384645
            apm: [7.61538461538461538461538461538461538461538461538461538461538461538461538461538 +/- 8.11e-78]
          sreal:  7.615385
          dreal:  7.61538461538461
          ereal:  7.6153846153846153849
          qreal:  7.61538461538461538461538461538462
          oreal:  7.6153846153846153846153846153846153846153846153846153846153846153846154
          mreal:  7.6153846153846153846153846153846153846153846153846153846153846153846153846153846


|cr|

.. method:: dist_gamma.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an gamma distribution:

    .. math:: \text{KurtosisExcess}_X =  \frac{6}{a}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).kurtosis_excess()))
            fpm:  4.61538461538461
            mpm:  4.6153846153846153846153846153846153846153846153846153846153846153846153846153846
            dpm:  4.6153846153846153846153846153846153846153846153846153846153846153846153846153846
            gpm:  4.615384615384615384615384615384615384615384615384615384615384615384615384615384645
            apm: [4.61538461538461538461538461538461538461538461538461538461538461538461538461538 +/- 8.11e-78]
          sreal:  4.615385
          dreal:  4.61538461538461
          ereal:  4.6153846153846153849
          qreal:  4.61538461538461538461538461538462
          oreal:  4.6153846153846153846153846153846153846153846153846153846153846153846154
          mreal:  4.6153846153846153846153846153846153846153846153846153846153846153846153846153846


|cr|

.. method:: dist_gamma.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an gamma distribution:

    .. math:: \text{SupportLowerEndpoint}_X = \text{ctx.lowestvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).support_lower_endpoint()))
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

.. method:: dist_gamma.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an gamma distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).support_upper_endpoint()))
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

.. method:: dist_gamma.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an gamma distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).range_lower_endpoint()))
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

.. method:: dist_gamma.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an gamma distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).range_upper_endpoint()))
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

.. method:: dist_gamma.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a gamma  distribution:

    .. math::  C_X(t) =  (1 - it \cdot b) ) ^{-a}.


    The following function from `D03_Gamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [5.0], b = [2.0], tlim = [-1, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma/fpm_dist_gamma_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_gamma(a, b).c_x(t)))
            fpm:  (0.0103307919561413, 0.284617628542866)
            mpm:  (0.010330791956141302337462766238201835, 0.28461762854286649303114467905446651)
            dpm:  (0.010330791956141302337462766238201835, 0.28461762854286649303114467905446651)
            gpm:  (0.010330791956141302337462766238201835202, 0.28461762854286649303114467905446651396)
            apm: ([0.01033079195614130233746276623820184 +/- 6.00e-36], [0.28461762854286649303114467905446651 +/- 7.95e-36])




|newpage|

.. method:: dist_gamma.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a gamma  distribution:

    .. math:: M_X(t) =  (1 - t \cdot b) ) ^{-a} \quad \text{for } t < 1/b.


    The following function from `D03_Gamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [1.2, 3.5, 8.4], b = [4, 3, 2], tlim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma/fpm_dist_gamma_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).m_x(t)))
            fpm:  1.50549834297529
            mpm:  1.5054983429752859370993801770508483000619846007939695552769060252066694081891902
            dpm:  1.5054983429752859370993801770508483000619846007939695552769060252066694081891902
            gpm:  1.505498342975285937099380177050848300061984600793969555276906025206669408189190187
            apm: [1.5054983429752859370993801770508483000619846007939695552769060252066694081891902 +/- 2.81e-80]




|newpage|

.. method:: dist_gamma.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following a gamma  distribution:

    .. math:: K_X(t) = \log \left(M_X(t) \right) = -a \cdot \log(1 - t \cdot b).


    The following function from `D03_Gamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [1.2, 3.5, 8.4], b = [4, 3, 2], tlim = [-2, 0.24])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D03_Gamma/fpm_dist_gamma_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_gamma(a, b).k_x(t)))
            fpm:  0.40912396829161
            mpm:  0.409123968291610310627036267509241597586685172101732773712244028205361816464339967354364614
            dpm:  0.409123968291610310627036267509241597586685172101732773712244028205361816464339967354364615
            gpm:  0.40912396829161031062703626750924159758668517210173277371224402820536181646433996735436461353
            apm: [0.40912396829161031062703626750924159758668517210173277371224402820536181646433996735436461 +/- 4.29e-90]








|newpage|

.. method:: dist_gamma.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an exponential distribution. The rth moments only exists for `n_2 > 2r`.

    .. math:: \mu'_{X}(r) = b^r \frac{\Gamma(a + r)}{\Gamma(a)}.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_gamma(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 3.51
            mpm, mu[1]: 3.51
            dpm, mu[1]: 3.510000000000000000000000000000000000000000000000000000000000000000001
            gpm, mu[1]: 3.50999999999999999999999999999999999999999999999999999999999999999999997
            apm, mu[1]: [3.510000000000000000000000000000000000000000000000000000000000000000000 +/- 4.59e-70]

            fpm, mu[2]: 21.7971
            mpm, mu[2]: 21.7971
            dpm, mu[2]: 21.79710000000000000000000000000000000000000000000000000000000000000000
            gpm, mu[2]: 21.79709999999999999999999999999999999999999999999999999999999999999999959
            apm, mu[2]: [21.79710000000000000000000000000000000000000000000000000000000000000000 +/- 4.22e-69]

            fpm, mu[3]: 194.21216099999998
            mpm, mu[3]: 194.212161
            dpm, mu[3]: 194.2121610000000000000000000000000000000000000000000000000000000000000
            gpm, mu[3]: 194.2121610000000000000000000000000000000000000000000000000000000000000078
            apm, mu[3]: [194.2121610000000000000000000000000000000000000000000000000000000000000 +/- 6.89e-68]

            fpm, mu[4]: 2254.80318921
            mpm, mu[4]: 2254.80318921
            dpm, mu[4]: 2254.803189210000000000000000000000000000000000000000000000000000000000
            gpm, mu[4]: 2254.803189210000000000000000000000000000000000000000000000000000000000122
            apm, mu[4]: [2254.803189210000000000000000000000000000000000000000000000000000000000 +/- 9.26e-67]



|newpage|

.. method:: dist_gamma.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following an exponential distribution. The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_gamma(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 3.51
            mpm, kappa[1]: 3.51
            dpm, kappa[1]: 3.510000000000000000000000000000000000000000000000000000000000000000001
            gpm, kappa[1]: 3.50999999999999999999999999999999999999999999999999999999999999999999997
            apm, kappa[1]: [3.510000000000000000000000000000000000000000000000000000000000000000000 +/- 4.59e-70]

            fpm, kappa[2]: 9.477000000000002
            mpm, kappa[2]: 9.477
            dpm, kappa[2]: 9.47699999999999999999999999999999999999999999999999999999999999999999
            gpm, kappa[2]: 9.476999999999999999999999999999999999999999999999999999999999999999999827
            apm, kappa[2]: [9.47700000000000000000000000000000000000000000000000000000000000000000 +/- 6.05e-69]

            fpm, kappa[3]: 51.17579999999998
            mpm, kappa[3]: 51.17580000000000000000000000000000000000000000000000000000000000000001
            dpm, kappa[3]: 51.1758000000000000000000000000000000000000000000000000000000000000000
            gpm, kappa[3]: 51.17580000000000000000000000000000000000000000000000000000000000000001214
            apm, kappa[3]: [51.175800000000000000000000000000000000000000000000000000000000000000 +/- 1.22e-67]

            fpm, kappa[4]: 414.52397999999994
            mpm, kappa[4]: 414.52398
            dpm, kappa[4]: 414.523980000000000000000000000000000000000000000000000000000000000000
            gpm, kappa[4]: 414.5239799999999999999999999999999999999999999999999999999999999999999926
            apm, kappa[4]: [414.52398000000000000000000000000000000000000000000000000000000000000 +/- 2.67e-66]











