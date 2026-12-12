

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_kumaraswamy: 

Kumaraswamy distribution
-------------------------------------------------------------------------------

The Kumaraswamy distribution is a continuous probability distribution with shape parameters `a > 0`, `b > 0`, and the support interval `(0, 1)`.

See also  Wikipedia :cite:p:`WikipediaDis50`, MathWorld :cite:p:`WolframDis50`, :cite:t:`Ehrhardt2018` (3.9.13).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy.cs>`__. 



|cr|

.. _Ctx_KumaraswamyPdf:

.. method:: math53.kumaraswamy_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Kumaraswamy distribution:

    .. math:: \text{pdf}(x) = a b x^{a-1}{(1-x^{a})}^{b-1} = a b x^{a-1} \cdot (-\text{powm1}(x,a))^{b-1}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; x = 0.6
        >>> print('math53:', math53.kumaraswamy_pdf(a,b,x))
        >>> print(' dreal:', dreal.dist_kumaraswamy(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_kumaraswamy(a, b).pdf(x))
            math53: 0.37325394695642183
             dreal: 0.3732539469564219
               fpm: 0.373253946956422



|cr|

.. _Ctx_KumaraswamyCdf:

.. method:: math53.kumaraswamy_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Kumaraswamy distribution:

    .. math:: \text{cdf}(x) = 1 - (1-x^{a})^{b} = -\text{powm1}(-\text{powm1}(x,a), b).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; x = 0.6;
        >>> print('math53:', math53.kumaraswamy_cdf(a,b,x))
        >>> print(' dreal:', dreal.dist_kumaraswamy(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_kumaraswamy(a, b).cdf(x))
            math53: 0.9808541403534349
             dreal: 0.9808541403534349
               fpm: 0.980854140353435



|cr|

.. _Ctx_KumaraswamyQtf:

.. method:: math53.kumaraswamy_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Kumaraswamy distribution:

    .. math:: \text{qtf}(q) = (1-(1-q)^{\frac {1}{b}})^{\frac {1}{a}} = \text{pow}(-\text{pow1pm1}(-q, 1/b), 1/a).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; q = 0.9;
        >>> print('math53:', math53.kumaraswamy_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_kumaraswamy(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_kumaraswamy(a, b).qtf(q))
            math53: 0.49602691080138855
             dreal: 0.49602691080138855
               fpm: 0.496026910801389



|cr|


.. py:class:: ctx.dist_kumaraswamy(a, b)

    Returns an instance of the ``dist_kumaraswamy`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_kumaraswamy = mpm.dist_kumaraswamy(a=2, b=3) # create a Kumaraswamy distribution with a=2 and b=3
        >>> dist_kumaraswamy.pdf(x=0.5) # evaluate the pdf at x=0.5
            mpf('0.75')



|newpage|

.. method:: dist_kumaraswamy.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{qtf}(q) = (1-(1-q)^{\frac {1}{b}})^{\frac {1}{a}} = \text{pow}(-\text{pow1pm1}(-q, 1/b), 1/a).


    The following function from `D06_Kumaraswamy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [2, 8, 16], b = [13, 16, 25],  xlim = [0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy/dreal_dist_kumaraswamy_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).pdf(x)))
            fpm:  0.373253946956422
            mpm:  0.37325394695642197760480751592304407850822332390162219714306736790135042426418266
            dpm:  0.37325394695642197760480751592304407850822332390162219714306736790135042426418267
            gpm:  0.373253946956421977604807515923044078508223323901622197143067367901350424264182659
            apm: [0.3732539469564219776048075159230440785082233239016221971430673679013504242641827 +/- 7.79e-80]
          sreal:  0.3732537
          dreal:  0.373253946956422
          ereal:  0.37325394695642197745
          qreal:  0.373253946956421977604807515923044
          oreal:  0.37325394695642197760480751592304407850822332390162219714306736790135037
          mreal:  0.37325394695642197760480751592304407850822332390162219714306736790135042426418265




|newpage|


.. method:: dist_kumaraswamy.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{cdf}_X(x) = 1 - (1-x^{a})^{b} = -\text{powm1}(-\text{powm1}(x,a), b).


    The following function from `D06_Kumaraswamy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [2, 8, 16], b = [13, 16, 25],  xlim = [0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy/dreal_dist_kumaraswamy_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).cdf(x)))
            fpm:  0.980854140353435
            mpm:  0.98085414035343483668949164082882419781188280238517540617905740116428917450777342
            dpm:  0.98085414035343483668949164082882419781188280238517540617905740116428917450777342
            gpm:  0.980854140353434836689491640828824197811882802385175406179057401164289174507773421
            apm: [0.98085414035343483668949164082882419781188280238517540617905740116428917450777342 +/- 3.57e-81]
          sreal:  0.9808542
          dreal:  0.980854140353435
          ereal:  0.98085414035343483673
          qreal:  0.980854140353434836689491640828824
          oreal:  0.98085414035343483668949164082882419781188280238517540617905740116428918
          mreal:  0.98085414035343483668949164082882419781188280238517540617905740116428917450777342





