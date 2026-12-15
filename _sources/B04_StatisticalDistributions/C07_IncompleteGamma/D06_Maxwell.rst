

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_maxwell: 

Maxwell Distribution
===============================================================================


The Maxwell distribution is b continuous probability distribution with scale `b > 0`, and the support interval `(0,+\infty)`.

See also Wikipedia :cite:p:`WikipediaDis47`, MathWorld :cite:p:`WolframDis47`, :cite:t:`CharfunDis47`, :cite:t:`Ehrhardt2018` (3.9.20).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell.cs>`__. 



|cr|

.. _Ctx_MaxwellPdf:

.. method:: math53.maxwell_pdf(b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Maxwell distribution:

    .. math:: \text{pdf}(x) = \sqrt{\frac{2}{\pi}} \frac{x^2}{b^3} \exp\left( -\frac{x^2}{2b^2} \right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; x = 3.6
        >>> print('math53:', math53.chi2_pdf(b, x))
        >>> print(' dreal:', dreal.dist_maxwell(b).pdf(x))
        >>> print('   fpm:', fpm.dist_maxwell(b).pdf(x))
            math53: 0.10173987362243803
             dreal: 0.101739873622438
               fpm: 0.101739873622438



|cr|

.. _Ctx_MaxwellCdf:

.. method:: math53.maxwell_cdf(b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Maxwell distribution:

    .. math:: \text{cdf}(x) = P\left( \frac{3}{2}, \frac{x^2}{2b^2} \right).

    Here `P(\cdot)` denotes the lower regularized incomplete gamma function (:ref:`RealGammaP <rst_mpm_gamma_p>`).


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; x = 3.6
        >>> print('math53:', math53.chi_cdf(b, x))
        >>> print('math53:', dreal.dist_maxwell(b).cdf(x))
        >>> print('   fpm:', fpm.dist_maxwell(b).cdf(x))
            math53: 0.9466198994006275
             dreal: 0.9466198994006275
               fpm: 0.9466198994006266



|cr|

.. _Ctx_MaxwellQtf:

.. method:: math53.maxwell_qtf(b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Maxwell distribution:

    .. math:: \text{qtf}(q) =  b \sqrt{2 P^{-1}\left(\frac{3}{2}, q\right)}.

    Here `P^{-1}(\cdot)` denotes the inverse of the lower regularized incomplete gamma function (:ref:`RealGammaPInv <rst_mpm_real_gamma_p_inv>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; q = 0.9;
        >>> print('math53:', math53.chi2_qtf(b, q))
        >>> print(' dreal:', dreal.dist_maxwell(b).qtf(q))
        >>> print('   fpm:', fpm.dist_maxwell(b).qtf(q))
            math53: 3.250361024052228
             dreal: 3.250361024052228
               fpm: 3.25036102405223




|cr|


