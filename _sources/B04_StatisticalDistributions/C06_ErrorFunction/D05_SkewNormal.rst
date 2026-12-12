

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_skewnormal: 

Skew normal Distribution 
===============================================================================

The skew normal distribution is a continuous probability distribution with location `a \in \mathbb{R}`,  scale `b > 0`,  shape `c \in \mathbb{R}`,  and the support interval `(-\infty, +\infty)`.

See also Wikipedia :cite:p:`WikipediaDis45`, MathWorld :cite:p:`WolframDis45`, BoostMath :cite:p:`BoostDis45`, :cite:t:`CharfunDis45`, :cite:t:`Haas2012`.

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D05_SkewNormal.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal.cs>`__. 



|cr|

.. _Ctx_SkewnormalPdf:

.. method:: math53.skewnormal_pdf(a, b, c, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the skew normal distribution:

    .. math:: \text{pdf}(x) = \frac{2}{b} \phi \left(\frac{x-a}{b}\right)  \Phi \left(c \left(\frac{x-a}{b}\right)\right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  x = 0.6
        >>> print('math53:', math53.skewnormal_pdf(a, b, c, x))
        >>> print(' dreal:', dreal.dist_skewnormal(a, b, c).pdf(x))
        >>> print('   fpm:', fpm.dist_skewnormal(a, b, c).pdf(x))
            math53: 0.10680503644713452
             dreal: 0.10680503644713457
               fpm: 0.106805036447135



|cr|

.. _Ctx_SkewnormalCdf:

.. method:: math53.skewnormal_cdf(a, b, c, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the skew normal distribution:

    .. math:: \text{cdf}(x) = \Phi \left(\frac{x-a}{b}\right) -  2T \left(\frac{x-a}{b}, c \right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  x = 0.6;
        >>> print('math53:', math53.skewnormal_cdf(a, b, c, x))
        >>> print(' dreal:', dreal.dist_skewnormal(a, b, c).cdf(x))
        >>> print('   fpm:', fpm.dist_skewnormal(a, b, c).cdf(x))
            math53: 0.5026537909515889
             dreal: 0.502653790951589
               fpm: 0.5026537909515884



|cr|

.. _Ctx_SkewnormalQtf:

.. method:: math53.skewnormal_qtf(a, b, c, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the skew normal distribution:

    There is no known closed form for `\text{qtf}(q)`: it computed with Newton iterations where the starting values are from the corresponding Boost functions (in double precision).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  q = 0.9;
        >>> print('math53:', math53.skewnormal_qtf(a, b, c, q))
        >>> print(' dreal:', dreal.dist_skewnormal(a, b, c).qtf(q))
        >>> print('   fpm:', fpm.dist_skewnormal(a, b, c).qtf(q))
            math53: 7.2966588552661396
             dreal: 7.2966588552661396
               fpm: 7.29665885526614




|cr|


.. py:class:: ctx.dist_skewnormal(a, b, c)


    Returns an instance of the ``dist_skewnormal`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_skewnormal = mpm.dist_skewnormal(a=-1, b=2, c=0.5) # create a skew normal distribution with a=-1, b=2, and c=0.5
        >>> dist_skewnormal.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.10680503644713453')




|newpage|

