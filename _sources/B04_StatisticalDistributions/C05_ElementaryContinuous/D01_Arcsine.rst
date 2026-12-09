

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}





.. _rst_dist_arcsine: 

Arcsine Distribution 
-------------------------------------------------------------------------------

The arcsine distribution is a continuous probability distribution with endpoints `a \in \mathbb{R}` and `b \in \mathbb{R}`, `a<b`, and the support interval `(a, b)`.

See also Wikipedia :cite:p:`WikipediaDis10`, MathWorld :cite:p:`WolframDis10`, BoostMath :cite:p:`BoostDis10`, :cite:t:`CharfunDis10`.

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine.cs>`__. 


|cr|

.. _Ctx_ArcsinePdf:

.. method:: math53.arcsine_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the arcsine distribution:

    .. math:: \text{pdf}(x) = \frac{1}{\pi \sqrt{(x-a)(b-x)}}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6;
        >>> print('math53:', math53.arcsine_pdf(a,b,x))
        >>> print(' dreal:', dreal.dist_arcsine(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_arcsine(a, b).pdf(x))
            math53: 0.6497473343613969
             dreal: 0.6497473343613969
               fpm: 0.649747334361397



|cr|

.. _Ctx_ArcsineCdf:

.. method:: math53.arcsine_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the arcsine distribution:

    .. math:: \text{cdf}(x) = \frac{2}{\pi} \arcsin \left(\sqrt{\frac{x-a}{b-a}} \right)

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6;
        >>> print('math53:', math53.arcsine_cdf(a,b,x))
        >>> print(' dreal:', dreal.dist_arcsine(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_arcsine(a, b).cdf(x))
            math53: 0.564094216848975
             dreal: 0.564094216848975
               fpm: 0.564094216848975



|cr|

.. _Ctx_ArcsineQtf:

.. method:: math53.arcsine_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the arcsine distribution:

    .. math:: \text{qtf}(q) = a + (b-a) \left( \sin \left( \tfrac{1}{2} \pi \cdot q\right) \right)^2

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; q = 0.9;
        >>> print('math53:', math53.arcsine_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_arcsine(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_arcsine(a, b).qtf(q))
            math53: 0.9755282581475768
             dreal: 0.9755282581475768
               fpm: 0.9755282581475768





.. py:class:: ctx.dist_arcsine(a, b)

    Returns an instance of the ``dist_arcsine`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_arcsine = mpm.dist_arcsine(a=0, b=1) # create an arcsine distribution with parameters a=0 and b=1
        >>> dist_arcsine.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.6497473343613969')


|newpage|

.. method:: dist_arcsine.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{pdf}_X(x) = \frac{1}{\pi \sqrt{(x-a)(b-x)}}.


    The following function from `D01_Arcsine.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [-2, 0, 2], b = [4, 6, 8],  xlim = [-3.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine/dreal_dist_arcsine_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).pdf(x)))
            fpm:  0.649747334361397
            mpm:  0.649747334361396756588223375227713967452889138777661022590820751381010615159509441943498682
            dpm:  0.649747334361396756588223375227713967452889138777661022590820751381010615159509441943498679
            gpm:  0.64974733436139675658822337522771396745288913877766102259082075138101061515950944194349868214
            apm: [0.649747334361396756588223375227713967452889138777661022590820751381010615159509441943498682 +/- 5.82e-91]
          sreal:  0.6497474
          dreal:  0.649747334361397
          ereal:  0.64974733436139675661
          qreal:  0.649747334361396756588223375227714
          oreal:  0.64974733436139675658822337522771396745288913877766102259082075138101062
          mreal:  0.649747334361396756588223375227713967452889138777661022590820751381010615159509441943498682





|newpage|

.. method:: dist_arcsine.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{cdf}_X(x) = \frac{2}{\pi} \arcsin \left(\sqrt{\frac{x-a}{b-a}} \right).


    The following function from `D01_Arcsine.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [-1.5, 0.0, 1.5], b = [5.1, 6.1, 8.8], xlim = [-2.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine/dreal_dist_arcsine_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).cdf(x)))
            fpm:  0.564094216848975
            mpm:  0.564094216848974931611874286169514935785795773486243735098407655584842973794315428275625237
            dpm:  0.564094216848974931611874286169514935785795773486243735098407655584842973794315428275625235
            gpm:  0.5640942168489749316118742861695149357857957734862437350984076555848429737943154282756252367
            apm: [0.56409421684897493161187428616951493578579577348624373509840765558484297379431542827562524 +/- 4.01e-90]
          sreal:  0.5640942
          dreal:  0.564094216848975
          ereal:  0.56409421684897493161
          qreal:  0.564094216848974931611874286169515
          oreal:  0.56409421684897493161187428616951493578579577348624373509840765558484296
          mreal:  0.564094216848974931611874286169514935785795773486243735098407655584842973794315428275625237





