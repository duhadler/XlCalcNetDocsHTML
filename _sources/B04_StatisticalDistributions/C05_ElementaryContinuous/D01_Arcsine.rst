

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}





.. _rst_dist_arcsine: 

Boost: Arcsine Distribution 
-------------------------------------------------------------------------------

The following functions return the pdf, cdf, qtf or boost class of the arcsine distribution with endpoints `a \in \mathbb{R}` and `b \in \mathbb{R}`, and the support interval `(a, b)`.


See also  Wikipedia :cite:p:`WikipediaDis10`,  BoostMath :cite:p:`BoostDis10`.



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

    where ``ctx`` is ``fpm``, ``mpm``, ``ipm``, ``dec``, ``gmp`` or ``apm``.

    The arcsine distribution is a continuous probability distribution with endpoints `a \in \mathbb{R}` and `b \in \mathbb{R}`, `a<b`, and the support interval `(a, b)`.

    See also Wikipedia :cite:p:`WikipediaDis10`, MathWorld :cite:p:`WolframDis10`, BoostMath :cite:p:`BoostDis10`, :cite:t:`CharfunDis10`.


|cr|

.. method:: dist_arcsine.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{pdf}_X(x) = \frac{1}{\pi \sqrt{(x-a)(b-x)}}.

    An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).pdf(x)))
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





|cr|

.. method:: dist_arcsine.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{cdf}_X(x) = \frac{2}{\pi} \arcsin \left(\sqrt{\frac{x-a}{b-a}} \right).

    An example:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).cdf(x)))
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





|cr|

.. method:: dist_arcsine.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{sf}_X(x) = \frac{2}{\pi} \arccos \left(\sqrt{\frac{x-a}{b-a}} \right).

    An example:

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).sf(x)))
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




|cr|

.. method:: dist_arcsine.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 

    An example:

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).hf(x)))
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



|cr|

.. method:: dist_arcsine.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)

    An example:

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).chf(x)))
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




|cr|

.. method:: dist_arcsine.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{qtf}_X(q) = a + (b-a) \left( \sin \left( \tfrac{1}{2} \pi \cdot q\right) \right)^2


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; q = 0.9; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).qtf(q)))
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






|cr|

.. method:: dist_arcsine.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an arcsine distribution:

    .. math:: \text{isf}_X(q) = a + (b-a) \left( \cos \left( \tfrac{1}{2} \pi \cdot q\right) \right)^2


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; q = 0.9; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).isf(q)))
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




|cr|

.. method:: dist_arcsine.mode()

    Returns the mode of a random variable `X`, following an arcsine distribution. Since the arcsine distribution is U-shaped, the mode is not unique. Therefore Nan is returned:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).mode()))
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


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).median()))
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

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).variance()))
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

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).stdev()))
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


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).skewness()))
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

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).kurtosis()))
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

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).kurtosis_excess()))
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


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -10.1; b = 20.1; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).support_lower_endpoint()))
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

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -10.1; b = 20.1; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).support_upper_endpoint()))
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

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -10.1; b = 20.1; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).range_lower_endpoint()))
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

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -10.1; b = 20.1; gui.setdps(90)
        >>> for ctx in ctxlist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).range_upper_endpoint()))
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

.. method:: dist_arcsine.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an arcsine distribution:

    .. math:: C_X(t) = {}_1F_1\left( \frac{1}{2}; 1; it \right).


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(40)
        >>> for ctx in [fpm, mpm, dpm, gpm, apm]: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_arcsine(a, b).c_x(t)))
            fpm:  (0.855435669632944, 0.413222533525303)
            mpm:  (0.8554356696329441078534707991355584494062, 0.4132225335253034734199226496276470283376)
            dpm:  (0.8554356696329441078534707991355584494062, 0.4132225335253034734199226496276470283376)
            gpm:  (0.855435669632944107853470799135558449406196, 0.413222533525303473419922649627647028337599)
            apm: ([0.8554356696329441078534707991355584494062 +/- 6.30e-41], [0.4132225335253034734199226496276470283376 +/- 5.13e-41])





