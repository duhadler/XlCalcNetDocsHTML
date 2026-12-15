

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_invchisquared: 

Inverse chisquared distribution 
===============================================================================


The inverse chisquared distribution is a continuous probability distribution with shape `a > 0`, scale `b > 0`, and the support interval `(0,+\infty)`.  In some sources (including Wikipedia) `a` is called `\nu`, and `b` is called `\tau^2`. The inverse chisquared distribution is a special case of the inverse inverse chisquared distribution with shape `\alpha = \frac{\nu}{2}` and scale `\beta = \frac{\nu \tau^2}{2}`.

See also Wikipedia :cite:p:`WikipediaDis46`, MathWorld :cite:p:`WolframDis46`, BoostMath :cite:p:`BoostDis46`.

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2.cs>`__. 





|cr|

.. _Ctx_InvchisquaredPdf:

.. method:: math53.inverse_chi2_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the inverse chis-quared distribution:

    .. math:: \text{pdf}(x) = \left(\frac{b}{x}\right)^a \frac{e^{-\frac{b}{x}}}{x\Gamma(a)}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 4.6;
        >>> print('math53:', math53.inverse_chi2_pdf(a, b, x))
        >>> print(' dreal:', dreal.dist_inverse_chi2(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_inverse_chi2(a, b).pdf(x))
            math53: 0.05729957509003697
             dreal: 0.05729957509003697
               fpm: 0.057299575090037



|cr|

.. _Ctx_InvchisquaredCdf:

.. method:: math53.inverse_chi2_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the inverse chis-quared distribution:

    .. math:: \text{cdf}(x) = Q \left(a, -\frac{b}{x} \right).

    Here `Q(\cdot)` denotes the upper regularized incomplete gamma function (:ref:`RealGammaQ <rst_mpm_gamma_q>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 4.6;;
        >>> print('math53:', math53.inverse_chi2_cdf(a, b, x))
        >>> print(' dreal:', dreal.dist_inverse_chi2(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_inverse_chi2(a, b).cdf(x))
            math53: 0.48569820630551097
             dreal: 0.48569820630551097
               fpm: 0.48569820630551463



|cr|

.. _Ctx_InvchisquaredQtf:

.. method:: math53.inverse_chi2_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the inverse chis-quared distribution:

    .. math:: \text{qtf}(q) =   \frac{b}{Q^{-1}(a, q)}.

    Here `Q^{-1}(\cdot)` denotes the inverse of the upper regularized incomplete gamma function (:ref:`RealGammaQInv <rst_mpm_real_gamma_q_inv>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; q = 0.9;
        >>> print('math53:', math53.inverse_chi2_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_inverse_chi2(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_inverse_chi2(a, b).qtf(q))
            math53: 70.22454633350469
             dreal: 70.22454633350469
               fpm: 70.22454633350517




|cr|


.. py:class:: ctx.dist_inverse_chi2(a, b)

    Returns an instance of the ``dist_inverse_chi2`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_inverse_chi2 = mpm.dist_inverse_chi2(a=1.3, b=2.7) # create an inverse chi-squared distribution with shape parameter 1.3 and scale parameter 2.7
        >>> dist_inverse_chi2.pdf(x=4.6) # evaluate the pdf at x=4.6
            mpf('0.057299575090036955')



|newpage|

.. method:: dist_inverse_chi2.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{pdf}_X(x) = \left(\frac{b}{x}\right)^a \frac{e^{-\frac{b}{x}}}{x\Gamma(a)}  .

    The following function from `D04_InverseChi2.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [1, 6, 12], b = [4, 3, 2],  xlim = [0, 15])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2/dreal_dist_inverse_chi2_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 4.6;; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).pdf(x)))
            fpm:  0.0572995750900369
            mpm:  0.057299575090036927091170845753865175445769294071940985227072772974713031858711662
            dpm:  0.057299575090036927091170845753865175445769294071940985227072772974713031858711663
            gpm:  0.05729957509003692709117084575386517544576929407194098522707277297471303185871166183
            apm: [0.05729957509003692709117084575386517544576929407194098522707277297471303185871166 +/- 3.79e-81]
          sreal:  0.05729957
          dreal:  0.057299575090037
          ereal:  0.057299575090036927073
          qreal:  0.0572995750900369270911708457538651
          oreal:  0.057299575090036927091170845753865175445769294071940985227072772974713029
          mreal:  0.057299575090036927091170845753865175445769294071940985227072772974713031858711716



|newpage|


.. method:: dist_inverse_chi2.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{cdf}_X(x) = Q \left(a, -\frac{b}{x} \right).

    where  `Q(\cdot)` and  `Q^{-1}(\cdot)` denote the regularized gamma function and its functional inverse.


    The following function from `D04_InverseChi2.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [1, 6, 12], b = [4, 3, 2],  xlim = [0, 15])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2/dreal_dist_inverse_chi2_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 4.6;; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).cdf(x)))
            fpm:  0.485698206305515
            mpm:  0.48569820630551132548322707726432506971463745821613581855109486841527098152169311
            dpm:  0.48569820630551132548322707726432506971463745821613581855109486841527098152169312
            gpm:  0.4856982063055113254832270772643250697146374582161358185510948684152709815216931098
            apm: [0.485698206305511325483227077264325069714637458216135818551094868415270981521693 +/- 2.88e-79]
          sreal:  0.4856982
          dreal:  0.485698206305511
          ereal:  0.48569820630551132569
          qreal:  0.485698206305511325483227077264326
          oreal:  0.48569820630551132548322707726432506971463745821613581855109486841527101
          mreal:  0.48569820630551132548322707726432506971463745821613581855109486841527098152169262




