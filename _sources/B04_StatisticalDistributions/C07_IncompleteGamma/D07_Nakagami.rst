

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_nakagami: 

Nakagami distribution
===============================================================================


The Nakagami distribution is a continuous probability distribution with shape `m \ge \tfrac{1}{2}`, scale `\omega > 0`, and the support interval `(0,+\infty)`.

See also Wikipedia :cite:p:`WikipediaDis48`, MathWorld :cite:p:`WolframDis48`, :cite:t:`CharfunDis48`, :cite:t:`Dharmawansa2007`, :cite:t:`Hauberg2018`, :cite:t:`Ehrhardt2018` (3.9.22).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami.cs>`__. 



|cr|

.. _Ctx_NakagamiPdf:

.. method:: math53.nakagami_pdf(m, w, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Nakagami distribution:

    .. math:: \text{pdf}(x) = \frac{2m^m x^{2m-1}}{\omega^m \Gamma(m)} \exp\left( -\frac{m}{\omega} x^2 \right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; x = 0.6
        >>> print('math53:', math53.nakagami_pdf(m, w, x))
        >>> print(' dreal:', dreal.dist_nakagami(m, w).pdf(x))
        >>> print('   fpm:', fpm.dist_nakagami(m, w).pdf(x))
            math53: 0.5011621268467634
             dreal: 0.5011621268467632
               fpm: 0.501162126846763



|cr|

.. _Ctx_NakagamiCdf:

.. method:: math53.nakagami_cdf(m, w, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Nakagami distribution:

    .. math:: \text{cdf}(x) = P\left( \frac{m}{\omega} x^2 \right).

    Here `P(\cdot)` denotes the lower regularized incomplete gamma function (:ref:`RealGammaP <rst_mpm_gamma_p>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; x = 0.6;
        >>> print('math53:', math53.nakagami_cdf(m, w, x))
        >>> print(' dreal:', dreal.dist_nakagami(m, w).cdf(x))
        >>> print('   fpm:', fpm.dist_nakagami(m, w).cdf(x))
            math53: 0.164729788588728
             dreal: 0.16472978858872794
               fpm: 0.16472978858872797



|cr|

.. _Ctx_NakagamiQtf:

.. method:: math53.nakagami_qtf(m, w, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Nakagami distribution:

    .. math:: \text{qtf}(q) = \sqrt{ \frac{\omega}{m} P^{-1}(m, q)}.

    Here `P^{-1}(\cdot)` denotes the inverse of the lower regularized incomplete gamma function (:ref:`RealGammaPInv <rst_mpm_real_gamma_p_inv>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; q = 0.9;
        >>> print('math53:', math53.nakagami_qtf(m, w, q))
        >>> print(' dreal:', dreal.dist_nakagami(m, w).qtf(q))
        >>> print('   fpm:', fpm.dist_nakagami(m, w).qtf(q))
            math53: 2.145966026289347
             dreal: 2.145966026289347
               fpm: 2.14596602628935




|cr|



.. py:class:: ctx.dist_nakagami(m, w)

    Returns an instance of the ``dist_nakagami`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_nakagami = mpm.dist_nakagami(m=1.3, w=2.7) # create a nakagami distribution with shape parameter 1.3 and scale parameter 2.7
        >>> dist_nakagami.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.31998341828294852')




|newpage|

.. method:: dist_nakagami.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{pdf}_X(x) = \frac{2m^m x^{2m-1}}{\omega^m \Gamma(m)} \exp\left( -\frac{m}{\omega} x^2 \right).


    The following function from `D07_Nakagami.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', m = [0.6, 1.1, 5], w = [3, 2, 4],  xlim = [0, 4])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami/dreal_dist_nakagami_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).pdf(x)))
            fpm:  0.501162126846763
            mpm:  0.50116212684676321278743098441126574186242021603350934417535501011569386749234571
            dpm:  0.5011621268467632127874309844112657418624202160335093441753550101156938674923457
            gpm:  0.5011621268467632127874309844112657418624202160335093441753550101156938674923457051
            apm: [0.50116212684676321278743098441126574186242021603350934417535501011569386749234570 +/- 7.05e-81]
          sreal:  0.5011622
          dreal:  0.501162126846763
          ereal:  0.5011621268467632128
          qreal:  0.501162126846763212787430984411266
          oreal:  0.50116212684676321278743098441126574186242021603350934417535501011569386
          mreal:  0.5011621268467632127874309844112657418624202160335093441753550101156938674923457



|newpage|


.. method:: dist_nakagami.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{cdf}_X(x) = P\left( \frac{m}{\omega} x^2 \right).


    The following function from `D07_Nakagami.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [1.2, 3.5, 8.4], b = [4, 3, 2],  xlim = [0, 30])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami/dreal_dist_nakagami_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> m = 1; w = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).cdf(x)))
            fpm:  0.164729788588728
            mpm:  0.16472978858872797868761502598122376356263297327748442637440831647384355417942382
            dpm:  0.16472978858872797868761502598122376356263297327748442637440831647384355417942382
            gpm:  0.1647297885887279786876150259812237635626329732774844263744083164738435541794238201
            apm: [0.16472978858872797868761502598122376356263297327748442637440831647384355417942382 +/- 5.48e-81]
          sreal:  0.1647298
          dreal:  0.164729788588728
          ereal:  0.16472978858872797869
          qreal:  0.164729788588727978687615025981224
          oreal:  0.16472978858872797868761502598122376356263297327748442637440831647384355
          mreal:  0.16472978858872797868761502598122376356263297327748442637440831647384355417942382