|newpage|

.. method:: dist_kumaraswamy.sf(x)

    Returns `\text{sf}_X(x)`, the survival function function (sf) of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{sf}_X(x) = (1-x^{a})^{b} =  \text{pow}(-\text{powm1}(x,a), b).


    The following function from `D06_Kumaraswamy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [2, 8, 16], b = [13, 16, 25],  xlim = [0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy/dreal_dist_kumaraswamy_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).sf(x)))
            fpm:  0.0191458596465652
            mpm:  0.019145859646565163310508359171175802188117197614824593820942598835710825492226579
            dpm:  0.019145859646565163310508359171175802188117197614824593820942598835710825492226579
            gpm:  0.01914585964656516331050835917117580218811719761482459382094259883571082549222657899
            apm: [0.01914585964656516331050835917117580218811719761482459382094259883571082549222658 +/- 2.81e-81]
          sreal:  0.01914584
          dreal:  0.0191458596465652
          ereal:  0.0191458596465651633
          qreal:  0.0191458596465651633105083591711758
          oreal:  0.019145859646565163310508359171175802188117197614824593820942598835710822
          mreal:  0.019145859646565163310508359171175802188117197614824593820942598835710825492226579





|newpage|

.. method:: dist_kumaraswamy.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D06_Kumaraswamy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [2, 8, 16], b = [13, 16, 25],  xlim = [0, 1],  ylim = [0, 100])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy/dreal_dist_kumaraswamy_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).chf(x)))
            fpm:  19.495282731971
            mpm:  19.495282731970987262752356654677861063631490490770813129459677275971486406717594
            dpm:  19.495282731970987262752356654677861063631490490770813129459677275971486406717595
            gpm:  19.49528273197098726275235665467786106363149049077081312945967727597148640671759401
            apm: [19.49528273197098726275235665467786106363149049077081312945967727597148640671759 +/- 7.10e-78]
          sreal:  19.49529
          dreal:  19.495282731971
          ereal:  19.495282731970987265
          qreal:  19.4952827319709872627523566546779
          oreal:  19.495282731970987262752356654677861063631490490770813129459677275971488
          mreal:  19.495282731970987262752356654677861063631490490770813129459677275971486406717594




|newpage|

.. method:: dist_kumaraswamy.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D06_Kumaraswamy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [2, 8, 16], b = [13, 16, 25],  xlim = [0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy/dreal_dist_kumaraswamy_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).chf(x)))
            fpm:  3.95566879317715
            mpm:  3.9556687931771484305694194460089843908351657337214535108934535421653479840213039
            dpm:  3.9556687931771484305694194460089843908351657337214535108934535421653479840213039
            gpm:  3.955668793177148430569419446008984390835165733721453510893453542165347984021303915
            apm: [3.955668793177148430569419446008984390835165733721453510893453542165347984021304 +/- 1.57e-79]
          sreal:  3.95567
          dreal:  3.95566879317715
          ereal:  3.9556687931771484313
          qreal:  3.95566879317714843056941944600898
          oreal:  3.9556687931771484305694194460089843908351657337214535108934535421653482
          mreal:  3.9556687931771484305694194460089843908351657337214535108934535421653479840213039




|newpage|

.. method:: dist_kumaraswamy.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function function (qtf) of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{qtf}_X(q) = (1-(1-q)^{\frac {1}{b}})^{\frac {1}{a}} = \text{pow}(-\text{pow1pm1}(-q, 1/b), 1/a).


    The following function from `D06_Kumaraswamy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [2, 8, 16], b = [13, 16, 25],  xlim = [0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy/dreal_dist_kumaraswamy_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).qtf(q)))
            fpm:  0.496026910801389
            mpm:  0.49602691080138854647857411886708385848893256316407367237629927686952220527638105
            dpm:  0.49602691080138854647857411886708385848893256316407367237629927686952220527638105
            gpm:  0.4960269108013885464785741188670838584889325631640736723762992768695222052763810477
            apm: [0.49602691080138854647857411886708385848893256316407367237629927686952220527638105 +/- 7.05e-81]
          sreal:  0.4960269
          dreal:  0.496026910801389
          ereal:  0.49602691080138854645
          qreal:  0.496026910801388546478574118867084
          oreal:  0.49602691080138854647857411886708385848893256316407367237629927686952221
          mreal:  0.49602691080138854647857411886708385848893256316407367237629927686952220527638105




