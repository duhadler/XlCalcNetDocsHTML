

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_lognormal: 

Lognormal (Johnson `S_L`) distribution 
===============================================================================

The lognormal distribution is a continuous probability distribution  with location `a \in \mathbb{R}`,  scale `b > 0`, and the support interval `(0, +\infty)`.

See also Wikipedia :cite:p:`WikipediaDis19`, MathWorld :cite:p:`WolframDis19`, BoostMath :cite:p:`BoostDis19`, :cite:t:`CharfunDis19`, R (Statistical System) :cite:p:`RDis19`, :cite:t:`Ehrhardt2018` (3.9.19).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal.cs>`__. 




|cr|

.. _Ctx_LognormalPdf:

.. method:: math53.lognormal_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the lognormal distribution:

    .. math:: \text{pdf}(x) = \frac{1}{b x \sqrt{2\pi}} \exp \left(- \frac{(\log(x) - a)^2}{2b^2}\right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6
        >>> print('math53:', math53.lognormal_pdf(a, b, x))
        >>> print(' dreal:', dreal.dist_lognormal(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_lognormal(a, b).pdf(x))
            math53: 0.3226550328327373
             dreal: 0.32265503283273733
               fpm: 0.322655032832737



|cr|

.. _Ctx_LognormalCdf:

.. method:: math53.lognormal_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the lognormal distribution:

    .. math:: \text{cdf}(x) = \frac{1}{2} \text{erfc} \left( -\frac{\log(x) - a}{b\sqrt{2}}\right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6;
        >>> print('math53:', math53.lognormal_cdf(a, b, x))
        >>> print(' dreal:', dreal.dist_lognormal(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_lognormal(a, b).cdf(x))
            math53: 0.5966119573959481
             dreal: 0.5966119573959481
               fpm: 0.596611957395946



|cr|

.. _Ctx_LognormalQtf:

.. method:: math53.lognormal_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the lognormal distribution:

    .. math:: \text{qtf}(q) = \exp \left( a - b \sqrt{2} \cdot \text{erfc}^{-1}(2q) \right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; q = 0.9;
        >>> print('math53:', math53.lognormal_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_lognormal(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_lognormal(a, b).qtf(q))
            math53: 4.773611427360319
             dreal: 4.773611427360319
               fpm: 4.773611427360319




|cr|


.. py:class:: ctx.dist_lognormal(a, b)


    Returns an instance of the ``dist_lognormal`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_lognormal = mpm.dist_lognormal(a=-1, b=2) # create a Lognormal distribution with a=-1 and b=2
        >>> dist_lognormal.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.32265503283273733')





|newpage|

.. method:: dist_lognormal.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an lognormal distribution:

    .. math:: \text{pdf}_X(x) = \frac{1}{b x \sqrt{2\pi}} \exp \left(- \frac{(\log(x) - a)^2}{2b^2}\right).

    The following function from `D02_Lognormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        print('<H2 Title="demo_manual_plot_pdf()">')
        gui_plot(ctx = dreal, target = 'pdf', a = [0.1, 0.5, 0.8], b = [0.2, 0.3, 0.4],  xlim = [0, 6])
        print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal/dreal_dist_lognormal_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).pdf(x)))
            fpm:  0.322655032832737
            mpm:  0.32265503283273729556528995090519906760772981795192083313684649588448094626086838
            dpm:  0.32265503283273729556528995090519906760772981795192083313684649588448094626086838
            gpm:  0.3226550328327372955652899509051990676077298179519208331368464958844809462608683792
            apm: [0.32265503283273729556528995090519906760772981795192083313684649588448094626086838 +/- 3.45e-81]
          sreal:  0.322655
          dreal:  0.322655032832737
          ereal:  0.32265503283273729555
          qreal:  0.322655032832737295565289950905199
          oreal:  0.32265503283273729556528995090519906760772981795192083313684649588448095
          mreal:  0.32265503283273729556528995090519906760772981795192083313684649588448094626086838



|newpage|


.. method:: dist_lognormal.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an lognormal distribution:

    .. math:: \text{cdf}_X(x) = \frac{1}{2} \text{erfc} \left( -\frac{\log(x) - a}{b\sqrt{2}}\right).


    The following function from `D02_Lognormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [0.1, 0.5, 0.8], b = [0.2, 0.3, 0.4],  xlim = [0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal/dreal_dist_lognormal_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).cdf(x)))
            fpm:  0.596611957395946
            mpm:  0.59661195739594804876501539710558144110826385065777156221757345866667407046958789
            dpm:  0.59661195739594804876501539710558144110826385065777156221757345866667407046958790
            gpm:  0.5966119573959480487650153971055814411082638506577715622175734586666740704695878998
            apm: [0.59661195739594804876501539710558144110826385065777156221757345866667407046958789 +/- 6.83e-81]
          sreal:  0.596612
          dreal:  0.596611957395948
          ereal:  0.59661195739594804875
          qreal:  0.596611957395948048765015397105581
          oreal:  0.59661195739594804876501539710558144110826385065777156221757345866667407
          mreal:  0.59661195739594804876501539710558144110826385065777156221757345866667407046958788