|newpage|

.. method:: dist_nakagami.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{sf}_X(x)  = Q\left( \frac{m}{\omega} x^2 \right).


    The following function from `D07_Nakagami.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', m = [0.6, 1.1, 5], w = [3, 2, 4],  xlim = [0, 4])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami/dreal_dist_nakagami_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).sf(x)))
            fpm:  0.835270211411272
            mpm:  0.83527021141127202131238497401877623643736702672251557362559168352615644582057618
            dpm:  0.83527021141127202131238497401877623643736702672251557362559168352615644582057618
            gpm:  0.8352702114112720213123849740187762364373670267225155736255916835261564458205761804
            apm: [0.83527021141127202131238497401877623643736702672251557362559168352615644582057618 +/- 6.68e-81]
          sreal:  0.8352702
          dreal:  0.835270211411272
          ereal:  0.83527021141127202138
          qreal:  0.835270211411272021312384974018776
          oreal:  0.83527021141127202131238497401877623643736702672251557362559168352615645
          mreal:  0.83527021141127202131238497401877623643736702672251557362559168352615644582057618




|newpage|

.. method:: dist_nakagami.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D07_Nakagami.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', m = [0.6, 1.1, 5], w = [3, 2, 4],  xlim = [0, 4])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami/dreal_dist_nakagami_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).hf(x)))
            fpm:  0.6
            mpm:  0.6
            dpm:  0.59999999999999999999999999999999999999999999999999999999999999999999999999999999
            gpm:  0.5999999999999999999999999999999999999999999999999999999999999999999999999999999966
            apm: [0.60000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 7.24e-81]
          sreal:  0.6
          dreal:  0.6
          ereal:  0.59999999999999999997
          qreal:  0.6
          oreal:  0.59999999999999999999999999999999999999999999999999999999999999999999999
          mreal:  0.6




|newpage|

.. method:: dist_nakagami.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D07_Nakagami.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', m = [0.6, 1.1, 5], w = [3, 2, 4],  xlim = [0, 4])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami/dreal_dist_nakagami_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).chf(x)))
            fpm:  0.18
            mpm:  0.18
            dpm:  0.18000000000000000000000000000000000000000000000000000000000000000000000000000003
            gpm:  0.1799999999999999999999999999999999999999999999999999999999999999999999999999999935
            apm: [0.18000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 4.55e-81]
          sreal:  0.18
          dreal:  0.18
          ereal:  0.17999999999999999993
          qreal:  0.18
          oreal:  0.17999999999999999999999999999999999999999999999999999999999999999999999
          mreal:  0.18








|newpage|

.. method:: dist_nakagami.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{qtf}_X(q) = \sqrt{ \frac{\omega}{m} P^{-1}(m, q) }


    The following function from `D07_Nakagami.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami.py>`__ produces a plot of the quantile function:


    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', m = [0.6, 1.1, 5], w = [3, 2, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami/dreal_dist_nakagami_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).qtf(q)))
            fpm:  2.14596602628935
            mpm:  2.1459660262893472396361835702900474004699592930881595939085081353415575441865266
            dpm:  2.1459660262893472396361835702900474004699592930881595939085081353415575441865267
            gpm:  2.14596602628934723963618357029004740046995929308815959390850813534155754418652666
            apm: [2.1459660262893472396361835702900474004699592930881595939085081353415575441865267 +/- 5.03e-80]
          sreal:  2.145966
          dreal:  2.14596602628935
          ereal:  2.1459660262893472395
          qreal:  2.14596602628934723963618357029005
          oreal:  2.1459660262893472396361835702900474004699592930881595939085081353415575
          mreal:  2.1459660262893472396361835702900474004699592930881595939085081353415575441865267




|newpage|

.. method:: dist_nakagami.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{isf}_X(q) = \sqrt{ \frac{\omega}{m} Q^{-1}(m, q) }


    The following function from `D07_Nakagami.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', m = [0.6, 1.1, 5], w = [3, 2, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami/dreal_dist_nakagami_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).isf(q)))
            fpm:  0.459043605026421
            mpm:  0.45904360502642077701344287785103936373994245547374564689554201472381166311573826
            dpm:  0.45904360502642077701344287785103936373994245547374564689554201472381166311573826
            gpm:  0.4590436050264207770134428778510393637399424554737456468955420147238116631157382641
            apm: [0.45904360502642077701344287785103936373994245547374564689554201472381166311573826 +/- 4.39e-81]
          sreal:  0.4590437
          dreal:  0.459043605026421
          ereal:  0.45904360502642077693
          qreal:  0.45904360502642077701344287785104
          oreal:  0.45904360502642077701344287785103936373994245547374564689554201472381168
          mreal:  0.45904360502642077701344287785103936373994245547374564689554201472381166311573833