.. method:: dist_skewnormal.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a skew normal distribution:

    .. math:: \text{pdf}_X(x) = \frac{2}{b} \phi \left(\frac{x-a}{b}\right)  \Phi \left(c \left(\frac{x-a}{b}\right)\right).

    The following function from `D05_Skewnormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [-4, 0, 4], b = [2, 1.5, 2],  c = [-4, 0, 4], xlim = [-10, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal/dreal_dist_skewnormal_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).pdf(x)))
            fpm:  0.113913130646616
            mpm:  0.11391313064661644366746820140018331986692757435547552635022412038202604426562327
            dpm:  0.11391313064661644366746820140018331986692757435547552635022412038202604426562328
            gpm:  0.1139131306466164436674682014001833198669275743554755263502241203820260442656232739
            apm: [0.11391313064661644366746820140018331986692757435547552635022412038202604426562327 +/- 4.60e-81]
          sreal:  0.1139131
          dreal:  0.113913130646616
          ereal:  0.11391313064661644367
          qreal:  0.113913130646616443667468201400183
          oreal:  0.11391313064661644366746820140018331986692757435547552635022412038202604
          mreal:  0.11391313064661644366746820140018331986692757435547552635022412038202604426562327



|newpage|


.. method:: dist_skewnormal.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a skew normal distribution:

    .. math:: \text{cdf}_X(x) = \Phi \left(\frac{x-a}{b}\right) -  2T \left(\frac{x-a}{b}, c \right).


    The following function from `D05_Skewnormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [-4, 0, 4], b = [2, 1.5, 2],  c = [-4, 0, 4], xlim = [-10, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal/dreal_dist_skewnormal_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).cdf(x)))
            fpm:  0.537255399634821
            mpm:  0.53725539963482079731828005578269286707813021776023854490473994217259241338766865
            dpm:  0.53725539963482079731828005578269286707813021776023854490473994217259241338766866
            gpm:  0.5372553996348207973182800557826928670781302177602385449047399421725924133876686601
            apm: [0.53725539963482079731828005578269286707813021776023854490473994217259241338766866 +/- 6.53e-81]
          sreal:  0.5372554
          dreal:  0.537255399634821
          ereal:  0.5372553996348207973
          qreal:  0.537255399634820797318280055782693
          oreal:  0.53725539963482079731828005578269286707813021776023854490473994217259242
          mreal:  0.53725539963482079731828005578269286707813021776023854490473994217259241338766865




|newpage|

.. method:: dist_skewnormal.sf(x)

    Returns `\text{sf}_X(x)`, the survival function function (sf) of a random variable `X`, following a skew normal distribution:

    .. math:: \text{sf}_X(x) = \Phi \left(-\frac{x-a}{b}\right) +  2T \left(\frac{x-a}{b}, c \right).


    The following function from `D05_Skewnormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [-4, 0, 4], b = [2, 1.5, 2],  c = [-4, 0, 4], xlim = [-10, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal/dreal_dist_skewnormal_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).sf(x)))
            fpm:  0.462744600365179
            mpm:  0.46274460036517920268171994421730713292186978223976145509526005782740758661233135
            dpm:  0.46274460036517920268171994421730713292186978223976145509526005782740758661233134
            gpm:  0.4627446003651792026817199442173071329218697822397614550952600578274075866123313399
            apm: [0.46274460036517920268171994421730713292186978223976145509526005782740758661233134 +/- 4.68e-81]
          sreal:  0.4627446
          dreal:  0.462744600365179
          ereal:  0.46274460036517920267
          qreal:  0.462744600365179202681719944217307
          oreal:  0.46274460036517920268171994421730713292186978223976145509526005782740759
          mreal:  0.46274460036517920268171994421730713292186978223976145509526005782740758661233135




|newpage|

.. method:: dist_skewnormal.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following a skew normal distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D05_Skewnormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [-4, 0, 4], b = [2, 1.5, 2], c = [-1, 1, 3], xlim = [-10, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal/dreal_dist_skewnormal_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).hf(x)))
            fpm:  0.246168470808132
            mpm:  0.24616847080813225648095345181905891261104451679336430543792023337958106004987345
            dpm:  0.24616847080813225648095345181905891261104451679336430543792023337958106004987347
            gpm:  0.2461684708081322564809534518190589126110445167933643054379202333795810600498734572
            apm: [0.24616847080813225648095345181905891261104451679336430543792023337958106004987345 +/- 8.24e-81]
          sreal:  0.2461685
          dreal:  0.246168470808132
          ereal:  0.24616847080813225648
          qreal:  0.246168470808132256480953451819059
          oreal:  0.24616847080813225648095345181905891261104451679336430543792023337958106
          mreal:  0.24616847080813225648095345181905891261104451679336430543792023337958106004987345




|newpage|

.. method:: dist_skewnormal.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a skew normal distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D05_Skewnormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [-4, 0, 4], b = [2, 1.5, 2], c = [-1, 1, 3], xlim = [-10, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal/dreal_dist_skewnormal_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).chf(x)))
            fpm:  0.770579996175368
            mpm:  0.77057999617536771162794029043864258985981965064883984514359163854494302001500879
            dpm:  0.77057999617536771162794029043864258985981965064883984514359163854494302001500880
            gpm:  0.7705799961753677116279402904386425898598196506488398451435916385449430200150087964
            apm: [0.77057999617536771162794029043864258985981965064883984514359163854494302001500879 +/- 8.63e-81]
          sreal:  0.77058
          dreal:  0.770579996175367
          ereal:  0.77057999617536771165
          qreal:  0.770579996175367711627940290438643
          oreal:  0.77057999617536771162794029043864258985981965064883984514359163854494302
          mreal:  0.77057999617536771162794029043864258985981965064883984514359163854494302001500877






|newpage|

.. method:: dist_skewnormal.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function function (qtf) of a random variable `X`, following a skew normal distribution:

    There is no known closed form for `\text{qtf}_X(q)` or `\text{isf}_X(q)`: These functions are computed with Newton iterations where the starting values are from the corresponding Boost functions (in double precision).


    The following function from `D05_Skewnormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [-4, 0, 4], b = [2, 1.5, 2],  c = [-4, 0, 4],  xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal/dreal_dist_skewnormal_qtf  .*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).qtf(q)))
            fpm:  5.22399677696346
            mpm:  5.22399677696346147170395871820235
            dpm:  5.22399677696346147170395871820235
            gpm:  5.22399677696346147170395871820235
            apm: [5.2239967769634614717039587182023500000000000000000000000000000000000000000000000 +/- 8.70e-81]
          sreal:  5.223997
          dreal:  5.22399677696346
          ereal:  5.2239967769634614711
          qreal:  5.22399677696346147170395871820235
          oreal:  5.2239967769634614717039587182023522720279740507797368984170872166637415
          mreal:  5.2239967769634614717039587182023522720279740507797368984170872166637415494889994