.. py:class:: ctx.dist_maxwell(b)

    Returns an instance of the ``dist_maxwell`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_maxwell = mpm.dist_maxwell(b=1) # create b Maxwell distribution with scale parameter b=1
        >>> dist_maxwell.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.23992171408209573')




|newpage|

.. method:: dist_maxwell.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of b random variable `X`, following an Maxwell distribution:

    .. math:: \text{pdf}_X(x) = \sqrt{\frac{2}{\pi}} \frac{x^2}{b^3} \exp\left( -\frac{x^2}{2b^2} \right).

    The following function from `D06_Maxwell.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell.py>`__ produces b plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', b = [1, 5, 12], xlim = [0.0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell/dreal_dist_maxwell_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 1.3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).pdf(x)))
            fpm:  0.117532043807885
            mpm:  0.11753204380788523843216729099605425484503283920598327925373710961602405251752944
            dpm:  0.11753204380788523843216729099605425484503283920598327925373710961602405251752944
            gpm:  0.1175320438078852384321672909960542548450328392059832792537371096160240525175294399
            apm: [0.11753204380788523843216729099605425484503283920598327925373710961602405251752944 +/- 2.76e-81]
          sreal:  0.1175321
          dreal:  0.117532043807885
          ereal:  0.11753204380788523845
          qreal:  0.117532043807885238432167290996054
          oreal:  0.11753204380788523843216729099605425484503283920598327925373710961602405
          mreal:  0.11753204380788523843216729099605425484503283920598327925373710961602405251752944




|newpage|


.. method:: dist_maxwell.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of b random variable `X`, following an Maxwell distribution:

    .. math:: \text{cdf}_X(x) = P\left( \frac{3}{2}, \frac{x^2}{2b^2} \right).


    The following function from `D06_Maxwell.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell.py>`__ produces b plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', b = [1, 5, 12], xlim = [0.0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell/dreal_dist_maxwell_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 1.3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).cdf(x)))
            fpm:  0.0245390761713101
            mpm:  0.024539076171311772692984816859581684639171166612426068947836097076115185406780758
            dpm:  0.024539076171311772692984816859581684639171166612426068947836097076115185406780759
            gpm:  0.02453907617131177269298481685958168463917116661242606894783609707611518540678075799
            apm: [0.02453907617131177269298481685958168463917116661242606894783609707611518540678076 +/- 2.92e-81]
          sreal:  0.02453908
          dreal:  0.0245390761713118
          ereal:  0.024539076171311772704
          qreal:  0.0245390761713117726929848168595817
          oreal:  0.024539076171311772692984816859581684639171166612426068947836097076115186
          mreal:  0.024539076171311772692984816859581684639171166612426068947836097076115185406780758




|newpage|

.. method:: dist_maxwell.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of b random variable `X`, following an Maxwell distribution:

    .. math:: \text{sf}_X(x)  = Q\left( \frac{3}{2}, \frac{x^2}{2b^2} \right).


    The following function from `D06_Maxwell.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell.py>`__ produces b plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', b = [1, 5, 12], xlim = [0.0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell/dreal_dist_maxwell_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> b = 1.3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).sf(x)))
            fpm:  0.97546092382869
            mpm:  0.97546092382868822730701518314041831536082883338757393105216390292388481459321924
            dpm:  0.97546092382868822730701518314041831536082883338757393105216390292388481459321924
            gpm:  0.9754609238286882273070151831404183153608288333875739310521639029238848145932192403
            apm: [0.97546092382868822730701518314041831536082883338757393105216390292388481459321924 +/- 3.14e-81]
          sreal:  0.9754609
          dreal:  0.975460923828688
          ereal:  0.97546092382868822729
          qreal:  0.975460923828688227307015183140418
          oreal:  0.97546092382868822730701518314041831536082883338757393105216390292388482
          mreal:  0.97546092382868822730701518314041831536082883338757393105216390292388481459321924




|newpage|

.. method:: dist_maxwell.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of b random variable `X`, following b Maxwell distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D06_Maxwell.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell.py>`__ produces b plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', b = [1, 5, 12], xlim = [0.0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell/dreal_dist_maxwell_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).hf(x)))
            fpm:  0.120488725828782
            mpm:  0.12048872582878202063521610134217590531676455899582167500992106355275310734623072
            dpm:  0.12048872582878202063521610134217590531676455899582167500992106355275310734623072
            gpm:  0.1204887258287820206352161013421759053167645589958216750099210635527531073462307171
            apm: [0.12048872582878202063521610134217590531676455899582167500992106355275310734623072 +/- 6.11e-81]
          sreal:  0.1204887
          dreal:  0.120488725828782
          ereal:  0.12048872582878202065
          qreal:  0.120488725828782020635216101342176
          oreal:  0.12048872582878202063521610134217590531676455899582167500992106355275311
          mreal:  0.12048872582878202063521610134217590531676455899582167500992106355275310734623071




|newpage|

