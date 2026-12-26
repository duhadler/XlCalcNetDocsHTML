

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|


.. _rst_dist_poisson: 

Poisson distribution 
===============================================================================


The Poisson distribution is a discrete (lattice) probability distribution  with mean `mu` and the support interval `(0,+\infty)`.

See also  Wikipedia :cite:p:`WikipediaDis32`, MathWorld :cite:p:`WolframDis32`, BoostMath :cite:p:`BoostDis32`, and :cite:t:`CharfunDis32`, R (Statistical System) :cite:p:`RDis32`.

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson.cs>`__. 






|cr|

.. _Ctx_PoissonPmf:

.. method:: math53.poisson_pmf(mu, x)

    Returns `\text{pmf}(x)`, the value of the probability mass function (:ref:`Pmf <Dist_Pmf>`) of the Poisson distribution:

    .. math:: \text{pmf}(x) = \frac{\mu^k}{k!} e^{-\mu}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; x = 8
        >>> print('math53:', math53.poisson_pmf(mu, x))
        >>> print(' dreal:', dreal.dist_poisson(mu).pmf(x))
        >>> print('   fpm:', fpm.dist_poisson(mu).pmf(x))
            math53: 0.11259903214901998
             dreal: 0.11259903214902005
               fpm: 0.11259903214902



|cr|

.. _Ctx_PoissonCdf:

.. method:: math53.poisson_cdf(mu, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Poisson distribution:

    .. math:: \text{cdf}(x) = e^{-\mu} \sum_{i=0}^k \frac{\mu^i}{i!} = Q(1+k,\mu).

    Here `Q(\cdot)` denotes the upper regularized incomplete gamma function (:ref:`RealGammaQ <rst_mpm_gamma_q>`).


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; x = 8
        >>> print('math53:', math53.poisson_cdf(mu, x))
        >>> print(' dreal:', dreal.dist_poisson(mu).cdf(x))
        >>> print('   fpm:', fpm.dist_poisson(mu).cdf(x))
            math53: 0.3328196787507189
             dreal: 0.3328196787507189
               fpm: 0.3328196787507189



|cr|

.. _Ctx_PoissonQtf:

.. method:: math53.poisson_qtf(mu, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Poisson distribution:

    .. math:: \text{qtf}(q) = \mathrm{gammaq\_inva}(\mu, p) - 1.

    Here `\mathrm{gammaq\_inva}(\cdot)` denotes the inverse (on parameter `a`) of the real upper normalised incomplete gamma function.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; q = 0.9;
        >>> print('math53:', math53.poisson_qtf(mu, q))
        >>> print(' dreal:', dreal.dist_poisson(mu).qtf(q))
        >>> print('   fpm:', fpm.dist_poisson(mu).qtf(q))
            math53: 14.0
             dreal: 14.0
               fpm: 14.0




|cr|



.. py:class:: ctx.dist_poisson(mu)

    Returns an ``dist_poisson`` object, which gives access to the functions described below:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_poisson = mpm.dist_poisson(mu=0.3) # create a Poisson distribution with rate parameter 0.3
        >>> dist_poisson.pmf(k=0) # evaluate the pmf at x=0
            mpf('0.74081822068171788')





|newpage|

.. method:: dist_poisson.pmf(x)

    Returns `\text{pmf}_X(x)`, the probability mass function (pmf) of a random variable `X`, following a Poisson distribution:

    .. math:: \text{pmf}_X(x) = \frac{\lambda_1^k}{k!} e^{-\lambda_1}.

    The following function from `D03_Poisson.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', mu = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson/dreal_dist_poisson_pmf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).pdf(x)))
            fpm:  0.000202280101796561
            mpm:  0.000202280101796560757060648415966671267926193965294593815483560132393566436328300450456311966
            dpm:  0.000202280101796560757060648415966671267926193965294593815483560132393566436328300450456311966
            gpm:  0.00020228010179656075706064841596667126792619396529459381548356013239356643632830045045631196579
            apm: [0.000202280101796560757060648415966671267926193965294593815483560132393566436328300450456311966 +/- 6.49e-94]
          sreal:  0.0002022801
          dreal:  0.000202280101796561
          ereal:  0.00020228010179656075713
          qreal:  0.000202280101796560757060648415966671
          oreal:  0.00020228010179656075706064841596667126792619396529459381548356013239356643
          mreal:  0.000202280101796560757060648415966671267926193965294593815483560132393566436328300450456311977



|newpage|