|newpage|

.. method:: dist_nakagami.mode()

    Returns the mode of a random variable `X`, following an Nakagami distribution. 

    .. math:: \text{mode}_X = \sqrt{\frac{(2m-1)\omega}{2m}}


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).mode()))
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

.. method:: dist_nakagami.median()

    Returns the median of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).median()))
            fpm:  1.17741002251547
            mpm:  1.1774100225154746910115693264596996377473856893858205385225257565000265885469849
            dpm:  1.1774100225154746910115693264596996377473856893858205385225257565000265885469849
            gpm:  1.17741002251547469101156932645969963774738568938582053852252575650002658854698493
            apm: [1.1774100225154746910115693264596996377473856893858205385225257565000265885469849 +/- 3.28e-80]
          sreal:  1.17741
          dreal:  1.17741002251547
          ereal:  1.177410022515474691
          qreal:  1.1774100225154746910115693264597
          oreal:  1.1774100225154746910115693264596996377473856893858205385225257565000266
          mreal:  1.1774100225154746910115693264596996377473856893858205385225257565000265885469849



|cr|

.. method:: dist_nakagami.mean()

    Returns the mean of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{mean}_X = \mu'_1

    where `\mu'_1` is the first raw moment of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).mean()))
            fpm:  1.2533141373155
            mpm:  1.253314137315500251207882642405522626503493370304969158314961788171146827303921
            dpm:  1.253314137315500251207882642405522626503493370304969158314961788171146827303921
            gpm:  1.253314137315500251207882642405522626503493370304969158314961788171146827303920989
            apm: [1.2533141373155002512078826424055226265034933703049691583149617881711468273039210 +/- 2.17e-80]
          sreal:  1.253314
          dreal:  1.2533141373155
          ereal:  1.2533141373155002512
          qreal:  1.25331413731550025120788264240552
          oreal:  1.2533141373155002512078826424055226265034933703049691583149617881711464
          mreal:  1.253314137315500251207882642405522626503493370304969158314961788171146827303921