|newpage|

.. method:: dist_inverse_chi2.sf(x)

    Returns `\text{sf}_X(x)`, the survival function function (sf) of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{sf}_X(x)  = P \left(a, -\frac{b}{x} \right).


    The following function from `D04_InverseChi2.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [1, 6, 12], b = [4, 3, 2],  xlim = [0, 15])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2/dreal_dist_inverse_chi2_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 4.6;; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).sf(x)))
            fpm:  0.514301793694485
            mpm:  0.51430179369448867451677292273567493028536254178386418144890513158472901847830689
            dpm:  0.51430179369448867451677292273567493028536254178386418144890513158472901847830688
            gpm:  0.5143017936944886745167729227356749302853625417838641814489051315847290184783068897
            apm: [0.514301793694488674516772922735674930285362541783864181448905131584729018478307 +/- 3.37e-79]
          sreal:  0.5143018
          dreal:  0.514301793694489
          ereal:  0.51430179369448867434
          qreal:  0.514301793694488674516772922735674
          oreal:  0.51430179369448867451677292273567493028536254178386418144890513158472899
          mreal:  0.51430179369448867451677292273567493028536254178386418144890513158472901847830737





|newpage|

.. method:: dist_inverse_chi2.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D04_InverseChi2.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [1, 6, 12], b = [4, 3, 2],  xlim = [0, 15])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2/dreal_dist_inverse_chi2_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 4.6;; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).hf(x)))
            fpm:  0.111412357087899
            mpm:  0.11141235708789820783768301687509855538740517103050303454832511634742125515241577
            dpm:  0.11141235708789820783768301687509855538740517103050303454832511634742125515241577
            gpm:  0.1114123570878982078376830168750985553874051710305030345483251163474212551524157667
            apm: [0.1114123570878982078376830168750985553874051710305030345483251163474212551524158 +/- 8.39e-80]
          sreal:  0.1114124
          dreal:  0.111412357087898
          ereal:  0.11141235708789820784
          qreal:  0.111412357087898207837683016875099
          oreal:  0.11141235708789820783768301687509855538740517103050303454832511634742126
          mreal:  0.11141235708789820783768301687509855538740517103050303454832511634742125515241577




|newpage|

.. method:: dist_inverse_chi2.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D04_InverseChiSquared.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChiSquared.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [1, 6, 12], b = [4, 3, 2],  xlim = [0, 15])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2/dreal_dist_inverse_chi2_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; x = 4.6;; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).chf(x)))
            fpm:  0.66494503856495
            mpm:  0.66494503856494376704551887382034608648296934057144026111980977479918456343290524
            dpm:  0.66494503856494376704551887382034608648296934057144026111980977479918456343290526
            gpm:  0.6649450385649437670455188738203460864829693405714402611198097747991845634329052361
            apm: [0.664945038564943767045518873820346086482969340571440261119809774799184563432905 +/- 6.78e-79]
          sreal:  0.6649451
          dreal:  0.664945038564943
          ereal:  0.66494503856494376737
          qreal:  0.664945038564943767045518873820348
          oreal:  0.66494503856494376704551887382034608648296934057144026111980977479918463
          mreal:  0.6649450385649437670455188738203460864829693405714402611198097747991845634329043












|newpage|

.. method:: dist_inverse_chi2.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function function (qtf) of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{qtf}_X(q) =   \frac{b}{Q^{-1}(a, q)}.

    where  `Q(\cdot)` and  `Q^{-1}(\cdot)` denote the regularized gamma function and its functional inverse.


    The following function from `D04_InverseChi2.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2.py>`__ produces a plot of the quantile function:


    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [1, 6, 12], b = [4, 3, 2],  xlim = [0, 1],  ylim = [0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2/dreal_dist_inverse_chi2_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).qtf(q)))
            fpm:  70.2245463335052
            mpm:  70.224546333505165159820891001242623251720417781117036978573548824665446231694123
            dpm:  70.224546333505165159820891001242623251720417781117036978573548824665446231694123
            gpm:  70.22454633350516515982089100124262325172041778111703697857354882466544623169412325
            apm: [70.224546333505165159820891001242623251720417781117036978573548824665446231694123 +/- 6.94e-79]
          sreal:  70.2245
          dreal:  70.2245463335049
          ereal:  70.22454633350516514
          qreal:  70.224546333505165159820891001242
          oreal:  70.224546333505165159820891001242623251720417781117036978573548824665445
          mreal:  70.224546333505165159820891001242623251720417781117036978573548824665446231694208







|newpage|

.. method:: dist_inverse_chi2.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function function (isf) of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{isf}_X(q) =   \frac{b}{P^{-1}(a, q)}.


    The following function from `D04_InverseChi2.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [1, 6, 12], b = [4, 3, 2],  xlim = [0, 1],  ylim = [0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2/dreal_dist_inverse_chi2_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).isf(q)))
            fpm:  1.0572187718843
            mpm:  1.0572187718843029303553460555936769778515130192147061735529804564943453515709409
            dpm:  1.0572187718843029303553460555936769778515130192147061735529804564943453515709409
            gpm:  1.05721877188430293035534605559367697785151301921470617355298045649434535157094087
            apm: [1.0572187718843029303553460555936769778515130192147061735529804564943453515709409 +/- 4.07e-80]
          sreal:  1.057219
          dreal:  1.0572187718843
          ereal:  1.0572187718843029307
          qreal:  1.05721877188430293035534605559368
          oreal:  1.0572187718843029303553460555936769778515130192147061735529804564943454
          mreal:  1.0572187718843029303553460555936769778515130192147061735529804564943453515709406