|newpage|

.. method:: dist_kumaraswamy.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function function (isf) of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{isf}_X(q)  = (1-q^{\frac {1}{b}})^{\frac {1}{a}} = \text{pow}(-\text{powm1}(q, 1/b), 1/a).


    The following function from `D06_Kumaraswamy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [2, 8, 16], b = [13, 16, 25],  xlim = [0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy/dreal_dist_kumaraswamy_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).isf(q)))
            fpm:  0.149692910844937
            mpm:  0.14969291084493741257712140454926956843889305640241171867379113627077759752213399
            dpm:  0.14969291084493741257712140454926956843889305640241171867379113627077759752213399
            gpm:  0.1496929108449374125771214045492695684388930564024117186737911362707775975221339858
            apm: [0.14969291084493741257712140454926956843889305640241171867379113627077759752213399 +/- 5.51e-81]
          sreal:  0.1496929
          dreal:  0.149692910844937
          ereal:  0.14969291084493741259
          qreal:  0.14969291084493741257712140454927
          oreal:  0.1496929108449374125771214045492695684388930564024117186737911362707776
          mreal:  0.14969291084493741257712140454926956843889305640241171867379113627077759752213398




|newpage|

.. method:: dist_kumaraswamy.mode()

    Returns the mode of a random variable `X`, following an Kumaraswamy distribution. 

    .. math:: \text{mode}_X = \left( \frac{(a-1)}{a b - 1}\right)^{\frac{1}{a}} \quad \text{for } a \ge 1, b \ge 1, (a,b) \ne (1,1).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).mode()))
            fpm:  0.304779782963966
            mpm:  0.30477978296396620258744377949286898283274048519607040364976383159414299992279504
            dpm:  0.30477978296396620258744377949286898283274048519607040364976383159414299992279504
            gpm:  0.3047797829639662025874437794928689828327404851960704036497638315941429999227950381
            apm: [0.30477978296396620258744377949286898283274048519607040364976383159414299992279504 +/- 4.03e-81]
          sreal:  0.3047798
          dreal:  0.304779782963966
          ereal:  0.30477978296396620258
          qreal:  0.304779782963966202587443779492869
          oreal:  0.304779782963966202587443779492868982832740485196070403649763831594143
          mreal:  0.30477978296396620258744377949286898283274048519607040364976383159414299992279504



|cr|

.. method:: dist_kumaraswamy.median()

    Returns the median of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).median()))
            fpm:  0.314966298013144
            mpm:  0.31496629801314385906261811564287632286992113973751877277281113672793390874923549
            dpm:  0.31496629801314385906261811564287632286992113973751877277281113672793390874923549
            gpm:  0.3149662980131438590626181156428763228699211397375187727728111367279339087492354863
            apm: [0.31496629801314385906261811564287632286992113973751877277281113672793390874923549 +/- 6.04e-81]
          sreal:  0.3149663
          dreal:  0.314966298013144
          ereal:  0.31496629801314385906
          qreal:  0.314966298013143859062618115642876
          oreal:  0.31496629801314385906261811564287632286992113973751877277281113672793391
          mreal:  0.31496629801314385906261811564287632286992113973751877277281113672793390874923549



|cr|

.. method:: dist_kumaraswamy.mean()

    Returns the mean of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{mean}_X = \mu'_1

    where `\mu'_1` is the first raw moment of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).mean()))
            fpm:  0.319986539858368
            mpm:  0.31998653985836746888284317673183428349939903908219191459606629233897699526867567
            dpm:  0.31998653985836746888284317673183428349939903908219191459606629233897699526867567
            gpm:  0.3199865398583674688828431767318342834993990390821919145960662923389769952686756709
            apm: [0.3199865398583674688828431767318342834993990390821919145960662923389769952686757 +/- 6.47e-80]
          sreal:  0.3199866
          dreal:  0.319986539858368
          ereal:  0.31998653985836746885
          qreal:  0.319986539858367468882843176731834
          oreal:  0.31998653985836746888284317673183428349939903908219191459606629233897701
          mreal:  0.31998653985836746888284317673183428349939903908219191459606629233897699526867567