|newpage|

.. method:: dist_lognormal.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an lognormal distribution:

    .. math:: \text{sf}_X(x) = \frac{1}{2} \text{erfc} \left( \frac{\log(x) - a}{b\sqrt{2}}\right).


    The following function from `D02_Lognormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [0.1, 0.5, 0.8], b = [0.2, 0.3, 0.4],  xlim = [0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal/dreal_dist_lognormal_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).sf(x)))
            fpm:  0.403388042604054
            mpm:  0.40338804260405195123498460289441855889173614934222843778242654133332592953041211
            dpm:  0.40338804260405195123498460289441855889173614934222843778242654133332592953041212
            gpm:  0.4033880426040519512349846028944185588917361493422284377824265413333259295304121149
            apm: [0.40338804260405195123498460289441855889173614934222843778242654133332592953041211 +/- 5.25e-81]
          sreal:  0.403388
          dreal:  0.403388042604052
          ereal:  0.40338804260405195122
          qreal:  0.403388042604051951234984602894419
          oreal:  0.40338804260405195123498460289441855889173614934222843778242654133332593
          mreal:  0.40338804260405195123498460289441855889173614934222843778242654133332592953041212





|newpage|

.. method:: dist_lognormal.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an lognormal distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D02_Lognormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [0.1, 0.5, 0.8], b = [0.2, 0.3, 0.4],  xlim = [0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal/dreal_dist_lognormal_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).hf(x)))
            fpm:  0.799862660156835
            mpm:  0.79986266015683899469073994167221964317109148633165750204262216502969951551379695
            dpm:  0.79986266015683899469073994167221964317109148633165750204262216502969951551379694
            gpm:  0.7998626601568389946907399416722196431710914863316575020426221650296995155137969452
            apm: [0.7998626601568389946907399416722196431710914863316575020426221650296995155137969 +/- 5.67e-80]
          sreal:  0.7998627
          dreal:  0.799862660156839
          ereal:  0.7998626601568389947
          qreal:  0.79986266015683899469073994167222
          oreal:  0.79986266015683899469073994167221964317109148633165750204262216502969952
          mreal:  0.79986266015683899469073994167221964317109148633165750204262216502969951551379695




|newpage|

.. method:: dist_lognormal.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an lognormal distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D02_Lognormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [0.1, 0.5, 0.8], b = [0.2, 0.3, 0.4],  xlim = [0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal/dreal_dist_lognormal_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).chf(x)))
            fpm:  0.907856295438147
            mpm:  0.9078562954381519480306796732443733600723890110594925320114119434903565655266295
            dpm:  0.90785629543815194803067967324437336007238901105949253201141194349035656552662949
            gpm:  0.9078562954381519480306796732443733600723890110594925320114119434903565655266294966
            apm: [0.90785629543815194803067967324437336007238901105949253201141194349035656552662950 +/- 8.51e-81]
          sreal:  0.9078563
          dreal:  0.907856295438152
          ereal:  0.90785629543815194809
          qreal:  0.907856295438151948030679673244373
          oreal:  0.90785629543815194803067967324437336007238901105949253201141194349035654
          mreal:  0.9078562954381519480306796732443733600723890110594925320114119434903565655266295






|newpage|

.. method:: dist_lognormal.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an lognormal distribution:

    .. math:: \text{qtf}_X(q) = \exp \left( a - b \sqrt{2} \cdot \text{erfc}^{-1}(2q) \right).


    The following function from `D02_Lognormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [0.1, 0.5, 0.8], b = [0.2, 0.3, 0.4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal/dreal_dist_lognormal_qtf  .*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).qtf(q)))
            fpm:  4.77361142736032
            mpm:  4.7736114273603183523144306487146083254639380506136725095774806815176173817895172
            dpm:  0.36787944117144232159552377016146086744581113103176783450783680169746149574489980
            gpm:  4.773611427360318352314430648714608325463938050613672509577480681517617381789517189
            apm: [4.773611427360318352314430648714608325463938050613672509577480681517617381789517 +/- 3.10e-79]
          sreal:  4.773611
          dreal:  4.77361142736032
          ereal:  4.7736114273603183493
          qreal:  4.77361142736031835231443064871461
          oreal:  4.7736114273603183523144306487146083254639380506136725095774806815176174
          mreal:  4.7736114273603183523144306487146083254639380506136725095774806815176173817895174