|newpage|

.. method:: dist_skewnormal.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function function (isf) of a random variable `X`, following a skew normal distribution:

    There is no known closed form for `\text{qtf}_X(q)` or `\text{isf}_X(q)`: These functions are computed with Newton iterations where the starting values are from the corresponding Boost functions (in double precision).


    The following function from `D05_Skewnormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [-4, 0, 4], b = [2, 1.5, 2],  c = [-4, 0, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal/dreal_dist_skewnormal_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).isf(q)))
            fpm:  -2.39880613885035
            mpm:  -2.39880613885034896824644704642452
            dpm:  -2.39880613885034896824644704642452
            gpm:  -2.398806138850348968246447046424520000000000000000000000000000000000000000000000001
            apm: [-2.3988061388503489682464470464245200000000000000000000000000000000000000000000000 +/- 7.06e-81]
          sreal:  -2.398806
          dreal:  -2.39880613885035
          ereal:  -2.3988061388503489682
          qreal:  -2.39880613885034896824644704642452
          oreal:  -2.3988061388503489682464470464245243411629347859310148911024299550335035
          mreal:  -2.3988061388503489682464470464245243411629347859310148911024299550335034788483652







|newpage|

.. method:: dist_skewnormal.mode()

    Returns the mode of a random variable `X`, following a skew normal distribution. 

    There is no known closed form for the mode: This function is computed with Newton iterations where the starting values are from the corresponding Boost functions (in double precision).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).mode()))
            fpm:  -0.346209311453206
            mpm:  -0.346209311453205974426672729103408
            dpm:  -0.346209311453205974426672729103408
            gpm:  -0.3462093114532059744266727291034080000000000000000000000000000000000000000000000001
            apm: [-0.34620931145320597442667272910340800000000000000000000000000000000000000000000000 +/- 9.82e-82]
          sreal:  -0.3462093
          dreal:  -0.346209311453205
          ereal:  -0.34620931145320597453
          qreal:  -0.346209311453205974426672729103408
          oreal:  -0.34620931145320597442667272910340787845081345047892222675496931464055125
          mreal:  -0.34620931145320597442667272910340787845081345047892222675496931464055124014819184



|cr|

.. method:: dist_skewnormal.median()

    Returns the median of a random variable `X`, following a skew normal distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).median()))
            fpm:  0.276852001340336
            mpm:  0.276852001340336126132840156901299
            dpm:  0.276852001340336126132840156901299
            gpm:  0.2768520013403361261328401569012989999999999999999999999999999999999999999999999998
            apm: [0.27685200134033612613284015690129900000000000000000000000000000000000000000000000 +/- 7.64e-82]
          sreal:  0.2768517
          dreal:  0.276852001340337
          ereal:  0.27685200134033612624
          qreal:  0.276852001340336126132840156901299
          oreal:  0.27685200134033612613284015690129830291887270489252688972817891578057367
          mreal:  0.27685200134033612613284015690129830291887270489252688972817891578057367492732724



|cr|

.. method:: dist_skewnormal.mean()

    Returns the mean of a random variable `X`, following a skew normal distribution:


    .. math:: \text{mean}_X = \mu'_1

    where `\mu'_1` is the first raw moment of the distribution (see below).


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).mean()))
            fpm:  0.568248232305542
            mpm:  0.56824823230554222907793274513016518078840584114390694371854769169106155906086156
            dpm:  0.5682482323055422290779327451301651807884058411439069437185476916910615590608616
            gpm:  0.5682482323055422290779327451301651807884058411439069437185476916910615590608615555
            apm: [0.5682482323055422290779327451301651807884058411439069437185476916910615590608615 +/- 7.22e-80]
          sreal:  0.5682483
          dreal:  0.568248232305542
          ereal:  0.56824823230554222871
          qreal:  0.568248232305542229077932745130165
          oreal:  0.56824823230554222907793274513016518078840584114390694371854769169106155
          mreal:  0.56824823230554222907793274513016518078840584114390694371854769169106155906086155