|cr|

.. method:: dist_kumaraswamy.variance()

    Returns the variance of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{variance}_X = \mu'_2 - (\mu'_1)^2

    where `\mu'_1` and `\mu'_2` are the first and second raw moments of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).variance()))
            fpm:  0.0172670084144423
            mpm:  0.017267008414442388585502754406564693272850054501548518170041680950655724047954568
            dpm:  0.01726700841444238858550275440656469327285005450154851817004168095065572404795457
            gpm:  0.01726700841444238858550275440656469327285005450154851817004168095065572404795456758
            apm: [0.0172670084144423885855027544065646932728500545015485181700416809506557240479546 +/- 8.42e-80]
          sreal:  0.01726701
          dreal:  0.0172670084144425
          ereal:  0.017267008414442388526
          qreal:  0.0172670084144423885855027544065649
          oreal:  0.017267008414442388585502754406564693272850054501548518170041680950655718
          mreal:  0.01726700841444238858550275440656469327285005450154851817004168095065572404795431



|cr|

.. method:: dist_kumaraswamy.stdev()

    Returns the standard deviation of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{stdev}_X = \sigma_X = \sqrt{\text{variance}_X}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).stdev()))
            fpm:  0.131403989339907
            mpm:  0.13140398933990698512952295484242473840925168879854493947718663324600866550766628
            dpm:  0.13140398933990698512952295484242473840925168879854493947718663324600866550766629
            gpm:  0.1314039893399069851295229548424247384092516887985449394771866332460086655076662769
            apm: [0.131403989339906985129522954842424738409251688798544939477186633246008665507666 +/- 4.53e-79]
          sreal:  0.131404
          dreal:  0.131403989339907
          ereal:  0.13140398933990698491
          qreal:  0.131403989339906985129522954842426
          oreal:  0.13140398933990698512952295484242473840925168879854493947718663324600864
          mreal:  0.1314039893399069851295229548424247384092516887985449394771866332460086655076653



|cr|

.. method:: dist_kumaraswamy.skewness()

    Returns the skewness of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{skewness}_X = \frac{\mu'_3 - 3\mu'_1\mu'_2 + 2{\mu'_1}^3}{\sigma_X^3}

    where `\mu'_1`, `\mu'_2`, and `\mu'_3` are the first, second, and third raw moments of the distribution (see below).
    
    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).skewness()))
            fpm:  0.215116702166711
            mpm:  0.21511670216670502348336260276971135627083524781650337469333651387279493645189638
            dpm:  0.21511670216670502348336260276971135627083524781650337469333651387279493645189619
            gpm:  0.2151167021667050234833626027697113562708352478165033746933365138727949364518963823
            apm: [0.2151167021667050234833626027697113562708352478165033746933365138727949364519 +/- 2.78e-77]
          sreal:  0.2151156
          dreal:  0.215116702166611
          ereal:  0.21511670216670506385
          qreal:  0.215116702166705023483362602769677
          oreal:  0.21511670216670502348336260276971135627083524781650337469333651387279606
          mreal:  0.21511670216670502348336260276971135627083524781650337469333651387279493645197384


|cr|

.. method:: dist_kumaraswamy.kurtosis()

    Returns the kurtosis of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{kurtosis}_X = \frac{\mu'_4 - 4\mu'_1\mu'_3 + 6{\mu'_1}^2\mu'_2 - 3{\mu'_1}^4}{\sigma_X^4}

    where `\mu'_1`, `\mu'_2`, `\mu'_3`, and `\mu'_4` are the first, second, third, and fourth raw moments of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).kurtosis()))
            fpm:  2.61395013465981
            mpm:  2.6139501346597778629206421109707934265004973371132990627885397404384547047131701
            dpm:  2.6139501346597778629206421109707934265004973371132990627885397404384547047131657
            gpm:  2.613950134659777862920642110970793426500497337113299062788539740438454704713173103
            apm: [2.613950134659777862920642110970793426500497337113299062788539740438454704713 +/- 4.32e-76]
          sreal:  2.614003
          dreal:  2.61395013466034
          ereal:  2.613950134659777634
          qreal:  2.61395013465977786292064211097071
          oreal:  2.6139501346597778629206421109707934265004973371132990627885397404384467
          mreal:  2.6139501346597778629206421109707934265004973371132990627885397404384547047130048