|cr|

.. method:: dist_nakagami.variance()

    Returns the variance of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{variance}_X = \mu'_2 - (\mu'_1)^2

    where `\mu'_1` and `\mu'_2` are the first and second raw moments of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).variance()))
            fpm:  0.429203673205103
            mpm:  0.4292036732051033807686783083602485579014153003124470895125277038460917968568955
            dpm:  0.4292036732051033807686783083602485579014153003124470895125277038460917968568955
            gpm:  0.429203673205103380768678308360248557901415300312447089512527703846091796856895497
            apm: [0.4292036732051033807686783083602485579014153003124470895125277038460917968568955 +/- 2.60e-80]
          sreal:  0.4292034
          dreal:  0.429203673205104
          ereal:  0.42920367320510338053
          qreal:  0.429203673205103380768678308360249
          oreal:  0.42920367320510338076867830836024855790141530031244708951252770384609275
          mreal:  0.4292036732051033807686783083602485579014153003124470895125277038460917968568955



|cr|

.. method:: dist_nakagami.stdev()

    Returns the standard deviation of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{stdev}_X = \sigma_X = \sqrt{\text{variance}_X}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).stdev()))
            fpm:  0.655136377562033
            mpm:  0.6551363775620335530939358856246617105410182851955307045779674703965605674587404
            dpm:  0.65513637756203355309393588562466171054101828519553070457796747039656056745874040
            gpm:  0.6551363775620335530939358856246617105410182851955307045779674703965605674587403977
            apm: [0.6551363775620335530939358856246617105410182851955307045779674703965605674587404 +/- 2.02e-80]
          sreal:  0.6551362
          dreal:  0.655136377562034
          ereal:  0.65513637756203355289
          qreal:  0.655136377562033553093935885624662
          oreal:  0.65513637756203355309393588562466171054101828519553070457796747039656129
          mreal:  0.65513637756203355309393588562466171054101828519553070457796747039656056745874041



|cr|

.. method:: dist_nakagami.skewness()

    Returns the skewness of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{skewness}_X = \frac{\mu'_3 - 3\mu'_1\mu'_2 + 2{\mu'_1}^3}{\sigma_X^3}

    where `\mu'_1`, `\mu'_2`, and `\mu'_3` are the first, second, and third raw moments of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).skewness()))
            fpm:  0.631110657818939
            mpm:  0.63111065781893713819189935154422777984404220313471949765809458569292681961747376
            dpm:  0.63111065781893713819189935154422777984404220313471949765809458569292681961747323
            gpm:  0.6311106578189371381918993515442277798440422031347194976580945856929268196174737584
            apm: [0.631110657818937138191899351544227779844042203134719497658094585692926819617474 +/- 6.82e-79]
          sreal:  0.6311139
          dreal:  0.631110657818934
          ereal:  0.63111065781893714089
          qreal:  0.631110657818937138191899351544227
          oreal:  0.63111065781893713819189935154422777984404220313471949765809458569291602
          mreal:  0.6311106578189371381918993515442277798440422031347194976580945856929268196174737


|cr|

.. method:: dist_nakagami.kurtosis()

    Returns the kurtosis of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{kurtosis}_X = \frac{\mu'_4 - 4\mu'_1\mu'_3 + 6{\mu'_1}^2\mu'_2 - 3{\mu'_1}^4}{\sigma_X^4}

    where `\mu'_1`, `\mu'_2`, `\mu'_3`, and `\mu'_4` are the first, second, third, and fourth raw moments of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).kurtosis()))
            fpm:  3.24508930068763
            mpm:  3.2450893006876380628486604106197544154170667317892093617713376449336790454087415
            dpm:  3.2450893006876380628486604106197544154170667317892093617713376449336790454087447
            gpm:  3.245089300687638062848660410619754415417066731789209361771337644933679045408741498
            apm: [3.24508930068763806284866041061975441541706673178920936177133764493367904540874 +/- 4.46e-78]
          sreal:  3.245087
          dreal:  3.24508930068763
          ereal:  3.2450893006876380563
          qreal:  3.24508930068763806284866041061976
          oreal:  3.2450893006876380628486604106197544154170667317892093617713376449337133
          mreal:  3.2450893006876380628486604106197544154170667317892093617713376449336790454087414