|newpage|

.. method:: dist_inverse_chi2.mode()

    Returns the mode of a random variable `X`, following an inverse chisquared distribution. 

    .. math:: \text{mode}_X = \frac{1}{a + 2}.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).mode()))
            fpm:  1.06363636363636
            mpm:  1.0636363636363636363636363636363636363636363636363636363636363636363636363636364
            dpm:  1.0636363636363636363636363636363636363636363636363636363636363636363636363636364
            gpm:  1.063636363636363636363636363636363636363636363636363636363636363636363636363636365
            apm: [1.0636363636363636363636363636363636363636363636363636363636363636363636363636364 +/- 4.66e-80]
          sreal:  1.063636
          dreal:  1.06363636363636
          ereal:  1.0636363636363636364
          qreal:  1.06363636363636363636363636363636
          oreal:  1.0636363636363636363636363636363636363636363636363636363636363636363636
          mreal:  1.0636363636363636363636363636363636363636363636363636363636363636363636363636364



|cr|

.. method:: dist_inverse_chi2.median()

    Returns the median of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).median()))
            fpm:  4.85848119544411
            mpm:  4.8584811954441135319164072553599463758055281262545534041498855012574360890190326
            dpm:  4.8584811954441135319164072553599463758055281262545534041498855012574360890190326
            gpm:  4.858481195444113531916407255359946375805528126254553404149885501257436089019032578
            apm: [4.8584811954441135319164072553599463758055281262545534041498855012574360890190326 +/- 7.54e-80]
          sreal:  4.858481
          dreal:  4.85848119544412
          ereal:  4.8584811954441135301
          qreal:  4.85848119544411353191640725535993
          oreal:  4.8584811954441135319164072553599463758055281262545534041498855012574357
          mreal:  4.8584811954441135319164072553599463758055281262545534041498855012574360890190415