|newpage|

.. method:: dist_arcsine.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{sf}_X(x) = \frac{2}{\pi} \arccos \left(\sqrt{\frac{x-a}{b-a}} \right).


    The following function from `D01_Arcsine.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [-1.5, 0.0, 1.5], b = [5.1, 6.1, 8.8], xlim = [-2.0, 10])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine/dreal_dist_arcsine_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).sf(x)))
            fpm:  0.435905783151025
            mpm:  0.435905783151025068388125713830485064214204226513756264901592344415157026205684571724374763
            dpm:  0.435905783151025068388125713830485064214204226513756264901592344415157026205684571724374762
            gpm:  0.43590578315102506838812571383048506421420422651375626490159234441515702620568457172437476336
            apm: [0.435905783151025068388125713830485064214204226513756264901592344415157026205684571724374763 +/- 9.48e-91]
          sreal:  0.4359057
          dreal:  0.435905783151025
          ereal:  0.43590578315102506833
          qreal:  0.435905783151025068388125713830485
          oreal:  0.43590578315102506838812571383048506421420422651375626490159234441515703
          mreal:  0.435905783151025068388125713830485064214204226513756264901592344415157026205684571724374763




|newpage|

.. method:: dist_arcsine.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D01_Arcsine.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [-1.5, 0.0, 1.5], b = [5.1, 6.1, 8.8], 
                xlim = [-2.0, 10], ylim = [0, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine/dreal_dist_arcsine_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).hf(x)))
            fpm:  1.49056828212872
            mpm:  1.49056828212871766338223305206373624641237775483588502580539536178245402353626252897139313
            dpm:  1.49056828212871766338223305206373624641237775483588502580539536178245402353626252897139313
            gpm:  1.4905682821287176633822330520637362464123777548358850258053953617824540235362625289713931309
            apm: [1.49056828212871766338223305206373624641237775483588502580539536178245402353626252897139313 +/- 3.95e-90]
          sreal:  1.490569
          dreal:  1.49056828212872
          ereal:  1.4905682821287176636
          qreal:  1.49056828212871766338223305206374
          oreal:  1.490568282128717663382233052063736246412377754835885025805395361782454
          mreal:  1.49056828212871766338223305206373624641237775483588502580539536178245402353626252897139313



|newpage|

.. method:: dist_arcsine.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D01_Arcsine.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [-1.5, 0.0, 1.5], b = [5.1, 6.1, 8.8], xlim = [-2.0, 10])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine/dreal_dist_arcsine_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).chf(x)))
            fpm:  0.830329152675018
            mpm:  0.830329152675017855146128615132367527345735010448260194092772216705045730169336912617352744
            dpm:  0.830329152675017855146128615132367527345735010448260194092772216705045730169336912617352747
            gpm:  0.83032915267501785514612861513236752734573501044826019409277221670504573016933691261735274369
            apm: [0.83032915267501785514612861513236752734573501044826019409277221670504573016933691261735274 +/- 5.02e-90]
          sreal:  0.8303293
          dreal:  0.830329152675018
          ereal:  0.83032915267501785527
          qreal:  0.830329152675017855146128615132367
          oreal:  0.83032915267501785514612861513236752734573501044826019409277221670504571
          mreal:  0.830329152675017855146128615132367527345735010448260194092772216705045730169336912617352745




|newpage|

.. method:: dist_arcsine.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{qtf}_X(q) = a + (b-a) \left( \sin \left( \tfrac{1}{2} \pi \cdot q\right) \right)^2


    The following function from `D01_Arcsine.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [-1.5, 0.0, 1.5], b = [5.1, 6.1, 8.8], xlim = [0.0, 1.0])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine/dreal_dist_arcsine_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).qtf(q)))
            fpm:  0.975528258147577
            mpm:  0.975528258147576786058219666689691071702849317062875111223652822215076585042596750859396405
            dpm:  0.975528258147576786058219666689691071702849317062875111223652822215076585042596750859396407
            gpm:  0.97552825814757678605821966668969107170284931706287511122365282221507658504259675085939640544
            apm: [0.975528258147576786058219666689691071702849317062875111223652822215076585042596750859396405 +/- 8.59e-91]
          sreal:  0.9755283
          dreal:  0.975528258147577
          ereal:  0.97552825814757678603
          qreal:  0.975528258147576786058219666689691
          oreal:  0.97552825814757678605821966668969107170284931706287511122365282221507659
          mreal:  0.975528258147576786058219666689691071702849317062875111223652822215076585042596750859396405