|cr|

.. method:: dist_skewnormal.variance()

    Returns the variance of a random variable `X`, following a skew normal distribution:


    .. math:: \text{variance}_X = \mu'_2 - (\mu'_1)^2

    where `\mu'_1` and `\mu'_2` are the first and second raw moments of the distribution (see below).


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).variance()))
            fpm:  12.2676045526484
            mpm:  12.267604552648373138489298930198851037243228340763484100186612475288256189261877
            dpm:  12.267604552648373138489298930198851037243228340763484100186612475288256189261877
            gpm:  12.26760455264837313848929893019885103724322834076348410018661247528825618926187715
            apm: [12.267604552648373138489298930198851037243228340763484100186612475288256189261877 +/- 4.90e-79]
          sreal:  12.2676
          dreal:  12.2676045526484
          ereal:  12.267604552648373138
          qreal:  12.2676045526483731384892989301989
          oreal:  12.267604552648373138489298930198851037243228340763484100186612475288256
          mreal:  12.267604552648373138489298930198851037243228340763484100186612475288256189261877



|cr|

.. method:: dist_skewnormal.stdev()

    Returns the standard deviation of a random variable `X`, following a skew normal distribution:

    .. math:: \text{stdev}_X = \sigma_X = \sqrt{\text{variance}_X}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).stdev()))
            fpm:  3.50251403318365
            mpm:  3.5025140331836463804762681641962199082627678632435428988216951763220209575598189
            dpm:  3.5025140331836463804762681641962199082627678632435428988216951763220209575598189
            gpm:  3.502514033183646380476268164196219908262767863243542898821695176322020957559818903
            apm: [3.5025140331836463804762681641962199082627678632435428988216951763220209575598189 +/- 5.36e-80]
          sreal:  3.502514
          dreal:  3.50251403318365
          ereal:  3.5025140331836463804
          qreal:  3.50251403318364638047626816419622
          oreal:  3.502514033183646380476268164196219908262767863243542898821695176322021
          mreal:  3.5025140331836463804762681641962199082627678632435428988216951763220209575598189



|cr|