|cr|

.. method:: dist_inverse_chi2.mean()

    Returns the mean of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{mean}_X = \frac{a b}{a - 2} \text{ for } a > 2, \text{ undefined otherwise}.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).mean()))
            fpm:  3.35060240963855
            mpm:  3.3506024096385542168674698795180722891566265060240963855421686746987951807228916
            dpm:  3.3506024096385542168674698795180722891566265060240963855421686746987951807228915
            gpm:  3.350602409638554216867469879518072289156626506024096385542168674698795180722891567
            apm: [3.350602409638554216867469879518072289156626506024096385542168674698795180722892 +/- 5.66e-79]
          sreal:  3.350602
          dreal:  3.35060240963855
          ereal:  3.3506024096385542169
          qreal:  3.35060240963855421686746987951807
          oreal:  3.3506024096385542168674698795180722891566265060240963855421686746987952
          mreal:  3.3506024096385542168674698795180722891566265060240963855421686746987951807228915



|cr|

.. method:: dist_inverse_chi2.variance()

    Returns the variance of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{variance}_X = \frac{2 a^2 b^2}{(a - 2)^2 (a - 4)} \text{ for } a > 4, \text{ undefined otherwise}.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).variance()))
            fpm:  3.56397984364308
            mpm:  3.5639798436430748812807166704684486655745183833440474462393463699894241337121291
            dpm:  3.563979843643074881280716670468448665574518383344047446239346369989424133712130
            gpm:  3.56397984364307488128071667046844866557451838334404744623934636998942413371212908
            apm: [3.56397984364307488128071667046844866557451838334404744623934636998942413371213 +/- 2.33e-78]
          sreal:  3.56398
          dreal:  3.56397984364307
          ereal:  3.5639798436430748813
          qreal:  3.56397984364307488128071667046845
          oreal:  3.5639798436430748812807166704684486655745183833440474462393463699894241
          mreal:  3.5639798436430748812807166704684486655745183833440474462393463699894241337121291



|cr|

.. method:: dist_inverse_chi2.stdev()

    Returns the standard deviation of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{stdev}_X = \sqrt{\frac{2}{(a - 2)^2 (a - 4)}} \text{ for } a > 4, \text{ undefined otherwise}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).stdev()))
            fpm:  1.8878505882731
            mpm:  1.8878505882730960659070269625740512922138277593619116968363167412376579757628022
            dpm:  1.8878505882730960659070269625740512922138277593619116968363167412376579757628024
            gpm:  1.887850588273096065907026962574051292213827759361911696836316741237657975762802195
            apm: [1.887850588273096065907026962574051292213827759361911696836316741237657975762802 +/- 5.76e-79]
          sreal:  1.887851
          dreal:  1.8878505882731
          ereal:  1.887850588273096066
          qreal:  1.88785058827309606590702696257405
          oreal:  1.887850588273096065907026962574051292213827759361911696836316741237658
          mreal:  1.8878505882730960659070269625740512922138277593619116968363167412376579757628022



|cr|