.. method:: dist_maxwell.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of b random variable `X`, following b Maxwell distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D06_Maxwell.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell.py>`__ produces b plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', b = [1, 5, 12], xlim = [0.0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell/dreal_dist_maxwell_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).chf(x)))
            fpm:  0.0248451773033684
            mpm:  0.024845177303370067600883083708694093668928697426786275301078735723656630316510554
            dpm:  0.024845177303370067600883083708694093668928697426786275301078735723656630316510539
            gpm:  0.02484517730337006760088308370869409366892869742678627530107873572365663031651055566
            apm: [0.02484517730337006760088308370869409366892869742678627530107873572365663031651055 +/- 6.46e-81]
          sreal:  0.02484515
          dreal:  0.0248451773033703
          ereal:  0.024845177303370067617
          qreal:  0.024845177303370067600883083708694
          oreal:  0.024845177303370067600883083708694093668928697426786275301078735723656624
          mreal:  0.024845177303370067600883083708694093668928697426786275301078735723656630316510556






|newpage|

.. method:: dist_maxwell.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of b random variable `X`, following an Maxwell distribution:

    .. math:: \text{qtf}_X(q) =  b \sqrt{2 P^{-1}\left(\frac{3}{2}, q\right)}.


    The following function from `D06_Maxwell.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell.py>`__ produces b plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', b = [1, 5, 12], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell/dreal_dist_maxwell_qtf  .*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 1.3; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).qtf(q)))
            fpm:  3.25036102405223
            mpm:  3.2503610240522276792344863102518951787625176737779555428330720512631111627111579
            dpm:  3.2503610240522276792344863102518951787625176737779555428330720512631111627111578
            gpm:  3.25036102405222767923448631025189517876251767377795554283307205126311116271115789
            apm: [3.2503610240522276792344863102518951787625176737779555428330720512631111627111579 +/- 3.94e-80]
          sreal:  3.250361
          dreal:  3.25036102405223
          ereal:  3.2503610240522276789
          qreal:  3.2503610240522276792344863102519
          oreal:  3.2503610240522276792344863102518951787625176737779555428330720512631112
          mreal:  3.2503610240522276792344863102518951787625176737779555428330720512631111627111579




|newpage|

.. method:: dist_maxwell.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of b random variable `X`, following an Maxwell distribution:

    .. math:: \text{isf}_X(q) =  b \sqrt{2 Q^{-1}\left(\frac{3}{2}, q\right)}.


    The following function from `D06_Maxwell.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell.py>`__ produces b plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', b = [1, 5, 12], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell/dreal_dist_maxwell_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 1.3; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).isf(q)))
            fpm:  0.993776983192034
            mpm:  0.993776983192033736140498536840691159378415669464954589298195584065551187021382
            dpm:  0.99377698319203373614049853684069115937841566946495458929819558406555118702138199
            gpm:  0.9937769831920337361404985368406911593784156694649545892981955840655511870213819996
            apm: [0.99377698319203373614049853684069115937841566946495458929819558406555118702138200 +/- 8.49e-81]
          sreal:  0.9937772
          dreal:  0.993776983192033
          ereal:  0.9937769831920337365
          qreal:  0.99377698319203373614049853684069
          oreal:  0.99377698319203373614049853684069115937841566946495458929819558406555121
          mreal:  0.99377698319203373614049853684069115937841566946495458929819558406555118702138205





|newpage|

.. method:: dist_maxwell.mode()

    Returns the mode of b random variable `X`, following b Maxwell distribution. Since the Maxwell distribution is skewed, the mode is unique:

    .. math:: \text{mode}_X = \sqrt{2} a


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).mode()))
            fpm:  1.83847763108502
            mpm:  1.8384776310850235634421953414726075021405734379900324951296836593879522220007392
            dpm:  1.8384776310850235634421953414726075021405734379900324951296836593879522220007391
            gpm:  1.838477631085023563442195341472607502140573437990032495129683659387952222000739152
            apm: [1.8384776310850235634421953414726075021405734379900324951296836593879522220007391 +/- 5.33e-80]
          sreal:  1.838477
          dreal:  1.83847763108502
          ereal:  1.8384776310850235633
          qreal:  1.83847763108502356344219534147261
          oreal:  1.8384776310850235634421953414726075021405734379900324951296836593879522
          mreal:  1.8384776310850235634421953414726075021405734379900324951296836593879522220007392



|cr|

.. method:: dist_maxwell.median()

    Returns the median of b random variable `X`, following b Maxwell distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).median()))
            fpm:  1.99962393079157
            mpm:  1.9996239307915680347825715514537735427682390559142606310912226370587209894280189
            dpm:  1.9996239307915680347825715514537735427682390559142606310912226370587209894280189
            gpm:  1.999623930791568034782571551453773542768239055914260631091222637058720989428018899
            apm: [1.9996239307915680347825715514537735427682390559142606310912226370587209894280189 +/- 1.90e-80]
          sreal:  1.999624
          dreal:  1.99962393079157
          ereal:  1.9996239307915680348
          qreal:  1.99962393079156803478257155145377
          oreal:  1.999623930791568034782571551453773542768239055914260631091222637058721
          mreal:  1.9996239307915680347825715514537735427682390559142606310912226370587209894280189



|cr|

.. method:: dist_maxwell.mean()

    Returns the mean of b random variable `X`, following b Maxwell distribution:

    .. math:: \text{mean}_X = 2a \sqrt{\frac{2}{\pi}}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).mean()))
            fpm:  2.07449985808745
            mpm:  2.0744998580874499252877195116587857160744648820576602198628143142874212146763696
            dpm:  2.0744998580874499252877195116587857160744648820576602198628143142874212146763695
            gpm:  2.074499858087449925287719511658785716074464882057660219862814314287421214676369561
            apm: [2.0744998580874499252877195116587857160744648820576602198628143142874212146763696 +/- 6.00e-80]
          sreal:  2.0745
          dreal:  2.07449985808745
          ereal:  2.0744998580874499253
          qreal:  2.07449985808744992528771951165879
          oreal:  2.0744998580874499252877195116587857160744648820576602198628143142874212
          mreal:  2.0744998580874499252877195116587857160744648820576602198628143142874212146763696



|cr|

.. method:: dist_maxwell.variance()

    Returns the variance of b random variable `X`, following b Maxwell distribution:


    .. math:: \text{variance}_X = \frac{3\pi - 8}{\pi} a^2


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).variance()))
            fpm:  0.766450338795149
            mpm:  0.76645033879515012080938303840721165058821117917805762586307501664743059197051449
            dpm:  0.7664503387951501208093830384072116505882111791780576258630750166474305919705145
            gpm:  0.7664503387951501208093830384072116505882111791780576258630750166474305919705144885
            apm: [0.766450338795150120809383038407211650588211179178057625863075016647430591970514 +/- 6.24e-79]
          sreal:  0.7664503
          dreal:  0.766450338795146
          ereal:  0.76645033879515012088
          qreal:  0.766450338795150120809383038407212
          oreal:  0.7664503387951501208093830384072116505882111791780576258630750166474306
          mreal:  0.76645033879515012080938303840721165058821117917805762586307501664743059197051451



|cr|

.. method:: dist_maxwell.stdev()

    Returns the standard deviation of b random variable `X`, following b Maxwell distribution:

    .. math:: \text{stdev}_X = \sigma_X = \sqrt{\text{variance}_X}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).stdev()))
            fpm:  0.875471495135706
            mpm:  0.8754714951357069288652091795776770014447189330064663954544513282525513300628547
            dpm:  0.87547149513570692886520917957767700144471893300646639545445132825255133006285470
            gpm:  0.8754714951357069288652091795776770014447189330064663954544513282525513300628546952
            apm: [0.8754714951357069288652091795776770014447189330064663954544513282525513300628547 +/- 8.40e-80]
          sreal:  0.8754715
          dreal:  0.875471495135705
          ereal:  0.87547149513570692893
          qreal:  0.875471495135706928865209179577677
          oreal:  0.87547149513570692886520917957767700144471893300646639545445132825255133
          mreal:  0.8754714951357069288652091795776770014447189330064663954544513282525513300628547



|cr|

.. method:: dist_maxwell.skewness()

    Returns the skewness of b random variable `X`, following b Maxwell distribution:

    .. math:: \text{skewness}_X = \frac{2 \sqrt{2}(16-5\pi)}{(3\pi - 8)^{3/2}}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).skewness()))
            fpm:  0.485692828049599
            mpm:  0.48569282804959080866388252675094370359426688934292201316935899452182318721375942
            dpm:  0.48569282804959080866388252675094370359426688934292201316935899452182318721375939
            gpm:  0.4856928280495908086638825267509437035942668893429220131693589945218231872137594164
            apm: [0.48569282804959080866388252675094370359426688934292201316935899452182318721376 +/- 2.16e-78]
          sreal:  0.4856917
          dreal:  0.485692828049623
          ereal:  0.4856928280495908084
          qreal:  0.485692828049590808663882526750945
          oreal:  0.48569282804959080866388252675094370359426688934292201316935899452182307
          mreal:  0.48569282804959080866388252675094370359426688934292201316935899452182318721375949


|cr|

.. method:: dist_maxwell.kurtosis()

    Returns the kurtosis of b random variable `X`, following b Maxwell distribution:

    .. math:: \text{kurtosis}_X = 3 + \frac{4(-96+40\pi-3\pi^2)}{(3\pi - 8)^2}



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).kurtosis()))
            fpm:  3.10816384281627
            mpm:  3.108163842816294146949837616176363038967847522010188507211755322907888152610213
            dpm:  3.1081638428162941469498376161763630389678475220101885072117553229078881526102147
            gpm:  3.108163842816294146949837616176363038967847522010188507211755322907888152610213008
            apm: [3.1081638428162941469498376161763630389678475220101885072117553229078881526102 +/- 2.96e-77]
          sreal:  3.108172
          dreal:  3.10816384281615
          ereal:  3.1081638428162941458
          qreal:  3.10816384281629414694983761617636
          oreal:  3.108163842816294146949837616176363038967847522010188507211755322907889
          mreal:  3.1081638428162941469498376161763630389678475220101885072117553229078881526102123


|cr|

.. method:: dist_maxwell.kurtosis_excess()

    Returns the excess kurtosis of b random variable `X`, following b Maxwell distribution:

    .. math:: \text{KurtosisExcess}_X =  \frac{4(-96+40\pi-3\pi^2)}{(3\pi - 8)^2}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).kurtosis_excess()))
            fpm:  0.108163842816271
            mpm:  0.10816384281629414694983761617636303896784752201018850721175532290788815261021301
            dpm:  0.10816384281629414694983761617636303896784752201018850721175532290788815261021468
            gpm:  0.1081638428162941469498376161763630389678475220101885072117553229078881526102130075
            apm: [0.1081638428162941469498376161763630389678475220101885072117553229078881526102 +/- 2.96e-77]
          sreal:  0.1081724
          dreal:  0.10816384281615
          ereal:  0.10816384281629414576
          qreal:  0.108163842816294146949837616176358
          oreal:  0.10816384281629414694983761617636303896784752201018850721175532290788904
          mreal:  0.10816384281629414694983761617636303896784752201018850721175532290788815261021225


|cr|

.. method:: dist_maxwell.support_lower_endpoint()

    Returns the lower endpoint of the support of b random variable `X`, following b Maxwell distribution:

    .. math:: \text{SupportLowerEndpoint}_X = 0



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).support_lower_endpoint()))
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

.. method:: dist_maxwell.support_upper_endpoint()

    Returns the upper endpoint of the support of b random variable `X`, following b Maxwell distribution:

    .. math:: \text{SupportUpperEndpoint}_X = \text{ctx.maxvalue()}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).support_upper_endpoint()))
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

.. method:: dist_maxwell.range_lower_endpoint()

    Returns the lower endpoint of the range of b random variable `X`, following b Maxwell distribution:

    .. math:: \text{RangeLowerEndpoint}_X = 0


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).range_lower_endpoint()))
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

.. method:: dist_maxwell.range_upper_endpoint()

    Returns the upper endpoint of the range of b random variable `X`, following b Maxwell distribution:

    .. math:: \text{RangeUpperEndpoint}_X =  +\infty


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> b = 1.3; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).range_upper_endpoint()))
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

.. method:: dist_maxwell.c_x(t)

    Returns `C_X(t)`, the characteristic function of b random variable `X`, following an Maxwell distribution:

    .. math::  C_X(t) = (1-b^2t^2) e^{-b^2 t^2 /2} \left[ 1+ i \operatorname{erfi}\left(\frac{at}{\sqrt{2}}\right) \right] + i \sqrt{\frac{2}{\pi}} at,     

    where `\operatorname{erfi}(\cdot)` denotes the imaginary error function.


    The following function from `D06_Maxwell.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell.py>`__ produces b plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', b = [12], tlim = [-5.0, 5.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell/fpm_dist_maxwell_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 1.3; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_maxwell(b).c_x(t)))
            fpm:  (-0.186061191208721, 0.710542783484283)
            mpm:  (-0.186061191208721375329809023338, 0.710542783484282612339642247489)
            dpm:  (-0.186061191208721375329809023337, 0.710542783484282612339642247490)
            gpm:  (-0.186061191208721375329809023337549, 0.710542783484282612339642247489237)
            apm: ([-0.18606119120872137532980902334 +/- 3.39e-30], [0.71054278348428261233964224749 +/- 2.87e-30])




|newpage|

.. method:: dist_maxwell.m_x(t)

    Returns `M_X(t)`, the moment generating function of b random variable `X`, following an Maxwell distribution:


    .. math::  M_X(t) = \sqrt{\frac{2}{\pi}} at + 2 (1+b^2 t^2) \, e^{b^2 t^2 /2} \, \Phi(at) ,     

    where `\Phi(\cdot)` denotes the standard normal cumulative distribution function.


    The following function from `D06_Maxwell.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell.py>`__ produces b plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', b = [1, 5, 12], tlim = [-2, 0.5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell/fpm_dist_maxwell_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 1.3; t = 0.9; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).m_x(t)))
            fpm:  9.19044761056177
            mpm:  9.1904476105617666627526128588479806248192339037569235473603989702661547009544618
            dpm:  9.1904476105617666627526128588479806248192339037569235473603989702661547009544619
            gpm:  9.190447610561766662752612858847980624819233903756923547360398970266154700954461812
            apm: [9.190447610561766662752612858847980624819233903756923547360398970266154700954462 +/- 5.17e-79]




|newpage|

.. method:: dist_maxwell.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of b random variable `X`, following an Maxwell distribution:

    .. math:: K_X(t) = \log \left(M_X(t) \right).


    The following function from `D06_Maxwell.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell  .py>`__ produces b plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', b = [1, 5, 12], tlim = [-2, 0.5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D06_Maxwell/fpm_dist_maxwell_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 1.3; t = 0.9; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_maxwell(b).k_x(t)))
            fpm:  2.21816464144501
            mpm:  2.2181646414450060860028817642177348040546931276503899924580894089077903855565851
            dpm:  2.2181646414450060860028817642177348040546931276503899924580894089077903855565851
            gpm:  2.218164641445006086002881764217734804054693127650389992458089408907790385556585066
            apm: [2.2181646414450060860028817642177348040546931276503899924580894089077903855565850 +/- 7.26e-80]








|newpage|

.. method:: dist_maxwell.moments(k)

    Returns the first `j` central moments, `\mu_j, j = 1 \ldots k`, of b random variable `X`, following an Maxwell distribution (Wikipedia). The raw moments are given by:


    .. math::  

        \mu_{X}(r) = \begin{cases}
        \sqrt{\frac{2}{\pi}} k! \alpha^{2k-1} & \text{for } b=2k-1,\\
        (b+1)!! \alpha^b &  \text{for } b \text{ even},
        \end{cases} 


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 1.3; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_maxwell(b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 2.0744998580874503
            mpm, mu[1]: 2.0744998580874499252877195116587857160744648820576602198628143142874212146763696
            dpm, mu[1]: 2.0744998580874499252877195116587857160744648820576602198628143142874212146763695
            gpm, mu[1]: 2.074499858087449925287719511658785716074464882057660219862814314287421214676369561
            apm, mu[1]: [2.0744998580874499252877195116587857160744648820576602198628143142874212146763696 +/- 6.00e-80]

            fpm, mu[2]: 5.07
            mpm, mu[2]: 5.07
            dpm, mu[2]: 5.0699999999999999999999999999999999999999999999999999999999999999999999999999998
            gpm, mu[2]: 5.070000000000000000000000000000000000000000000000000000000000000000000000000000004
            apm, mu[2]: [5.0700000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 7.78e-80]

            fpm, mu[3]: 14.023619040671164
            mpm, mu[3]: 14.023619040671161494944983898813391440663382602709783086272624764582967411212258
            dpm, mu[3]: 14.023619040671161494944983898813391440663382602709783086272624764582967411212258
            gpm, mu[3]: 14.02361904067116149494498389881339144066338260270978308627262476458296741121225825
            apm, mu[3]: [14.023619040671161494944983898813391440663382602709783086272624764582967411212258 +/- 3.19e-79]

            fpm, mu[4]: 42.84150000000001
            mpm, mu[4]: 42.8415
            dpm, mu[4]: 42.841499999999999999999999999999999999999999999999999999999999999999999999999999
            gpm, mu[4]: 42.84150000000000000000000000000000000000000000000000000000000000000000000000000004
            apm, mu[4]: [42.841500000000000000000000000000000000000000000000000000000000000000000000000000 +/- 9.28e-79]



|newpage|

.. method:: dist_maxwell.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of b random variable `X`, following an Maxwell distribution. The cumulants are calculated from the moments.



    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> b = 1.3; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_maxwell(b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 2.0744998580874503
            mpm, kappa[1]: 2.0744998580874499252877195116587857160744648820576602198628143142874212146763696
            dpm, kappa[1]: 2.0744998580874499252877195116587857160744648820576602198628143142874212146763695
            gpm, kappa[1]: 2.074499858087449925287719511658785716074464882057660219862814314287421214676369561
            apm, kappa[1]: [2.0744998580874499252877195116587857160744648820576602198628143142874212146763696 +/- 6.00e-80]

            fpm, kappa[2]: 0.7664503387951491
            mpm, kappa[2]: 0.76645033879515012080938303840721165058821117917805762586307501664743059197051449
            dpm, kappa[2]: 0.7664503387951501208093830384072116505882111791780576258630750166474305919705145
            gpm, kappa[2]: 0.7664503387951501208093830384072116505882111791780576258630750166474305919705144885
            apm, kappa[2]: [0.766450338795150120809383038407211650588211179178057625863075016647430591970514 +/- 6.24e-79]

            fpm, kappa[3]: 0.3259025220445615
            mpm, kappa[3]: 0.32590252204455669059198368698186374309440908717643376057744481475688963960636601
            dpm, kappa[3]: 0.325902522044556690591983686981863743094409087176433760577444814756889639606366
            gpm, kappa[3]: 0.3259025220445566905919836869818637430944090871764337605774448147568896396063660111
            apm, kappa[3]: [0.32590252204455669059198368698186374309440908717643376057744481475688963960637 +/- 4.96e-78]

            fpm, kappa[4]: 0.06354042998564324
            mpm, kappa[4]: 0.063540429985656852631025510487852171818649148682758873177585336024871291784203018
            dpm, kappa[4]: 0.063540429985656852631025510487852171818649148682758873177585336024871291784204
            gpm, kappa[4]: 0.06354042998565685263102551048785217181864914868275887317758533602487129178420301776
            apm, kappa[4]: [0.0635404299856568526310255104878521718186491486827588731775853360248712917842 +/- 1.28e-77]