.. method:: dist_skewnormal.skewness()

    Returns the skewness of a random variable `X`, following a skew normal distribution:


    .. math:: \text{skewness}_X = \frac{\mu'_3 - 3\mu'_1\mu'_2 + 2{\mu'_1}^3}{\sigma_X^3}

    where `\mu'_1`, `\mu'_2`, and `\mu'_3` are the first, second, and third raw moments of the distribution (see below).


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).skewness()))
            fpm:  0.453825563959382
            mpm:  0.45382556395938175851197676043440481192911397909591761865542023040105206552758373
            dpm:  0.45382556395938175851197676043440481192911397909591761865542023040105206552758373
            gpm:  0.4538255639593817585119767604344048119291139790959176186554202304010520655275837276
            apm: [0.453825563959381758511976760434404811929113979095917618655420230401052065527584 +/- 4.22e-79]
          sreal:  0.4538255
          dreal:  0.453825563959382
          ereal:  0.45382556395938175841
          qreal:  0.453825563959381758511976760434405
          oreal:  0.45382556395938175851197676043440481192911397909591761865542023040105207
          mreal:  0.45382556395938175851197676043440481192911397909591761865542023040105206552758371


|cr|

.. method:: dist_skewnormal.kurtosis()

    Returns the kurtosis of a random variable `X`, following a skew normal distribution:


    .. math:: \text{kurtosis}_X = \frac{\mu'_4 - 4\mu'_1\mu'_3 + 6{\mu'_1}^2\mu'_2 - 3{\mu'_1}^4}{\sigma_X^4}

    where `\mu'_1`, `\mu'_2`, `\mu'_3`, and `\mu'_4` are the first, second, third, and fourth raw moments of the distribution (see below).


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).kurtosis()))
            fpm:  3.30505027290279
            mpm:  3.3050502729027925728725010639931598140527348967813796285160087832399856551861925
            dpm:  3.3050502729027925728725010639931598140527348967813796285160087832399856551861929
            gpm:  3.305050272902792572872501063993159814052734896781379628516008783239985655186192453
            apm: [3.305050272902792572872501063993159814052734896781379628516008783239985655186192 +/- 9.38e-79]
          sreal:  3.30505
          dreal:  3.30505027290279
          ereal:  3.3050502729027925728
          qreal:  3.30505027290279257287250106399316
          oreal:  3.3050502729027925728725010639931598140527348967813796285160087832399856
          mreal:  3.3050502729027925728725010639931598140527348967813796285160087832399856551861925


|cr|

.. method:: dist_skewnormal.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following a skew normal distribution:

    .. math:: \text{KurtosisExcess}_X =  \sqrt{\text{Kurtosis}_X} - 3

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).kurtosis_excess()))
            fpm:  0.305050272902793
            mpm:  0.30505027290279257287250106399315981405273489678137962851600878323998565518619245
            dpm:  0.30505027290279257287250106399315981405273489678137962851600878323998565518619287
            gpm:  0.305050272902792572872501063993159814052734896781379628516008783239985655186192452
            apm: [0.305050272902792572872501063993159814052734896781379628516008783239985655186192 +/- 9.38e-79]
          sreal:  0.3050503
          dreal:  0.305050272902793
          ereal:  0.30505027290279257291
          qreal:  0.30505027290279257287250106399316
          oreal:  0.30505027290279257287250106399315981405273489678137962851600878323998565
          mreal:  0.30505027290279257287250106399315981405273489678137962851600878323998565518619245


|cr|

.. method:: dist_skewnormal.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following a skew normal distribution:

    .. math:: \text{SupportLowerEndpoint}_X = \text{ctx.lowestvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).support_lower_endpoint()))
            fpm:  -1.79769313486232E+308
            mpm:  -2.09857871646738769240435811688383907063809796547335262778665e+323228496
            dpm:  -9E+999999999999999999
            gpm:  -2.09857871646738769240435811688383907063809796547335262778664002e+323228496
            apm: [-2.09857871646738769240435811688383907063809796547335262778665e+323228496 +/- 4.11e+323228436]
          sreal:  -3.402823E+38
          dreal:  -1.79769313486232E+308
          ereal:  -1.189731495357231765e+4932
          qreal:  -1.18973149535723176508575932662801e+4932
          oreal:  -1.6113257174857604736195721184520050106440238745496695174763712504960718e+78913
          mreal:  -1.04928935823369384620217905844191953531904898273667631389332E+323228496


|cr|

.. method:: dist_skewnormal.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following a skew normal distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).support_upper_endpoint()))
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