.. method:: dist_inverse_chi2.skewness()

    Returns the skewness of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{skewness}_X = \frac{4}{a - 6} \sqrt{2(a - 4)} \text{ for } a > 6, \text{ undefined otherwise}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).skewness()))
            fpm:  3.3019980184742
            mpm:  3.3019980184742043028282762557553211433016751055596318081189133037076218376403645
            dpm:  3.3019980184742043028282762557553211433016751055596318081189133037076218376403621
            gpm:  3.301998018474204302828276255755321143301675105559631808118913303707621837640364451
            apm: [3.30199801847420430282827625575532114330167510555963180811891330370762183764036 +/- 9.12e-78]
          sreal:  3.301998
          dreal:  3.3019980184742
          ereal:  3.3019980184742043028
          qreal:  3.30199801847420430282827625575532
          oreal:  3.3019980184742043028282762557553211433016751055596318081189133037076218
          mreal:  3.3019980184742043028282762557553211433016751055596318081189133037076218376403645


|cr|

.. method:: dist_inverse_chi2.kurtosis()

    Returns the kurtosis of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{kurtosis}_X = 3 + \frac{12(5a - 22)}{(a - 6)(a - 8)} \text{ for } a > 8, \text{ undefined otherwise}    

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).kurtosis()))
            fpm:  38.793731041456
            mpm:  38.793731041456016177957532861476238624873609706774519716885743174924165824064712
            dpm:  38.793731041456016177957532861476238624873609706774519716885743174924165824064700
            gpm:  38.79373104145601617795753286147623862487360970677451971688574317492416582406471155
            apm: [38.7937310414560161779575328614762386248736097067745197168857431749241658240647 +/- 6.66e-77]
          sreal:  38.79373
          dreal:  38.793731041456
          ereal:  38.793731041456016174
          qreal:  38.7937310414560161779575328614762
          oreal:  38.793731041456016177957532861476238624873609706774519716885743174924165
          mreal:  38.793731041456016177957532861476238624873609706774519716885743174924165824064712


|cr|

.. method:: dist_inverse_chi2.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{KurtosisExcess}_X =  \frac{12(5a - 22)}{(a - 6)(a - 8)} \text{ for } a > 8, \text{ undefined otherwise}    

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).kurtosis_excess()))
            fpm:  35.793731041456
            mpm:  35.793731041456016177957532861476238624873609706774519716885743174924165824064712
            dpm:  35.793731041456016177957532861476238624873609706774519716885743174924165824064700
            gpm:  35.79373104145601617795753286147623862487360970677451971688574317492416582406471155
            apm: [35.7937310414560161779575328614762386248736097067745197168857431749241658240647 +/- 6.66e-77]
          sreal:  35.79373
          dreal:  35.793731041456
          ereal:  35.793731041456016174
          qreal:  35.7937310414560161779575328614762
          oreal:  35.793731041456016177957532861476238624873609706774519716885743174924165
          mreal:  35.793731041456016177957532861476238624873609706774519716885743174924165824064712


|cr|

.. method:: dist_inverse_chi2.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{SupportLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).support_lower_endpoint()))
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

.. method:: dist_inverse_chi2.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).support_upper_endpoint()))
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

.. method:: dist_inverse_chi2.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).range_lower_endpoint()))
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

.. method:: dist_inverse_chi2.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an inverse chisquared distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 1.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_chi2(a, b).range_upper_endpoint()))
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