|newpage|

.. method:: dist_arcsine.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{isf}_X(q) = a + (b-a) \left( \cos \left( \tfrac{1}{2} \pi \cdot q\right) \right)^2


    The following function from `D01_Arcsine.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [-1.5, 0.0, 1.5], b = [5.1, 6.1, 8.8], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine/dreal_dist_arcsine_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).isf(q)))
            fpm:  0.0244717418524232
            mpm:  0.0244717418524232139417803333103089282971506829371248887763471777849234149574032491406035945
            dpm:  0.0244717418524232139417803333103089282971506829371248887763471777849234149574032491406035918
            gpm:  0.02447174185242321394178033331030892829715068293712488877634717778492341495740324914060359451
            apm: [0.024471741852423213941780333310308928297150682937124888776347177784923414957403249140603595 +/- 6.10e-91]
          sreal:  0.02447175
          dreal:  0.0244717418524232
          ereal:  0.024471741852423213951
          qreal:  0.0244717418524232139417803333103089
          oreal:  0.024471741852423213941780333310308928297150682937124888776347177784923417
          mreal:  0.0244717418524232139417803333103089282971506829371248887763471777849234149574032491406035946




|newpage|

.. method:: dist_arcsine.mode()

    Returns the mode of a random variable `X`, following an arcsine distribution. Since the arcsine distribution is U-shaped, the mode is not unique. Therefore NaN is returned:

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).mode()))
            fpm:  0.5
            mpm:  0.5
            dpm:  0.5
            gpm:  0.5
            apm: 0.500000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  0.5
          dreal:  0.5
          ereal:  0.5
          qreal:  0.5
          oreal:  0.5
          mreal:  0.5



|cr|

.. method:: dist_arcsine.median()

    Returns the median of a random variable `X`, following an arcsine distribution:

    .. math:: \text{median}_X = \frac{a + b}{2}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).median()))
            fpm:  0.5
            mpm:  0.5
            dpm:  0.5
            gpm:  0.5
            apm: 0.500000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  0.5
          dreal:  0.5
          ereal:  0.5
          qreal:  0.5
          oreal:  0.5
          mreal:  0.5



|cr|

.. method:: dist_arcsine.mean()

    Returns the mean of a random variable `X`, following an arcsine distribution:

    .. math:: \text{mean}_X = \frac{a + b}{2}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).mean()))
            fpm:  0.5
            mpm:  0.5
            dpm:  0.5
            gpm:  0.5
            apm: 0.500000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  0.5
          dreal:  0.5
          ereal:  0.5
          qreal:  0.5
          oreal:  0.5
          mreal:  0.5



|cr|

.. method:: dist_arcsine.variance()

    Returns the variance of a random variable `X`, following an arcsine distribution:

    .. math:: \text{variance}_X = \frac{(b - a)^2}{8}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).variance()))
            fpm:  0.125
            mpm:  0.125
            dpm:  0.125
            gpm:  0.125
            apm: 0.125000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  0.125
          dreal:  0.125
          ereal:  0.125
          qreal:  0.125
          oreal:  0.125
          mreal:  0.125



|cr|

.. method:: dist_arcsine.stdev()

    Returns the standard deviation of a random variable `X`, following an arcsine distribution:

    .. math:: \text{stdev}_X = \sqrt{\frac{(b - a)^2}{8}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).stdev()))
            fpm:  0.353553390593274
            mpm:  0.353553390593273762200422181052424519642417968844237018294169934497683119615526759712596884
            dpm:  0.353553390593273762200422181052424519642417968844237018294169934497683119615526759712596884
            gpm:  0.35355339059327376220042218105242451964241796884423701829416993449768311961552675971259688357
            apm: [0.353553390593273762200422181052424519642417968844237018294169934497683119615526759712596884 +/- 4.90e-91]
          sreal:  0.3535534
          dreal:  0.353553390593274
          ereal:  0.35355339059327376219
          qreal:  0.353553390593273762200422181052425
          oreal:  0.35355339059327376220042218105242451964241796884423701829416993449768312
          mreal:  0.353553390593273762200422181052424519642417968844237018294169934497683119615526759712596884



|cr|

.. method:: dist_arcsine.skewness()

    Returns the skewness of a random variable `X`, following an arcsine distribution:

    .. math:: \text{skewness}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).skewness()))
            fpm:  0
            mpm:  0.0
            dpm:  0
            gpm:  0.0
            apm: 0
          sreal:  0
          dreal:  0
          ereal:  0
          qreal:  0
          oreal:  0
          mreal:  0


|cr|

.. method:: dist_arcsine.kurtosis()

    Returns the kurtosis of a random variable `X`, following an arcsine distribution:

    .. math:: \text{kurtosis}_X = \frac{3}{2}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).kurtosis()))
            fpm:  1.5
            mpm:  1.5
            dpm:  1.5
            gpm:  1.5
            apm: 1.50000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  1.5
          dreal:  1.5
          ereal:  1.5
          qreal:  1.5
          oreal:  1.5
          mreal:  1.5


|cr|

.. method:: dist_arcsine.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an arcsine distribution:

    .. math:: \text{KurtosisExcess}_X =  -\frac{3}{2}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).kurtosis_excess()))
            fpm:  -1.5
            mpm:  -1.5
            dpm:  -1.5
            gpm:  -1.5
            apm: -1.50000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  -1.5
          dreal:  -1.5
          ereal:  -1.5
          qreal:  -1.5
          oreal:  -1.5
          mreal:  -1.5


|cr|

.. method:: dist_arcsine.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an arcsine distribution:

    .. math:: \text{SupportLowerEndpoint}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -10.1; b = 20.1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).support_lower_endpoint()))
            fpm:  -10.1
            mpm:  -10.1
            dpm:  -10.1
            gpm:  -10.099999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
            apm: [-10.1000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.76e-90]
          sreal:  -10.1
          dreal:  -10.1
          ereal:  -10.1
          qreal:  -10.1
          oreal:  -10.1
          mreal:  -10.1


|cr|

.. method:: dist_arcsine.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an arcsine distribution:

    .. math:: \text{SupportUpperEndpoint}_X = b

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -10.1; b = 20.1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).support_upper_endpoint()))
            fpm:  20.1
            mpm:  20.1
            dpm:  20.1
            gpm:  20.099999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
            apm: [20.1000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 4.72e-90]
          sreal:  20.1
          dreal:  20.1
          ereal:  20.1
          qreal:  20.1
          oreal:  20.1
          mreal:  20.1


|cr|

.. method:: dist_arcsine.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an arcsine distribution:

    .. math:: \text{RangeLowerEndpoint}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -10.1; b = 20.1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).range_lower_endpoint()))
            fpm:  -10.1
            mpm:  -10.1
            dpm:  -10.1
            gpm:  -10.099999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
            apm: [-10.1000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.76e-90]
          sreal:  -10.1
          dreal:  -10.1
          ereal:  -10.1
          qreal:  -10.1
          oreal:  -10.1
          mreal:  -10.1


|cr|

.. method:: dist_arcsine.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an arcsine distribution:

    .. math:: \text{RangeUpperEndpoint}_X = b

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -10.1; b = 20.1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).range_upper_endpoint()))
            fpm:  20.1
            mpm:  20.1
            dpm:  20.1
            gpm:  20.099999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
            apm: [20.1000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 4.72e-90]
          sreal:  20.1
          dreal:  20.1
          ereal:  20.1
          qreal:  20.1
          oreal:  20.1
          mreal:  20.1





|newpage|

.. method:: dist_arcsine.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an arcsine distribution:

    .. math:: C_X(t) =  \exp(i t (b+a)/2) \cdot J_0(t (b-a)/2).


    The following function from `D01_Arcsine.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [-1.5, 0.0, 1.5], b = [5.1, 6.1, 8.8], tlim = [-3.5, 3.5])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine/fpm_dist_arcsine_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(40)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_arcsine(a, b).c_x(t)))
            fpm:  (0.855435669632944, 0.413222533525303)
            mpm:  (0.8554356696329441078534707991355584494062, 0.4132225335253034734199226496276470283376)
            dpm:  (0.8554356696329441078534707991355584494062, 0.4132225335253034734199226496276470283376)
            gpm:  (0.855435669632944107853470799135558449406196, 0.413222533525303473419922649627647028337599)
            apm: ([0.8554356696329441078534707991355584494062 +/- 6.30e-41], [0.4132225335253034734199226496276470283376 +/- 5.13e-41])