|cr|

.. method:: dist_kumaraswamy.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{KurtosisExcess}_X =  \sqrt{\text{Kurtosis}_X} - 3

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).kurtosis_excess()))
            fpm:  -0.386049865340195
            mpm:  -0.38604986534022213707935788902920657349950266288670093721146025956154529528682988
            dpm:  -0.38604986534022213707935788902920657349950266288670093721146025956154529528683430
            gpm:  -0.3860498653402221370793578890292065734995026628867009372114602595615452952868268962
            apm: [-0.386049865340222137079357889029206573499502662886700937211460259561545295287 +/- 4.32e-76]
          sreal:  -0.3859966
          dreal:  -0.386049865339661
          ereal:  -0.38604986534022236598
          qreal:  -0.386049865340222137079357889029294
          oreal:  -0.38604986534022213707935788902920657349950266288670093721146025956155331
          mreal:  -0.38604986534022213707935788902920657349950266288670093721146025956154529528699521


|cr|

.. method:: dist_kumaraswamy.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{SupportLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).support_lower_endpoint()))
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

.. method:: dist_kumaraswamy.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{SupportUpperEndpoint}_X = 1

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).support_upper_endpoint()))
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

.. method:: dist_kumaraswamy.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{RangeLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).range_lower_endpoint()))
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

.. method:: dist_kumaraswamy.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: \text{RangeUpperEndpoint}_X = 1

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).range_upper_endpoint()))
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

.. method:: dist_kumaraswamy.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an Kumaraswamy distribution:

    .. math::  C_X(t) =  \int_{0}^{1} e^{itx} \text{pdf}_X(x) \mathrm{d} x.


    The following function from `D06_Kumaraswamy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [5], b = [10.0], tlim = [-30, 30])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy/fpm_dist_kumaraswamy_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_kumaraswamy(a, b).c_x(t)))
            fpm:  (0.996241211393621, 0.0801170322462548)
            mpm:  (0.99624121139362079332011237003545865, 0.080117032246254839958793159671061068)
            dpm:  (0.99624121139362079332011237003545710673956, 0.080117032246254839958793159671067633408625)
            gpm:  (0.99624121139362079332011237003545710679, 0.080117032246254839958793159671067633442)
            apm: ([0.99624121139362079332011237003545865 +/- 4.73e-36], [0.080117032246254839958793159671061067 +/- 5.07e-37])




|newpage|

.. method:: dist_kumaraswamy.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: M_X(t) = \int _{0}^{1}e^{tx}f_{X}(x)\,\mathrm{d} x


    The following function from `D06_Kumaraswamy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [2, 8, 16], b = [13, 16, 25], tlim = [-2, 2])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy/fpm_dist_kumaraswamy_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; t = 0.9; gui.setdps(40)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).m_x(t)))
            fpm:  1.34317620177545
            mpm:  1.343176201775453374487321989265528050292
            dpm:  1.343176201775453374487321989265573580081
            gpm:  1.34317620177545337448732198926557358008069
            apm: [1.343176201775453374487321989265528050292 +/- 3.18e-40]





|newpage|