.. method:: dist_poisson.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a Poisson distribution:


    .. math:: \text{cdf}_X(x) = e^{-\lambda_1} \sum_{i=0}^k \frac{\lambda_1^i}{i!} = Q(1+k,\lambda_1).


    Here `Q(\cdot)` denotes the upper regularized incomplete gamma functions.


    The following function from `D03_Poisson.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', mu = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson/dreal_dist_poisson_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).cdf(x)))
            fpm:  0.00021398701737493
            mpm:  0.000213987017374929667308193909218862097010474749084712935482377014194240142560651642283294467
            dpm:  0.000213987017374929667308193909218862097010474749084712935482377014194240142560651642283294467
            gpm:  0.00021398701737492966730819390921886209701047474908471293548237701419424014256065164228329446701
            apm: [0.000213987017374929667308193909218862097010474749084712935482377014194240142560651642283 +/- 3.87e-88]
          sreal:  0.000213987
          dreal:  0.00021398701737493
          ereal:  0.00021398701737492966738
          qreal:  0.000213987017374929667308193909218862
          oreal:  0.00021398701737492966730819390921886209701047474908471293548237701419424013
          mreal:  0.000213987017374929667308193909218862097010474749084712935482377014194240142560651642283294479






|newpage|

.. method:: dist_poisson.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a Poisson distribution:


    .. math:: \text{sf}_X(x)  = 1 - e^{-\lambda_1} \sum_{i=0}^k \frac{\lambda_1^i}{i!} = P(1+k,\lambda_1).


    Here `P(\cdot)` denotes the lower regularized incomplete gamma functions.


    The following function from `D03_Poisson.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', mu = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson/dreal_dist_poisson_sf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).sf(x)))
            fpm:  0.999786012982625
            mpm:  0.999786012982625070332691806090781137902989525250915287064517622985805759857439348357716706
            dpm:  0.999786012982625070332691806090781137902989525250915287064517622985805759857439348357716706
            gpm:  0.99978601298262507033269180609078113790298952525091528706451762298580575985743934835771670596
            apm: [0.999786012982625070332691806090781137902989525250915287064517622985805759857439348357717 +/- 4.35e-88]
          sreal:  0.999786
          dreal:  0.999786012982625
          ereal:  0.99978601298262507032
          qreal:  0.999786012982625070332691806090781
          oreal:  0.99978601298262507033269180609078113790298952525091528706451762298580576
          mreal:  0.999786012982625070332691806090781137902989525250915287064517622985805759857439348357716705




|newpage|

.. method:: dist_poisson.hf(x)

    Returns `\text{hazard}(x)`, the value of the hazard function (:ref:`Hf <Dist_Hf>`) of the Poisson distribution. 


    The following function from `D03_Poisson.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', mu = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson/dreal_dist_poisson_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).hf(x)))
            fpm:  0.000202323396376697
            mpm:  0.000202323396376696572012099589536503418200181277774304986039637131321522294812485171203580564
            dpm:  0.000202323396376696572012099589536503418200181277774304986039637131321522294812485171203580564
            gpm:  0.00020232339637669657201209958953650341820018127777430498603963713132152229481248517120358056348
            apm: [0.0002023233963766965720120995895365034182001812777743049860396371313215222948124851712035806 +/- 6.44e-92]
          sreal:  0.0002023234
          dreal:  0.000202323396376697
          ereal:  0.00020232339637669657209
          qreal:  0.000202323396376696572012099589536503
          oreal:  0.00020232339637669657201209958953650341820018127777430498603963713132152229
          mreal:  0.000202323396376696572012099589536503418200181277774304986039637131321522294812485171203580575



|newpage|

.. method:: dist_poisson.chf(x)

    Returns `\text{chf}(x)`, the value of the cumulative hazard function (:ref:`Chf <Dist_Chf>`) of the Poisson distribution. 


    The following function from `D03_Poisson.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', mu = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson/dreal_dist_poisson_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).chf(x)))
            fpm:  0.000214009915863476
            mpm:  0.000214009915863443274571606695181411347014023798661382069423464141054736181470089063398482325
            dpm:  0.000214009915863443274571606695181411347014023798661382069423464141054736181470089063398484274
            gpm:  0.00021400991586344327457160669518141134701402379866138206942346414105473618147008906339848207987
            apm: [0.000214009915863443274571606695181411347014023798661382069423464141054736181470089063398 +/- 6.23e-88]
          sreal:  0.0002140036
          dreal:  0.000214009915863475
          ereal:  0.0002140099158634432912
          qreal:  0.000214009915863443274571606695181457
          oreal:  0.00021400991586344327457160669518141134701402379866138206942346414105473687
          mreal:  0.000214009915863443274571606695181411347014023798661382069423464141054736181470089063398482566