|newpage|

.. method:: dist_arcsine.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an arcsine distribution:

    .. math:: M_X(t) =  C_X(-i t).


    The following function from `D01_Arcsine.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [-1.5, 0.0, 1.5], b = [5.1, 6.1, 8.8], tlim = [-2, 0.1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine/fpm_dist_arcsine_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).m_x(t)))
            fpm:  1.64871851324938
            mpm:  1.64871851324938375075064398338914449688842944523320939055949630209084952626528550246011635
            dpm:  1.64871851324938375075064398338914449688842944523320939055949630209084952626528550246011635
            gpm:  1.6487185132493837507506439833891444968884294452332093905594963020908495262652855024601163501
            apm: [1.64871851324938375075064398338914449688842944523320939055949630209084952626528550246011635 +/- 2.68e-90]





|newpage|

.. method:: dist_arcsine.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an arcsine distribution:

    .. math:: K_X(t) = \log \left( M_X(t) \right).


    The following function from `D01_Arcsine.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [-1.5, 0.0, 1.5], b = [5.1, 6.1, 8.8], klim = [-2, 0.1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D01_Arcsine/fpm_dist_arcsine_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).k_x(t)))
            fpm:  0.499998327520182
            mpm:  0.499998327520182282751925373324302779533785159651169509317890583925831680656034557547415173
            dpm:  0.499998327520182282751925373324302779533785159651169509317890583925831680656034557547415172
            gpm:  0.49999832752018228275192537332430277953378515965116950931789058392583168065603455754741517172
            apm: [0.499998327520182282751925373324302779533785159651169509317890583925831680656034557547415173 +/- 5.61e-91]