|cr|

.. method:: dist_arcsine.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an arcsine distribution:

    .. math:: M_X(t) =  {}_1F_1\left( \frac{1}{2}; 1; t \right).


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(90)
        >>> for ctx in [fpm, mpm, dpm, gpm, apm]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).m_x(t)))
            fpm:  1.64871851324938
            mpm:  1.64871851324938375075064398338914449688842944523320939055949630209084952626528550246011635
            dpm:  1.64871851324938375075064398338914449688842944523320939055949630209084952626528550246011635
            gpm:  1.6487185132493837507506439833891444968884294452332093905594963020908495262652855024601163501
            apm: [1.64871851324938375075064398338914449688842944523320939055949630209084952626528550246011635 +/- 2.68e-90]





|cr|

.. method:: dist_arcsine.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an arcsine distribution:

    .. math:: K_X(t) = \log \left[ {}_1F_1\left( \frac{1}{2}; 1; t \right) \right].


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(90)
        >>> for ctx in [fpm, mpm, dpm, gpm, apm]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_arcsine(a, b).k_x(t)))
            fpm:  0.499998327520182
            mpm:  0.499998327520182282751925373324302779533785159651169509317890583925831680656034557547415173
            dpm:  0.499998327520182282751925373324302779533785159651169509317890583925831680656034557547415172
            gpm:  0.49999832752018228275192537332430277953378515965116950931789058392583168065603455754741517172
            apm: [0.499998327520182282751925373324302779533785159651169509317890583925831680656034557547415173 +/- 5.61e-91]




|cr|

.. method:: dist_arcsine.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an arcsine distribution: 

    .. math:: \mu'_{X}(r) = \prod_{j=0}^{n-1} \frac{2j+1}{2j+2}.

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in [fpm, mpm, dpm, gpm, apm]:
        ...         mu = ctx.dist_arcsine(a, b).moments(k)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 0.5
            mpm, mu[1]: 0.5
            dpm, mu[1]: 0.5
            gpm, mu[1]: 0.5
            apm, mu[1]: 0.500000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[2]: 0.1875
            mpm, mu[2]: 0.1875
            dpm, mu[2]: 0.1875
            gpm, mu[2]: 0.1875
            apm, mu[2]: 0.187500000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[3]: 0.05859375
            mpm, mu[3]: 0.05859375
            dpm, mu[3]: 0.05859375
            gpm, mu[3]: 0.05859375
            apm, mu[3]: 0.0585937500000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[4]: 0.016021728515625
            mpm, mu[4]: 0.016021728515625
            dpm, mu[4]: 0.016021728515625
            gpm, mu[4]: 0.016021728515625
            apm, mu[4]: 0.0160217285156250000000000000000000000000000000000000000000000000000000000000000000000000000




|cr|

.. method:: dist_arcsine.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following an arcsine distribution. The cumulants are calculated from the moments (see :ref:`here <cumulants_from_rawmoments>` for the formula and examples).

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in [fpm, mpm, dpm, gpm, apm]:
        ...         kappa = ctx.dist_arcsine(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 0.5
            mpm, kappa[1]: 0.5
            dpm, kappa[1]: 0.5
            gpm, kappa[1]: 0.5
            apm, kappa[1]: 0.500000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[2]: -0.0625
            mpm, kappa[2]: -0.0625
            dpm, kappa[2]: -0.0625
            gpm, kappa[2]: -0.0625
            apm, kappa[2]: -0.0625000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[3]: 0.02734375
            mpm, kappa[3]: 0.02734375
            dpm, kappa[3]: 0.02734375
            gpm, kappa[3]: 0.02734375
            apm, kappa[3]: 0.0273437500000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[4]: -0.019134521484375
            mpm, kappa[4]: -0.019134521484375
            dpm, kappa[4]: -0.019134521484375
            gpm, kappa[4]: -0.019134521484375
            apm, kappa[4]: -0.0191345214843750000000000000000000000000000000000000000000000000000000000000000000000000000