|newpage|

.. method:: dist_poisson.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a Poisson distribution. 

    .. math:: \text{qtf}_X(q) = \mathrm{gamma_q\_inva}(\lambda_1, p) - 1.

    Here `\mathrm{gamma_q\_inva}(\cdot)` denotes the inverse (on parameter `a`) of the real normalised incomplete gamma function.


    The following function from `D03_Poisson.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', mu = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson/dreal_dist_poisson_qtf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).qtf(q)))
            fpm:  14
            mpm:  14.0
            dpm:  14
            gpm:  14.0
            apm:  14.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  14
          dreal:  14
          ereal:  14
          qreal:  14
          oreal:  14
          mreal:  14




|newpage|

.. method:: dist_poisson.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a Poisson distribution:


    .. math:: \text{isf}_X(q) = \mathrm{gamma_p\_inva}(\lambda_1, q) - 1.


    Here `\mathrm{gamma_p\_inva}(\cdot)` denotes the inverse (on parameter `a`) of the real normalised complementary incomplete gamma function.


    The following function from `D03_Poisson.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', mu = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson/dreal_dist_poisson_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).isf(q)))
            fpm:  5
            mpm:  5.0
            dpm:  5
            gpm:  5.0
            apm:  5.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  5
          dreal:  5
          ereal:  5
          qreal:  5
          oreal:  5
          mreal:  5




|newpage|

.. method:: dist_poisson.mode()

    Returns the :ref:`mode <Dist_Mode>` of the Bernoulli distribution, which is `0` if `(p < 0.5)` else `1`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).mode()))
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

.. method:: dist_poisson.median()

    Returns the :ref:`median <Dist_Median>`  of the Bernoulli distribution. Calculated as `\displaystyle tbd`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).median()))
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

.. method:: dist_poisson.mean()

    Returns the  :ref:`mean <Dist_Mean>` (expected value) of the Bernoulli distribution, which is `p`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).mean()))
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

.. method:: dist_poisson.variance()

    Returns the :ref:`variance <Dist_Variance>` of the Bernoulli distribution. Calculated as `\displaystyle p (1-p)`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).variance()))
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

.. method:: dist_poisson.stdev()

    Returns the :ref:`standard deviation <Dist_Stdev>` of the Bernoulli distribution. Calculated as `\displaystyle \sqrt{p (1-p)}`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).stdev()))
            fpm:  3.16227766016838
            mpm:  3.16227766016837933199889354443271853371955513932521682685750485279259443863923822134424811
            dpm:  3.16227766016837933199889354443271853371955513932521682685750485279259443863923822134424811
            gpm:  3.1622776601683793319988935444327185337195551393252168268575048527925944386392382213442481085
            apm: [3.16227766016837933199889354443271853371955513932521682685750485279259443863923822134424811 +/- 2.44e-90]
          sreal:  3.162278
          dreal:  3.16227766016838
          ereal:  3.162277660168379332
          qreal:  3.16227766016837933199889354443272
          oreal:  3.1622776601683793319988935444327185337195551393252168268575048527925944
          mreal:  3.16227766016837933199889354443271853371955513932521682685750485279259443863923822134424811




|cr|

.. method:: dist_poisson.skewness()

    Returns the :ref:`skewness <Dist_Skewness>` of the Bernoulli distribution. Calculated as `\displaystyle (1-2p)/\sqrt{p(1-p)}`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).skewness()))
            fpm:  0.316227766016838
            mpm:  0.316227766016837933199889354443271853371955513932521682685750485279259443863923822134424811
            dpm:  0.316227766016837933199889354443271853371955513932521682685750485279259443863923822134424811
            gpm:  0.31622776601683793319988935444327185337195551393252168268575048527925944386392382213442481082
            apm: [0.316227766016837933199889354443271853371955513932521682685750485279259443863923822134424811 +/- 2.84e-91]
          sreal:  0.3162278
          dreal:  0.316227766016838
          ereal:  0.31622776601683793321
          qreal:  0.316227766016837933199889354443272
          oreal:  0.31622776601683793319988935444327185337195551393252168268575048527925944
          mreal:  0.316227766016837933199889354443271853371955513932521682685750485279259443863923822134424811




|cr|