|newpage|

.. method:: dist_arcsine.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an arcsine distribution: 

    .. math:: \mu'_{X}(r) = \frac{(r-0.5) (a+b) \mu'_{X}(r-1) - (r-1) a b \mu'_{X}(r-2)}{r}, \quad \mu'_{X}(0) = 1, \mu'_{X}(1) = \frac{a+b}{2}.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_arcsine(a, b).moments(k)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 0.5
            mpm, mu[1]: 0.5
            dpm, mu[1]: 0.5
            gpm, mu[1]: 0.5
            apm, mu[1]: 0.500000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[2]: 0.375
            mpm, mu[2]: 0.375
            dpm, mu[2]: 0.375
            gpm, mu[2]: 0.375
            apm, mu[2]: 0.375000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[3]: 0.3125
            mpm, mu[3]: 0.3125
            dpm, mu[3]: 0.3125
            gpm, mu[3]: 0.3125
            apm, mu[3]: 0.312500000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[4]: 0.2734375
            mpm, mu[4]: 0.2734375
            dpm, mu[4]: 0.2734375
            gpm, mu[4]: 0.2734375
            apm, mu[4]: 0.273437500000000000000000000000000000000000000000000000000000000000000000000000000000000000




|cr|

.. method:: dist_arcsine.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following an arcsine distribution. The cumulants are calculated from the moments (see :ref:`here <cumulants_from_rawmoments>` for the formula and examples).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_arcsine(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 0.5
            mpm, kappa[1]: 0.5
            dpm, kappa[1]: 0.5
            gpm, kappa[1]: 0.5
            apm, kappa[1]: 0.500000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[2]: 0.125
            mpm, kappa[2]: 0.125
            dpm, kappa[2]: 0.125
            gpm, kappa[2]: 0.125
            apm, kappa[2]: 0.125000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[3]: 0.0
            mpm, kappa[3]: 0.0
            dpm, kappa[3]: 0.0000
            gpm, kappa[3]: 0.0
            apm, kappa[3]: 0

            fpm, kappa[4]: -0.0234375
            mpm, kappa[4]: -0.0234375
            dpm, kappa[4]: -0.0234375
            gpm, kappa[4]: -0.0234375
            apm, kappa[4]: -0.0234375000000000000000000000000000000000000000000000000000000000000000000000000000000000000