.. method:: dist_kumaraswamy.k_x(t, k = 0)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an Kumaraswamy distribution:

    .. math:: K_X(t) = \log M_X(t)


    The following function from `D06_Kumaraswamy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [2, 8, 16], b = [13, 16, 25], tlim = [-2, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D06_Kumaraswamy/fpm_dist_kumaraswamy_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 2.5; b = 12.1; t = 0.9; gui.setdps(40)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_kumaraswamy(a, b).k_x(t)))
            fpm:  0.295037109065759
            mpm:  0.2950371090657589813629932831049346902535
            dpm:  0.2950371090657589813629932831049685873619
            gpm:  0.295037109065758981362993283104968587361645
            apm: [0.2950371090657589813629932831049346902535 +/- 3.43e-41]









|newpage|

.. method:: dist_kumaraswamy.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an Kumaraswamy distribution (Wikipedia). The central moments are calculated from the raw moments.


    .. math::  	\mu_{X}(r) = {\frac {b\Gamma (1+n/a)\Gamma (b)}{\Gamma (1+b+n/a)}}=bB(1+n/a,b).



    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_kumaraswamy(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 0.31998653985836756
            mpm, mu[1]: 0.31998653985836746888284317673183428349939903908219191459606629233897699526867567
            dpm, mu[1]: 0.31998653985836746888284317673183428349939903908219191459606629233897699526867567
            gpm, mu[1]: 0.3199865398583674688828431767318342834993990390821919145960662923389769952686756709
            apm, mu[1]: [0.3199865398583674688828431767318342834993990390821919145960662923389769952686757 +/- 6.47e-80]

            fpm, mu[2]: 0.11965839410497298
            mpm, mu[2]: 0.11965839410497298143831983524727340955405936124112462097419669000909361780318438
            dpm, mu[2]: 0.11965839410497298143831983524727340955405936124112462097419669000909361780318438
            gpm, mu[2]: 0.1196583941049729814383198352472734095540593612411246209741966900090936178031843773
            apm, mu[2]: [0.1196583941049729814383198352472734095540593612411246209741966900090936178031844 +/- 3.62e-80]

            fpm, mu[3]: 0.049827585903737086
            mpm, mu[3]: 0.049827585903737100669411280543094219259396760438167166606931393284651997963233778
            dpm, mu[3]: 0.049827585903737100669411280543094219259396760438167166606931393284651997963233779
            gpm, mu[3]: 0.04982758590373710066941128054309421925939676043816716660693139328465199796323377722
            apm, mu[3]: [0.04982758590373710066941128054309421925939676043816716660693139328465199796323378 +/- 9.21e-81]

            fpm, mu[4]: 0.022496030244443237
            mpm, mu[4]: 0.022496030244443239616932613046984696677662151126219251513902693967125339446039951
            dpm, mu[4]: 0.022496030244443239616932613046984696677662151126219251513902693967125339446039951
            gpm, mu[4]: 0.02249603024444323961693261304698469667766215112621925151390269396712533944603995133
            apm, mu[4]: [0.02249603024444323961693261304698469667766215112621925151390269396712533944603995 +/- 3.95e-81]




|newpage|

.. method:: dist_kumaraswamy.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following an Kumaraswamy distribution. The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_kumaraswamy(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 0.31998653985836756
            mpm, kappa[1]: 0.31998653985836746888284317673183428349939903908219191459606629233897699526867567
            dpm, kappa[1]: 0.31998653985836746888284317673183428349939903908219191459606629233897699526867567
            gpm, kappa[1]: 0.3199865398583674688828431767318342834993990390821919145960662923389769952686756709
            apm, kappa[1]: [0.3199865398583674688828431767318342834993990390821919145960662923389769952686757 +/- 6.47e-80]

            fpm, kappa[2]: 0.017267008414442328
            mpm, kappa[2]: 0.017267008414442388585502754406564693272850054501548518170041680950655724047954568
            dpm, kappa[2]: 0.01726700841444238858550275440656469327285005450154851817004168095065572404795457
            gpm, kappa[2]: 0.01726700841444238858550275440656469327285005450154851817004168095065572404795456758
            apm, kappa[2]: [0.0172670084144423885855027544065646932728500545015485181700416809506557240479546 +/- 8.42e-80]

            fpm, kappa[3]: 0.00048808985659246074
            mpm, kappa[3]: 0.00048808985659244907947709294579252270043241665641792453634349751801760828346104332
            dpm, kappa[3]: 0.000488089856592449079477092945792522700432416656417924536343497518017608283461043
            gpm, kappa[3]: 0.000488089856592449079477092945792522700432416656417924536343497518017608283461043319
            apm, kappa[3]: [0.000488089856592449079477092945792522700432416656417924536343497518017608283461 +/- 9.66e-80]

            fpm, kappa[4]: -0.00011510060504980185
            mpm, kappa[4]: -0.00011510060504981082504821444748945673716916919420598109691367218933642197429942265
            dpm, kappa[4]: -0.000115100605049810825048214447489456737169169194205981096913672189336421974299424
            gpm, kappa[4]: -0.000115100605049810825048214447489456737169169194205981096913672189336421974299421761
            apm, kappa[4]: [-0.000115100605049810825048214447489456737169169194205981096913672189336421974299 +/- 5.01e-79]