.. method:: dist_poisson.kurtosis()

    Returns the 'proper' :ref:`kurtosis <Dist_Kurtosis>` (normalized fourth moment) of the Bernoulli distribution. Calculated as `\displaystyle 3+(1-6p(1-p))/(p(1-p))`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).kurtosis()))
            fpm:  3.1
            mpm:  3.1
            dpm:  3.1
            gpm:  3.1000000000000000000000000000000000000000000000000000000000000000000000000000000000000000002
            apm: [3.10000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 8.01e-91]
          sreal:  3.1
          dreal:  3.1
          ereal:  3.0999999999999999999
          qreal:  3.1
          oreal:  3.1
          mreal:  3.1




|cr|

.. method:: dist_poisson.kurtosis_excess()

    Returns the :ref:`kurtosis excess <Dist_KurtosisExcess>` of the Bernoulli distribution. Calculated as `\displaystyle (1-6p(1-p))/(p(1-p))`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).kurtosis_excess()))
            fpm:  0.1
            mpm:  0.1
            dpm:  0.1
            gpm:  0.099999999999999999999999999999999999999999999999999999999999999999999999999999999999999999997
            apm: [0.100000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.85e-92]
          sreal:  0.1
          dreal:  0.1
          ereal:  0.1
          qreal:  0.1
          oreal:  0.1
          mreal:  0.1




|cr|

.. method:: dist_poisson.support_lower_endpoint()

    Returns the :ref:`support <Dist_Support_Lower_Endpoint>` of the Bernoulli distribution as a tuple (left, right).

    .. math:: \text{SupportLowerEndpoint}_X = 0



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).support_lower_endpoint()))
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

.. method:: dist_poisson.support_upper_endpoint()

    Returns the :ref:`support <Dist_Support_Upper_Endpoint>` of the Bernoulli distribution as a tuple (left, right).

    .. math:: \text{SupportUpperEndpoint}_X = \text{ctx.maxvalue()}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).support_upper_endpoint()))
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

.. method:: dist_poisson.range_lower_endpoint()

    Returns the valid :ref:`range <Dist_Range_Lower_Endpoint>` of the Bernoulli distribution as a tuple (left, right).

    .. math:: \text{RangeLowerEndpoint}_X = 0


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).range_lower_endpoint()))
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

.. method:: dist_poisson.range_upper_endpoint()

    Returns the valid :ref:`range <Dist_Range_Upper_Endpoint>` of the Bernoulli distribution as a tuple (left, right).

    .. math:: \text{RangeUpperEndpoint}_X =  \text{ctx.maxvalue()}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).range_upper_endpoint()))
            fpm:  1.79769313486232E+308
            mpm:  2.09857871646738769240435811688383907063809796547335262778664622571024044777576820818355304e+323228496
            dpm:  9E+999999999999999999
            gpm:  2.09857871646738769240435811688383907063809796547335262778664622571024044777576820818355304e+323228496
            apm: [2.09857871646738769240435811688383907063809796547335262778664622571024044777576820818355304e+323228496 +/- 4.76e+323228405]
          sreal:  3.402823E+38
          dreal:  1.79769313486232E+308
          ereal:  1.189731495357231765e+4932
          qreal:  1.18973149535723176508575932662801e+4932
          oreal:  1.6113257174857604736195721184520050106440238745496695174763712504960718e+78913
          mreal:  1.04928935823369384620217905844191953531904898273667631389332311285512022388788410409177652E+323228496








|newpage|

.. method:: dist_poisson.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a Poisson distribution:

    .. math::  C_X(t) = \exp( \lambda(e^{it} -1)).

    The following function from `D03_Poisson.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', mu = [120], tlim = [-0.25, 0.25])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson/fpm_dist_poisson_c_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; t = 0.9; gui.setdps(40)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_poisson(mu).c_x(t)))
            fpm:  (3.815272550742, 184.174773499813)
            mpm:  (3.81527255074201069698598970391998273941, 184.1747734998132071951831663498632574997)
            dpm:  (3.815272550742010696985989703919982739506, 184.1747734998132071951831663498632574997)
            gpm:  (3.81527255074201069698598970391998273940959, 184.174773499813207195183166349863257499696)
            apm: ([3.815272550742010696985989703919982739 +/- 4.96e-37], [184.174773499813207195183166349863257500 +/- 4.04e-37])




|newpage|

.. method:: dist_poisson.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a Poisson distribution:

    .. math:: M_X(t) =  \exp( \lambda(e^{t} -1)).

    .. math::  L_X(t) = \exp( \lambda(e^{-t} -1)).

    The following function from `D03_Poisson.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', mu = [3, 5, 7], tlim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson/fpm_dist_poisson_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; t = -0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).m_x(t)))
            fpm:  17685856893.7713
            mpm:  17685856893.7712967980099258526178288886244761961852020898480789678637853103799797738845431
            dpm:  17685856893.7712967980099258526178288886244761961852020898480789678637853103799797738845439
            gpm:  17685856893.771296798009925852617828888624476196185202089848078967863785310379979773884543143
            apm: [17685856893.771296798009925852617828888624476196185202089848078967863785310379979773884543 +/- 2.18e-79]