|cr|

.. method:: dist_nakagami.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{KurtosisExcess}_X =  \sqrt{\text{Kurtosis}_X} - 3

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).kurtosis_excess()))
            fpm:  0.24508930068763
            mpm:  0.2450893006876380628486604106197544154170667317892093617713376449336790454087415
            dpm:  0.24508930068763806284866041061975441541706673178920936177133764493367904540874470
            gpm:  0.2450893006876380628486604106197544154170667317892093617713376449336790454087414978
            apm: [0.24508930068763806284866041061975441541706673178920936177133764493367904540874 +/- 4.46e-78]
          sreal:  0.2450871
          dreal:  0.245089300687633
          ereal:  0.24508930068763805626
          qreal:  0.245089300687638062848660410619756
          oreal:  0.24508930068763806284866041061975441541706673178920936177133764493371326
          mreal:  0.24508930068763806284866041061975441541706673178920936177133764493367904540874136


|cr|

.. method:: dist_nakagami.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{SupportLowerEndpoint}_X = \text{ctx.minposvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).support_lower_endpoint()))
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

.. method:: dist_nakagami.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).support_upper_endpoint()))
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

.. method:: dist_nakagami.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{RangeLowerEndpoint}_X = \text{ctx.minposvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).range_lower_endpoint()))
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

.. method:: dist_nakagami.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Nakagami distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = 1; w = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).range_upper_endpoint()))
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

.. method:: dist_nakagami.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an Nakagami distribution:

    .. math::  C_X(t) = \frac{\Gamma(2m)}{2^{m-1}\Gamma(m)} \exp\left( -\frac{\omega}{8m} t^2 \right) D_{-2m} \left( -it \sqrt{\frac{\omega}{2m}} \right),

    where `D_n(\cdot)` denotes the parabolic cylinder function.


    The following function from `D07_Nakagami.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', m = [5], w = [2.0], tlim = [-10, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami/fpm_dist_nakagami_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_nakagami(a, b).c_x(t)))
            fpm:  (0.377026879923079, 0.752338319679479)
            mpm:  (0.377026879923078918276915141508, 0.752338319679479180991690183661)
            dpm:  (0.377026879923078918276915141508, 0.752338319679479180991690183660)
            gpm:  (0.377026879923078918276915141508463, 0.752338319679479180991690183660864)
            apm: ([0.377026879923078918276915141508 +/- 6.12e-31], [0.752338319679479180991690183661 +/- 4.76e-31])




|newpage|

.. method:: dist_nakagami.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an Nakagami distribution:

    .. math:: M_X(t) =  \frac{\Gamma(2m)}{2^{m-1}\Gamma(m)} \exp\left( \frac{\omega}{8m} t^2 \right) D_{-2m} \left( -t \sqrt{\frac{\omega}{2m}} \right),

    where `D_n(\cdot)` denotes the parabolic cylinder function.


    The following function from `D07_Nakagami.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', m = [0.6, 1.1, 5], w = [3, 2, 4], tlim = [-2, 0.24])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami/fpm_dist_nakagami_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).m_x(t)))
            fpm:  3.7598143356963
            mpm:  3.7598143356963016719698466601492633399506210937443050160589183339209182308817192
            dpm:  3.7598143356963016719698466601492633399506210937443050160589183339209182308817191
            gpm:  3.759814335696301671969846660149263339950621093744305016058918333920918230881719275
            apm: [3.7598143356963016719698466601492633399506210937443050160589183339209182308817192 +/- 4.88e-80]




|newpage|