.. method:: dist_inverse_chi2.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an inverse chisquared distribution:

    .. math:: C_X(t) = \frac{2}{\Gamma(a/2)} \left( \frac{-it \cdot ab}{2} \right)^{a/4} K_{a/2}(\sqrt{-2 it \cdot ab}),

    where `K_n(\cdot)` denotes the modified Bessel function of the second kind.


    The following function from `D04_InverseChi2.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [15.0], b = [3.0], tlim = [-4, 4])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D04_InverseChi2/fpm_dist_inverse_chi2_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_inverse_chi2(a, b).c_x(t)))
            fpm:  (-0.422592657336354, 0.320872128659524)
            mpm:  (-0.422592657336345767886823295119, 0.320872128659503093186500322513)
            dpm:  (-0.422592657336345767886823295117, 0.320872128659503093186500322508)
            gpm:  (-0.422592657336345767886823295119072, 0.320872128659503093186500322512885)
            apm: ([-0.422592657336345767886823 +/- 4.66e-25], [0.320872128659503093186500 +/- 4.92e-25])




|newpage|

.. method:: dist_inverse_chi2.m_x(t)

    The moment generating function does not exist.



|cr|

.. method:: dist_inverse_chi2.k_x(t)

    The cumulant generating function does not exist.






|cr|

.. method:: dist_inverse_chi2.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an inverse chisquared distribution. The rth moments only exists for `\alpha > r`.

    .. math:: \mu'_X(r) =  \frac{\beta^n}{(\alpha - 1) \cdots (\alpha - n)}


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_inverse_chi2(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 3.350602409638554
            mpm, mu[1]: 3.350602409638554216867469879518072289156626506024096385542168674698795
            dpm, mu[1]: 3.350602409638554216867469879518072289156626506024096385542168674698795
            gpm, mu[1]: 3.350602409638554216867469879518072289156626506024096385542168674698795152
            apm, mu[1]: [3.35060240963855421686746987951807228915662650602409638554216867469880 +/- 5.96e-69]

            fpm, mu[2]: 14.790516351118761
            mpm, mu[2]: 14.79051635111876075731497418244406196213425129087779690189328743545611
            dpm, mu[2]: 14.79051635111876075731497418244406196213425129087779690189328743545611
            gpm, mu[2]: 14.79051635111876075731497418244406196213425129087779690189328743545610985
            apm, mu[2]: [14.79051635111876075731497418244406196213425129087779690189328743545611 +/- 5.84e-69]

            fpm, mu[3]: 95.65680458711921
            mpm, mu[3]: 95.65680458711924108393707721250450306208221590681663531201216827442661
            dpm, mu[3]: 95.65680458711924108393707721250450306208221590681663531201216827442667
            gpm, mu[3]: 95.65680458711924108393707721250450306208221590681663531201216827442660781
            apm, mu[3]: [95.6568045871192410839370772125045030620822159068166353120121682744266 +/- 3.80e-68]

            fpm, mu[4]: 1156.6155372033847
            mpm, mu[4]: 1156.615537203385258497517442295543578328915836681987229576981912918176
            dpm, mu[4]: 1156.615537203385258497517442295543578328915836681987229576981912918176
            gpm, mu[4]: 1156.615537203385258497517442295543578328915836681987229576981912918175623
            apm, mu[4]: [1156.615537203385258497517442295543578328915836681987229576981912918176 +/- 8.07e-67]



|newpage|

.. method:: dist_inverse_chi2.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following an inverse chisquared distribution. The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_inverse_chi2(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 3.350602409638554
            mpm, kappa[1]: 3.350602409638554216867469879518072289156626506024096385542168674698795
            dpm, kappa[1]: 3.350602409638554216867469879518072289156626506024096385542168674698795
            gpm, kappa[1]: 3.350602409638554216867469879518072289156626506024096385542168674698795152
            apm, kappa[1]: [3.35060240963855421686746987951807228915662650602409638554216867469880 +/- 5.96e-69]

            fpm, kappa[2]: 3.563979843643077
            mpm, kappa[2]: 3.563979843643074881280716670468448665574518383344047446239346369989424
            dpm, kappa[2]: 3.56397984364307488128071667046844866557451838334404744623934636998943
            gpm, kappa[2]: 3.563979843643074881280716670468448665574518383344047446239346369989423954
            apm, kappa[2]: [3.5639798436430748812807166704684486655745183833440474462393463699894 +/- 3.62e-68]

            fpm, kappa[3]: 22.216705957234794
            mpm, kappa[3]: 22.21670595723483607697769248657384306856315074044224364918267807215598
            dpm, kappa[3]: 22.21670595723483607697769248657384306856315074044224364918267807215601
            gpm, kappa[3]: 22.21670595723483607697769248657384306856315074044224364918267807215598498
            apm, kappa[3]: [22.216705957234836076977692486573843068563150740442243649182678072156 +/- 1.71e-67]

            fpm, kappa[4]: 454.6502652544507
            mpm, kappa[4]: 454.6502652544506808194795087810309058403518683854701907897733337575496
            dpm, kappa[4]: 454.6502652544506808194795087810309058403518683854701907897733337575494
            gpm, kappa[4]: 454.6502652544506808194795087810309058403518683854701907897733337575496495
            apm, kappa[4]: [454.65026525445068081947950878103090584035186838547019078977333375755 +/- 3.23e-66]