|newpage|

.. method:: dist_poisson.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following a Poisson distribution:

    .. math:: K_X(t) = \lambda(e^t -1).


    The following function from `D03_Poisson.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', mu = [3, 5, 7], klim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D03_Poisson/fpm_dist_poisson_k_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; t = -0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_poisson(mu).k_x(t)))
            fpm:  3.06569659740599
            mpm:  3.06569659740599111883454239645625987833703376170378167746288648409432717770362749358722238
            dpm:  3.06569659740599111883454239645625987833703376170378167746288648409432717770362749358722238
            gpm:  3.0656965974059911188345423964562598783370337617037816774628864840943271777036274935872223826
            apm: [3.06569659740599111883454239645625987833703376170378167746288648409432717770362749358722238 +/- 4.90e-90]








|newpage|

.. method:: dist_poisson.moments(k)

    Returns the first `j` moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, 
    following a Poisson distribution (Wikipedia). The moments are calculated from the cumulants.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mraw = ctx.dist_poisson(mu).moments(k)
        ...         print(ctx.fmtname + ', mraw['+ str(i) + ']:', mraw[i])
        ...     print()
            fpm, mraw[1]: 10.0
            mpm, mraw[1]: 10.0
            dpm, mraw[1]: 10
            gpm, mraw[1]: 10.0
            apm, mraw[1]: 10.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mraw[2]: 110.0
            mpm, mraw[2]: 110.0
            dpm, mraw[2]: 110.0
            gpm, mraw[2]: 110.0
            apm, mraw[2]: 110.000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mraw[3]: 1310.0
            mpm, mraw[3]: 1310.0
            dpm, mraw[3]: 1310.00
            gpm, mraw[3]: 1310.0
            apm, mraw[3]: 1310.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mraw[4]: 16710.0
            mpm, mraw[4]: 16710.0
            dpm, mraw[4]: 16710.000
            gpm, mraw[4]: 16710.0
            apm, mraw[4]: 16710.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000



|newpage|

.. method:: dist_poisson.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, 
    following a Poisson distribution:

    .. math::  \kappa_r = \lambda, \quad  r = 1, 2, ...


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> mu = 10; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_poisson(mu).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 10.0
            mpm, kappa[1]: 10.0
            dpm, kappa[1]: 10
            gpm, kappa[1]: 10.0
            apm, kappa[1]: 10.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[2]: 10.0
            mpm, kappa[2]: 10.0
            dpm, kappa[2]: 10
            gpm, kappa[2]: 10.0
            apm, kappa[2]: 10.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[3]: 10.0
            mpm, kappa[3]: 10.0
            dpm, kappa[3]: 10
            gpm, kappa[3]: 10.0
            apm, kappa[3]: 10.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[4]: 10.0
            mpm, kappa[4]: 10.0
            dpm, kappa[4]: 10
            gpm, kappa[4]: 10.0
            apm, kappa[4]: 10.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000








**Approximations**


.. method:: ctx.poisson_ecf(x, f, rho, omega)

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Edgeworth approximation to the pdf, cdf and sf.



.. method:: ctx.poisson_ecf_inv(x, f, rho, omega)

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Cornish-Fisher approximation to the qtf and isf.





.. method:: ctx.poisson_spa(x, mu, results='c')

    where ``ctx`` is ``fpm``, ``mpm``, ``ipm``, ``dec``, ``gmp`` or ``apm``.

    Calculates the Luggannini-Rice saddlepoint approximation of the pdf, cdf and sf.



    The solution `\hat{s}(x)` of the saddlepoint equation `K_X^{(1)}(\hat{s}(x))=x`, of a random variable `X`, following a Poisson distribution is given by:

    .. math:: \hat{s}(x)= \log ( k / \lambda).



.. method:: ctx.poisson_spa_inv(x, mu, results='qtf')

    where ``ctx`` is ``fpm``, ``mpm``, ``ipm``, ``dec``, ``gmp`` or ``apm``.

    Calculates the inverse Jensen saddlepoint approximation of the qtf and isf.