.. method:: dist_skewnormal.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following a skew normal distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).range_lower_endpoint()))
            fpm:  -INF
            mpm:  -inf
            dpm:  -Infinity
            gpm:  -inf
            apm: [+/- inf]
          sreal:  -∞
          dreal:  -∞
          ereal:  -inf
          qreal:  -inf
          oreal:  -inf
          mreal:  -INF


|cr|

.. method:: dist_skewnormal.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following a skew normal distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).range_upper_endpoint()))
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

.. method:: dist_skewnormal.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a skew normal distribution:

    .. math:: C_X(t) = 2 \exp \left( it \cdot a - \frac{b^2 t^2}{2}  \right) \Phi(it \cdot b d), \quad \text{where }d = \frac{c}{\sqrt{1+c^2}}.


    The following function from `D05_Skewnormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [-13], b = [5.0], c = [2.0], tlim = [-1.2, 1.2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal/fpm_dist_skewnormal_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_skewnormal(a, b, c).c_x(t)))
            fpm:  (0.0120435382677914, -0.0255704426952444)
            mpm:  (0.012043538267792354788361201293068304, -0.025570442695246431626333349801549277)
            dpm:  (0.012043538267792354788361201293068307, -0.025570442695246431626333349801549284)
            gpm:  (0.012043538267792354788361201293068304142, -0.025570442695246431626333349801549276428)
            apm: ([0.01204353826779235478836120129306830 +/- 6.28e-36], [-0.02557044269524643162633334980154928 +/- 7.90e-36])





|newpage|

.. method:: dist_skewnormal.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a skew normal distribution:

    .. math:: M_X(t) = 2 \exp \left( t \cdot a + \frac{b^2 t^2}{2}  \right) \Phi(t \cdot b d), \quad \text{where }d = \frac{c}{\sqrt{1+c^2}}.


    The following function from `D05_Skewnormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [-4, 0, 4], b = [2, 1.5, 2],  c = [-4, 0, 4], tlim = [-0.4, 0.4])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal/fpm_dist_skewnormal_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  t = 0.1; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).m_x(t)))
            fpm:  3354.70354412849
            mpm:  3354.703544128490605581521218418532183734663798694492371309868734160054438138267
            dpm:  3354.7035441284906055815212184185321837346637986944923713098687341600544381382669
            gpm:  3354.703544128490605581521218418532183734663798694492371309868734160054438138267018
            apm: [3354.703544128490605581521218418532183734663798694492371309868734160054438138267 +/- 3.34e-76]




|newpage|