|newpage|

.. method:: dist_lognormal.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an lognormal distribution:

    .. math:: \text{isf}_X(q) = \exp \left( a + b \sqrt{2} \cdot \text{erfc}^{-1}(2q) \right).


    The following function from `D02_Lognormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [0.1, 0.5, 0.8], b = [0.2, 0.3, 0.4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal/dreal_dist_lognormal_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).isf(q)))
            fpm:  0.0283507120962817
            mpm:  0.02835071209628169218485626805097531198480996607278930075328370311736130886934805
            dpm:  0.36787944117144232159552377016146086744581113103176783450783680169746149574489980
            gpm:  0.02835071209628169218485626805097531198480996607278930075328370311736130886934805033
            apm: [0.02835071209628169218485626805097531198480996607278930075328370311736130886934805 +/- 1.76e-81]
          sreal:  0.02835072
          dreal:  0.0283507120962817
          ereal:  0.028350712096281692203
          qreal:  0.0283507120962816921848562680509753
          oreal:  0.028350712096281692184856268050975311984809966072789300753283703117361308
          mreal:  0.028350712096281692184856268050975311984809966072789300753283703117361308869348049





|newpage|

.. method:: dist_lognormal.mode()

    Returns the mode of a random variable `X`, following an lognormal distribution. 

    .. math:: \text{mode}_X = \exp(a - b^2)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).mode()))
            fpm:  0.00673794699908547
            mpm:  0.0067379469990854670966360484231484242488495850273550854303055315726835225156040623
            dpm:  0.0067379469990854670966360484231484242488495850273550854303055315726835225156040623
            gpm:  0.00673794699908546709663604842314842424884958502735508543030553157268352251560406228
            apm: [0.0067379469990854670966360484231484242488495850273550854303055315726835225156040623 +/- 2.85e-83]
          sreal:  0.006737947
          dreal:  0.00673794699908547
          ereal:  0.0067379469990854670966
          qreal:  0.00673794699908546709663604842314842
          oreal:  0.0067379469990854670966360484231484242488495850273550854303055315726835223
          mreal:  0.0067379469990854670966360484231484242488495850273550854303055315726835225156040623



|cr|

.. method:: dist_lognormal.median()

    Returns the median of a random variable `X`, following an lognormal distribution:

    .. math:: \text{median}_X = \exp(a)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).median()))
            fpm:  0.367879441171442
            mpm:  0.3678794411714423215955237701614608674458111310317678345078368016974614957448998
            dpm:  0.36787944117144232159552377016146086744581113103176783450783680169746149574489980
            gpm:  0.3678794411714423215955237701614608674458111310317678345078368016974614957448998034
            apm: [0.36787944117144232159552377016146086744581113103176783450783680169746149574489980 +/- 3.89e-81]
          sreal:  0.3678795
          dreal:  0.367879441171442
          ereal:  0.36787944117144232161
          qreal:  0.367879441171442321595523770161461
          oreal:  0.36787944117144232159552377016146086744581113103176783450783680169746149
          mreal:  0.3678794411714423215955237701614608674458111310317678345078368016974614957448998



|cr|

.. method:: dist_lognormal.mean()

    Returns the mean of a random variable `X`, following an lognormal distribution:

    .. math:: \text{mean}_X = \exp(a + b^2 / 2)


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).mean()))
            fpm:  2.71828182845905
            mpm:  2.7182818284590452353602874713526624977572470936999595749669676277240766303535476
            dpm:  2.7182818284590452353602874713526624977572470936999595749669676277240766303535476
            gpm:  2.718281828459045235360287471352662497757247093699959574966967627724076630353547593
            apm: [2.7182818284590452353602874713526624977572470936999595749669676277240766303535476 +/- 1.16e-80]
          sreal:  2.718282
          dreal:  2.71828182845905
          ereal:  2.7182818284590452354
          qreal:  2.71828182845904523536028747135266
          oreal:  2.7182818284590452353602874713526624977572470936999595749669676277240766
          mreal:  2.7182818284590452353602874713526624977572470936999595749669676277240766303535476



|cr|

.. method:: dist_lognormal.variance()

    Returns the variance of a random variable `X`, following an lognormal distribution:

    .. math:: \text{variance}_X = (e^{b^2} - 1) e^{2a + b^2}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).variance()))
            fpm:  396.039737393804
            mpm:  396.03973739380447238115675308281327179271958178657735528988006050262860683791444
            dpm:  396.03973739380447238115675308281327179271958178657735528988006050262860683791444
            gpm:  396.039737393804472381156753082813271792719581786577355289880060502628606837914441
            apm: [396.03973739380447238115675308281327179271958178657735528988006050262860683791444 +/- 1.19e-78]
          sreal:  396.0397
          dreal:  396.039737393804
          ereal:  396.03973739380447239
          qreal:  396.039737393804472381156753082813
          oreal:  396.03973739380447238115675308281327179271958178657735528988006050262861
          mreal:  396.03973739380447238115675308281327179271958178657735528988006050262860683791444



|cr|

.. method:: dist_lognormal.stdev()

    Returns the standard deviation of a random variable `X`, following an lognormal distribution:

    .. math:: \text{stdev}_X = \sqrt{(e^{b^2} - 1) e^{2a + b^2}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).stdev()))
            fpm:  19.9007471566724
            mpm:  19.90074715667239646418591571592156432593162384141344428448839201268031865277178
            dpm:  19.900747156672396464185915715921564325931623841413444284488392012680318652771780
            gpm:  19.90074715667239646418591571592156432593162384141344428448839201268031865277178035
            apm: [19.900747156672396464185915715921564325931623841413444284488392012680318652771780 +/- 3.42e-79]
          sreal:  19.90075
          dreal:  19.9007471566724
          ereal:  19.900747156672396465
          qreal:  19.9007471566723964641859157159216
          oreal:  19.900747156672396464185915715921564325931623841413444284488392012680319
          mreal:  19.90074715667239646418591571592156432593162384141344428448839201268031865277178



|cr|

.. method:: dist_lognormal.skewness()

    Returns the skewness of a random variable `X`, following an lognormal distribution:

    .. math:: \text{skewness}_X = \left( e^{b^2} + 2 \right) \sqrt{e^{b^2} - 1}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).skewness()))
            fpm:  414.359343300147
            mpm:  414.35934330014703510878447660856961533924562028614455982012101693647252897846063
            dpm:  414.35934330014703510878447660856961533924562028614455982012101693647252897846063
            gpm:  414.3593433001470351087844766085696153392456202861445598201210169364725289784606314
            apm: [414.35934330014703510878447660856961533924562028614455982012101693647252897846063 +/- 6.93e-78]
          sreal:  414.3593
          dreal:  414.359343300147
          ereal:  414.35934330014703508
          qreal:  414.35934330014703510878447660857
          oreal:  414.35934330014703510878447660856961533924562028614455982012101693647253
          mreal:  414.35934330014703510878447660856961533924562028614455982012101693647252897846063


|cr|

.. method:: dist_lognormal.kurtosis()

    Returns the kurtosis of a random variable `X`, following an lognormal distribution:

    .. math:: \text{kurtosis}_X = e^{4b^2} + 2 e^{3b^2} + 3 e^{2b^2} - 3


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).kurtosis()))
            fpm:  9220559.97730701
            mpm:  9220559.9773070056632032649268767825831644062946314788877777277039173376711680857
            dpm:  9220559.9773070056632032649268767825831644062946314788877777277039173376711680854
            gpm:  9220559.977307005663203264926876782583164406294631478887777727703917337671168085714
            apm: [9220559.977307005663203264926876782583164406294631478887777727703917337671168086 +/- 3.66e-73]
          sreal:  9220561
          dreal:  9220559.977307
          ereal:  9220559.9773070056635
          qreal:  9220559.97730700566320326492687678
          oreal:  9220559.9773070056632032649268767825831644062946314788877777277039173382
          mreal:  9220559.9773070056632032649268767825831644062946314788877777277039173376711680857


|cr|

.. method:: dist_lognormal.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an lognormal distribution:

    .. math:: \text{KurtosisExcess}_X =  e^{4b^2} + 2 e^{3b^2} + 3 e^{2b^2} - 6

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).kurtosis_excess()))
            fpm:  9220556.97730701
            mpm:  9220556.9773070056632032649268767825831644062946314788877777277039173376711680857
            dpm:  9220556.9773070056632032649268767825831644062946314788877777277039173376711680854
            gpm:  9220556.977307005663203264926876782583164406294631478887777727703917337671168085714
            apm: [9220556.977307005663203264926876782583164406294631478887777727703917337671168086 +/- 3.66e-73]
          sreal:  9220558
          dreal:  9220556.977307
          ereal:  9220556.9773070056635
          qreal:  9220556.97730700566320326492687678
          oreal:  9220556.9773070056632032649268767825831644062946314788877777277039173382
          mreal:  9220556.9773070056632032649268767825831644062946314788877777277039173376711680857


|cr|

.. method:: dist_lognormal.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an lognormal distribution:

    .. math:: \text{SupportLowerEndpoint}_X = \text{ctx.lowestvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).support_lower_endpoint()))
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

.. method:: dist_lognormal.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an lognormal distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).support_upper_endpoint()))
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

.. method:: dist_lognormal.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an lognormal distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).range_lower_endpoint()))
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

.. method:: dist_lognormal.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an lognormal distribution:

    .. math:: \text{RangeUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_lognormal(a, b).range_upper_endpoint()))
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

.. method:: dist_lognormal.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an lognormal distribution. The characteristic function is defined for real values of `t`, but is not defined for any complex value of `t` that has a negative imaginary part, and hence the characteristic function is not analytic at the origin. A relatively simple approximating formula is available in closed form, and is given by

    .. math:: C_X(t) = \frac{\exp(-\frac{V^2+2V}{2\sigma^2})}{\sqrt{1+V}}, \quad \text{where } V = W(-it\sigma^2e^\mu).

    where `W` is the Lambert `W` function. This approximation is derived via an asymptotic method, but it stays sharp all over the domain of convergence.


    The following function from `D02_Lognormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [0.5], b = [0.3], tlim = [-10, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D02_Lognormal/fpm_dist_lognormal_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_lognormal(a, b).c_x(t)))
            fpm:  (0.640536139305392, 0.30634321710549)
            mpm:  (0.64053613930539201837865312463796162, 0.30634321710548995302564796619251746)
            dpm:  (0.64053613930539201837865312463796161, 0.30634321710548995302564796619251744)
            gpm:  (0.6405361393053920183786531246379616221, 0.30634321710548995302564796619251746021)
            apm: ([0.6405361393053920183786531246379616 +/- 3.03e-35], [0.30634321710548995302564796619251746 +/- 6.66e-36])