.. method:: dist_nakagami.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an Nakagami distribution:

    .. math:: K_X(t) = \log \left( M_X(t) \right).


    The following function from `D07_Nakagami.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', m = [0.6, 1.1, 5], w = [3, 2, 4], tlim = [-2, 0.24])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D07_Nakagami/fpm_dist_nakagami_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_nakagami(a, b).k_x(t)))
            fpm:  1.32436957737845
            mpm:  1.32436957737845477453603728720515152942709427300505313769618405859332369161423173681376784
            dpm:  1.32436957737845477453603728720515152942709427300505313769618405859332369161423173681376784
            gpm:  1.3243695773784547745360372872051515294270942730050531376961840585933236916142317368137678361
            apm: [1.32436957737845477453603728720515152942709427300505313769618405859332369161423173681376784 +/- 5.61e-90]






|newpage|

.. method:: dist_nakagami.moments(k)

    Returns the first `j` central moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an Nakagami distribution (Wikipedia). The raw moments are given by:

    .. math::  \mu_{X}(r) = \left( \frac{\omega}{m} \right)^{r/2}  \frac{\Gamma(m+r/2)}{\Gamma(m)}.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_nakagami(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 1.2533141373155003
            mpm, mu[1]: 1.253314137315500251207882642405522626503493370304969158314961788171147
            dpm, mu[1]: 1.253314137315500251207882642405522626503493370304969158314961788171146
            gpm, mu[1]: 1.253314137315500251207882642405522626503493370304969158314961788171146833
            apm, mu[1]: [1.253314137315500251207882642405522626503493370304969158314961788171147 +/- 2.25e-70]

            fpm, mu[2]: 2.0
            mpm, mu[2]: 2.0
            dpm, mu[2]: 2.0
            gpm, mu[2]: 2.0
            apm, mu[2]: 2.000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[3]: 3.759942411946501
            mpm, mu[3]: 3.75994241194650075362364792721656787951048011091490747494488536451344
            dpm, mu[3]: 3.759942411946500753623647927216567879510480110914907474944885364513439
            gpm, mu[3]: 3.759942411946500753623647927216567879510480110914907474944885364513440463
            apm, mu[3]: [3.759942411946500753623647927216567879510480110914907474944885364513440 +/- 5.38e-70]

            fpm, mu[4]: 8.0
            mpm, mu[4]: 8.0
            dpm, mu[4]: 8.0
            gpm, mu[4]: 8.0
            apm, mu[4]: 8.000000000000000000000000000000000000000000000000000000000000000000000




|newpage|

.. method:: dist_nakagami.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following an Nakagami distribution. The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_nakagami(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 1.2533141373155003
            mpm, kappa[1]: 1.253314137315500251207882642405522626503493370304969158314961788171147
            dpm, kappa[1]: 1.253314137315500251207882642405522626503493370304969158314961788171146
            gpm, kappa[1]: 1.253314137315500251207882642405522626503493370304969158314961788171146833
            apm, kappa[1]: [1.253314137315500251207882642405522626503493370304969158314961788171147 +/- 2.25e-70]

            fpm, kappa[2]: 0.4292036732051032
            mpm, kappa[2]: 0.4292036732051033807686783083602485579014153003124470895125277038460918
            dpm, kappa[2]: 0.429203673205103380768678308360248557901415300312447089512527703846094
            gpm, kappa[2]: 0.4292036732051033807686783083602485579014153003124470895125277038460917828
            apm, kappa[2]: [0.429203673205103380768678308360248557901415300312447089512527703846092 +/- 2.81e-70]

            fpm, kappa[3]: 0.1774600744841046
            mpm, kappa[3]: 0.1774600744841041824490135714002332560674412347847759896194415680882872
            dpm, kappa[3]: 0.177460074484104182449013571400233256067441234784775989619441568088283
            gpm, kappa[3]: 0.1774600744841041824490135714002332560674412347847759896194415680882871827
            apm, kappa[3]: [0.177460074484104182449013571400233256067441234784775989619441568088287 +/- 6.12e-70]

            fpm, kappa[4]: 0.04514931990471993
            mpm, kappa[4]: 0.04514931990472150252412379986279060221246728538944898622964348951683125
            dpm, kappa[4]: 0.045149319904721502524123799862790602212467285389448986229643489516839
            gpm, kappa[4]: 0.04514931990472150252412379986279060221246728538944898622964348951683125309
            apm, kappa[4]: [0.04514931990472150252412379986279060221246728538944898622964348951683 +/- 5.14e-69]