.. method:: dist_skewnormal.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following a skew normal distribution:

    .. math:: K_X(t) =  t \cdot a + \frac{b^2 t^2}{2} + \log \left( 2 \Phi(t \cdot b d) \right), \quad \text{where }d = \frac{c}{\sqrt{1+c^2}}.


    The following function from `D05_Skewnormal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal  .py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [-4, 0, 4], b = [2, 1.5, 2],  c = [-4, 0, 4], tlim = [-3, 3])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D05_Skewnormal/fpm_dist_skewnormal_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  t = 0.1; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_skewnormal(a, b, c).k_x(t)))
            fpm:  8.11811868309578
            mpm:  8.11811868309577977539430579753484607393422203435299565547494550988177278922337396384638253
            dpm:  8.11811868309577977539430579753484607393422203435299565547494550988177278922337396384638253
            gpm:  8.118118683095779775394305797534846073934222034352995655474945509881772789223373963846382534
            apm: [8.1181186830957797753943057975348460739342220343529956554749455098817727892233739638463825 +/- 3.79e-89]







|newpage|

.. method:: dist_skewnormal.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following a skew normal distribution: 

    For even moments, the raw moments are equal to those of the standard normal distribution:
    
    .. math::  \mu'_{k} = \sum_{m=0}^{k} \binom{k}{m} \mu^m \sigma^{k-m} (k-m-1)!!, 


    For odd moments, the raw moments are given by the following formula (Haas 2012):


    .. math::  \mu'_{2r+1} = \sqrt{\frac{2}{\pi}} \frac{(2r+1)!}{2^r r!} \sum_{j=0}^{r} (-1)^j \binom{r}{j} \frac{d^{2j+1}}{2j+1}, \quad \text{where }d = \frac{c}{\sqrt{1+c^2}}.



    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_skewnormal(a, b, c).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]:  0.568248232305542
            mpm, mu[1]:  0.5682482323055422290779327451301651807884058411439069437185476916910616
            dpm, mu[1]:  0.568248232305542229077932745130165180788405841143906943718547691691062
            gpm, mu[1]:  0.5682482323055422290779327451301651807884058411439069437185476916910615704
            apm, mu[1]: [0.568248232305542229077932745130165180788405841143906943718547691691061 +/- 6.78e-70]

            fpm, mu[2]:  12.5905106061667
            mpm, mu[2]:  12.59051060616674662553240352921900891526956495313655833768871384985363
            dpm, mu[2]:  12.59051060616674662553240352921900891526956495313655833768871384985363
            gpm, mu[2]:  12.59051060616674662553240352921900891526956495313655833768871384985363065
            apm, mu[2]: [12.59051060616674662553240352921900891526956495313655833768871384985363 +/- 3.11e-69]

            fpm, mu[3]:  40.5963550490545
            mpm, mu[3]:  40.59635504905446278439048510067354482464927897380036938492091071866705
            dpm, mu[3]:  40.5963550490544627843904851006735448246492789738003693849209107186672
            gpm, mu[3]:  40.59635504905446278439048510067354482464927897380036938492091071866704856
            apm, mu[3]: [40.5963550490544627843904851006735448246492789738003693849209107186670 +/- 6.99e-68]

            fpm, mu[4]:  565.585357589344
            mpm, mu[4]:  565.5853575893435680681476517400331411545043140014794672241553727812647
            dpm, mu[4]:  565.585357589343568068147651740033141154504314001479467224155372781263
            gpm, mu[4]:  565.5853575893435680681476517400331411545043140014794672241553727812647232
            apm, mu[4]: [565.585357589343568068147651740033141154504314001479467224155372781265 +/- 4.77e-67]




|newpage|

.. method:: dist_skewnormal.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following a skew normal distribution. The cumulants are calculated from the moments. 



    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; b = 5; c = 2;  k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_skewnormal(a, b, c).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]:  0.568248232305542
            mpm, kappa[1]:  0.5682482323055422290779327451301651807884058411439069437185476916910616
            dpm, kappa[1]:  0.568248232305542229077932745130165180788405841143906943718547691691062
            gpm, kappa[1]:  0.5682482323055422290779327451301651807884058411439069437185476916910615704
            apm, kappa[1]: [0.568248232305542229077932745130165180788405841143906943718547691691061 +/- 6.78e-70]

            fpm, kappa[2]:  12.2676045526484
            mpm, kappa[2]:  12.26760455264837313848929893019885103724322834076348410018661247528826
            dpm, kappa[2]:  12.26760455264837313848929893019885103724322834076348410018661247528826
            gpm, kappa[2]:  12.26760455264837313848929893019885103724322834076348410018661247528825614
            apm, kappa[2]: [12.26760455264837313848929893019885103724322834076348410018661247528826 +/- 4.87e-69]

            fpm, kappa[3]:  19.4997304499443
            mpm, kappa[3]:  19.49973044994430765323095847486798059813683461182520644556188217905511
            dpm, kappa[3]:  19.49973044994430765323095847486798059813683461182520644556188217905525
            gpm, kappa[3]:  19.49973044994430765323095847486798059813683461182520644556188217905511003
            apm, kappa[3]: [19.4997304499443076532309584748679805981368346118252064455618821790551 +/- 4.85e-68]

            fpm, kappa[4]:  45.9082728216875
            mpm, kappa[4]:  45.90827282168754305961323877070658353869749588535440306722429579287754
            dpm, kappa[4]:  45.9082728216875430596132387707065835386974958853544030672242957928754
            gpm, kappa[4]:  45.90827282168754305961323877070658353869749588535440306722429579287755048
            apm, kappa[4]: [45.908272821687543059613238770706583538697495885354403067224295792878 +/- 9.55e-67]