|newpage|

.. method:: dist_lognormal.m_x(t)

    The moment generating function does not exist.





|cr|

.. method:: dist_lognormal.k_x(t, k = 0)

    The cumulant generating function does not exist.








|cr|

.. method:: dist_lognormal.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, 
    following an lognormal distribution. All moments of the lognormal distribution exist.

    .. math:: \mu'_{X}(r) = \exp(r \mu + r^2 \sigma^2 /2).

    However, the lognormal distribution is not determined by its moments. This implies that it cannot have a defined moment generating function in a neighborhood of zero.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_lognormal(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 2.718281828459045
            mpm, mu[1]: 2.718281828459045235360287471352662497757247093699959574966967627724077
            dpm, mu[1]: 2.718281828459045235360287471352662497757247093699959574966967627724077
            gpm, mu[1]: 2.718281828459045235360287471352662497757247093699959574966967627724076621
            apm, mu[1]: [2.718281828459045235360287471352662497757247093699959574966967627724077 +/- 4.16e-70]

            fpm, mu[2]: 403.4287934927351
            mpm, mu[2]: 403.4287934927351226083871805433882796058998973571292026139671883251512
            dpm, mu[2]: 403.4287934927351226083871805433882796058998973571292026139671883251512
            gpm, mu[2]: 403.4287934927351226083871805433882796058998973571292026139671883251511829
            apm, mu[2]: [403.4287934927351226083871805433882796058998973571292026139671883251512 +/- 2.65e-68]

            fpm, mu[3]: 3269017.3724721107
            mpm, mu[3]: 3269017.372472110639301855046091721315505738543820034206629562773242021
            dpm, mu[3]: 3269017.372472110639301855046091721315505738543820034206629562773242021
            gpm, mu[3]: 3269017.372472110639301855046091721315505738543820034206629562773242021314
            apm, mu[3]: [3269017.372472110639301855046091721315505738543820034206629562773242021 +/- 3.53e-64]

            fpm, mu[4]: 1446257064291.475
            mpm, mu[4]: 1446257064291.475173677047422996928856902062329509922875165479052110489
            dpm, mu[4]: 1446257064291.475173677047422996928856902062329509922875165479052110489
            gpm, mu[4]: 1446257064291.475173677047422996928856902062329509922875165479052110488565
            apm, mu[4]: [1446257064291.475173677047422996928856902062329509922875165479052110489 +/- 4.55e-58]



|newpage|

.. method:: dist_lognormal.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, 
    following an lognormal distribution. The cumulants are calculated from the moments.



    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_lognormal(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 2.718281828459045
            mpm, kappa[1]: 2.718281828459045235360287471352662497757247093699959574966967627724077
            dpm, kappa[1]: 2.718281828459045235360287471352662497757247093699959574966967627724077
            gpm, kappa[1]: 2.718281828459045235360287471352662497757247093699959574966967627724076621
            apm, kappa[1]: [2.718281828459045235360287471352662497757247093699959574966967627724077 +/- 4.16e-70]

            fpm, kappa[2]: 396.03973739380444
            mpm, kappa[2]: 396.0397373938044723811567530828132717927195817865773552898800605026286
            dpm, kappa[2]: 396.0397373938044723811567530828132717927195817865773552898800605026286
            gpm, kappa[2]: 396.0397373938044723811567530828132717927195817865773552898800605026286069
            apm, kappa[2]: [396.0397373938044723811567530828132717927195817865773552898800605026286 +/- 1.19e-68]

            fpm, kappa[3]: 3265767.644070672
            mpm, kappa[3]: 3265767.644070671638839545742436166114644205862231210475498503313388152
            dpm, kappa[3]: 3265767.644070671638839545742436166114644205862231210475498503313388152
            gpm, kappa[3]: 3265767.644070671638839545742436166114644205862231210475498503313388152333
            apm, kappa[3]: [3265767.644070671638839545742436166114644205862231210475498503313388152 +/- 4.10e-64]

            fpm, kappa[4]: 1446221067028.9258
            mpm, kappa[4]: 1446221067028.925829476611809340794661857808422657652859810152599641079
            dpm, kappa[4]: 1446221067028.925829476611809340794661857808422657652859810152599641079
            gpm, kappa[4]: 1446221067028.925829476611809340794661857808422657652859810152599641078749
            apm, kappa[4]: [1446221067028.925829476611809340794661857808422657652859810152599641079 +/- 2.92e-58]






