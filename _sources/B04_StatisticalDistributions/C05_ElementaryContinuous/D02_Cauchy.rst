

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_cauchy: 

Cauchy distribution 
-------------------------------------------------------------------------------



The Cauchy distribution is a continuous probability distribution  with parameters `a \in \mathbb{R}` (location), `b > 0` (scale), and the support interval `(-\infty, +\infty)`. 

See also Wikipedia :cite:p:`WikipediaDis11`, MathWorld :cite:p:`WolframDis11`, BoostMath :cite:p:`BoostDis11`, R (Statistical System) :cite:p:`RDis11`, :cite:t:`Ehrhardt2018` (3.9.4).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy.cs>`__. 


|cr|

.. _Ctx_CauchyPdf:

.. method:: math53.cauchy_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Cauchy distribution:

    .. math:: \text{pdf}(x) = \frac{1}{\pi b (1+((x-a)/b)^2)}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6;
        >>> print('math53:', math53.cauchy_pdf(a,b,x))
        >>> print(' dreal:', dreal.dist_cauchy(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_cauchy(a, b).pdf(x))
            math53: 0.23405138689984611
             dreal: 0.23405138689984611
               fpm: 0.23405138689984611


|cr|

.. _Ctx_CauchyCdf:

.. method:: math53.cauchy_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Cauchy distribution:

    .. math:: \text{cdf}(x) = \frac{1}{2} + \frac{1}{\pi} \arctan \left(\frac{x-a}{b} \right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6;
        >>> print('math53:', math53.cauchy_cdf(a,b,x))
        >>> print(' dreal:', dreal.dist_cauchy(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_cauchy(a, b).cdf(x))
            math53: 0.6720208696226306
             dreal: 0.6720208696226306
               fpm: 0.672020869622631



|cr|

.. _Ctx_CauchyQtf:

.. method:: math53.cauchy_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Cauchy distribution:

    .. math:: 

        \text{qtf}(q) =\begin{cases}
        a-b/\tan(\pi q), & q<0.5,\\
        a, &  q=0.5,\\
        a-b/\tan(\pi (1-q)) & q>0.5.
        \end{cases}

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; q = 0.9;
        >>> print('math53:', math53.cauchy_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_cauchy(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_cauchy(a, b).qtf(q))
            math53: 3.0776835371752544
             dreal: 3.0776835371752544
               fpm: 3.07768353717525



|cr|


.. py:class:: ctx.dist_cauchy(a, b)

    Returns an instance of the ``dist_cauchy`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_cauchy = mpm.dist_cauchy(a=4, b=5) # create a Cauchy distribution with a=4 and b=5
        >>> dist_cauchy.pdf(x=2) # evaluate the pdf at x=2
            mpf('0.054881014859274255')



|newpage|

.. method:: dist_cauchy.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a 
    Cauchy distribution:

    .. math:: \text{pdf}_X(x) = \frac{1}{\pi(1+((x-a)/b)^2)}.

    The following function from `D02_Cauchy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [-2, 0, 2], b = [4, 6, 8],  xlim = [-20, 20])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy/dreal_dist_cauchy_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).pdf(x)))
            fpm:  0.234051386899846
            mpm:  0.23405138689984608201306435790075641475655830255949477757009903538073058475621549
            dpm:  0.23405138689984608201306435790075641475655830255949477757009903538073058475621549
            gpm:  0.2340513868998460820130643579007564147565583025594947775700990353807305847562154932
            apm: [0.23405138689984608201306435790075641475655830255949477757009903538073058475621549 +/- 4.12e-81]
          sreal:  0.2340514
          dreal:  0.234051386899846
          ereal:  0.23405138689984608201
          qreal:  0.234051386899846082013064357900756
          oreal:  0.23405138689984608201306435790075641475655830255949477757009903538073058
          mreal:  0.23405138689984608201306435790075641475655830255949477757009903538073058475621549





|newpage|

.. method:: dist_cauchy.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a Cauchy distribution:

    .. math:: \text{cdf}_X(x) = \frac{1}{2} + \frac{1}{\pi} \arctan \left(\frac{x-a}{b} \right).


    The following function from `D02_Cauchy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [-2, 0, 2], b = [4, 6, 8],  xlim = [-20, 20])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy/dreal_dist_cauchy_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).cdf(x)))
            fpm:  0.672020869622631
            mpm:  0.67202086962263067453948711022686986488347538121899296500923856443744693986291792
            dpm:  0.67202086962263067453948711022686986488347538121899296500923856443744693986291794
            gpm:  0.6720208696226306745394871102268698648834753812189929650092385644374469398629179229
            apm: [0.67202086962263067453948711022686986488347538121899296500923856443744693986291792 +/- 6.70e-81]
          sreal:  0.6720209
          dreal:  0.672020869622631
          ereal:  0.67202086962263067453
          qreal:  0.67202086962263067453948711022687
          oreal:  0.67202086962263067453948711022686986488347538121899296500923856443744693
          mreal:  0.67202086962263067453948711022686986488347538121899296500923856443744693986291792







|newpage|

.. method:: dist_cauchy.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a Cauchy distribution:

    .. math:: \text{sf}_X(x) = 1 - \text{cdf}_X(x) = \frac{1}{2} - \frac{1}{\pi} \arctan \left(\frac{x-a}{b} \right).

    
    The following function from `D02_Cauchy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [-2, 0, 2], b = [4, 6, 8],  xlim = [-20, 20])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy/dreal_dist_cauchy_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).sf(x)))
            fpm:  0.327979130377369
            mpm:  0.32797913037736932546051288977313013511652461878100703499076143556255306013708208
            dpm:  0.32797913037736932546051288977313013511652461878100703499076143556255306013708206
            gpm:  0.3279791303773693254605128897731301351165246187810070349907614355625530601370820765
            apm: [0.32797913037736932546051288977313013511652461878100703499076143556255306013708208 +/- 6.35e-81]
          sreal:  0.3279791
          dreal:  0.327979130377369
          ereal:  0.32797913037736932545
          qreal:  0.32797913037736932546051288977313
          oreal:  0.32797913037736932546051288977313013511652461878100703499076143556255306
          mreal:  0.32797913037736932546051288977313013511652461878100703499076143556255306013708208




|newpage|

.. method:: dist_cauchy.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following a Cauchy distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D02_Cauchy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [-2, 0, 2], b = [4, 6, 8],  xlim = [-20, 20])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy/dreal_dist_cauchy_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).hf(x)))
            fpm:  0.713616706741521
            mpm:  0.7136167067415204947725305799270171887545184860853851305563981628128787619493825
            dpm:  0.71361670674152049477253057992701718875451848608538513055639816281287876194938253
            gpm:  0.7136167067415204947725305799270171887545184860853851305563981628128787619493825043
            apm: [0.7136167067415204947725305799270171887545184860853851305563981628128787619493825 +/- 1.41e-80]
          sreal:  0.7136167
          dreal:  0.713616706741521
          ereal:  0.7136167067415204948
          qreal:  0.713616706741520494772530579927017
          oreal:  0.71361670674152049477253057992701718875451848608538513055639816281287875
          mreal:  0.71361670674152049477253057992701718875451848608538513055639816281287876194938251




|newpage|

.. method:: dist_cauchy.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a Cauchy distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)
    

    The following function from `D02_Cauchy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [-2, 0, 2], b = [4, 6, 8],  xlim = [-20, 20])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy/dreal_dist_cauchy_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).chf(x)))
            fpm:  1.11480529952053
            mpm:  1.114805299520534529042990143443174315242610639111719252975683588420242495310739
            dpm:  1.1148052995205345290429901434431743152426106391117192529756835884202424953107390
            gpm:  1.114805299520534529042990143443174315242610639111719252975683588420242495310738974
            apm: [1.1148052995205345290429901434431743152426106391117192529756835884202424953107390 +/- 3.34e-80]
          sreal:  1.114805
          dreal:  1.11480529952053
          ereal:  1.1148052995205345291
          qreal:  1.11480529952053452904299014344317
          oreal:  1.1148052995205345290429901434431743152426106391117192529756835884202425
          mreal:  1.114805299520534529042990143443174315242610639111719252975683588420242495310739









|newpage|

.. method:: dist_cauchy.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a Cauchy distribution:

    .. math:: 

        \text{qtf}_X(q) =\begin{cases}
        a-b/\tan(\pi q), & q<0.5,\\
        a, &  q=0.5,\\
        a-b/\tan(\pi (1-q)) & q>0.5.
        \end{cases}


    The following function from `D02_Cauchy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [-2, 0, 2], b = [4, 6, 8], xlim = [0.0, 1.0], ylim = [-50, 50])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy/dreal_dist_cauchy_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).qtf(q)))
            fpm:  3.07768353717525
            mpm:  3.0776835371752534025702905760369098240067021435377924270391562503748632884950909
            dpm:  3.0776835371752534025702905760369098240067021435377924270391562503748632884950909
            gpm:  3.077683537175253402570290576036909824006702143537792427039156250374863288495090924
            apm: [3.077683537175253402570290576036909824006702143537792427039156250374863288495091 +/- 2.32e-79]
          sreal:  3.077683
          dreal:  3.07768353717525
          ereal:  3.0776835371752534016
          qreal:  3.07768353717525340257029057603691
          oreal:  3.0776835371752534025702905760369098240067021435377924270391562503748633
          mreal:  3.077683537175253402570290576036909824006702143537792427039156250374863288495091





|newpage|

.. method:: dist_cauchy.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a Cauchy distribution:

    .. math:: 

        \text{isf}_X(q) =\begin{cases}
        a+b/\tan(\pi q), & q<0.5,\\
        a, &  q=0.5,\\
        a+b/\tan(\pi (1-q)) & q>0.5.
        \end{cases}


    The following function from `D02_Cauchy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [-2, 0, 2], b = [4, 6, 8], xlim = [0.0, 1.0], ylim = [-50, 50])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy/dreal_dist_cauchy_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).isf(q)))
            fpm:  -3.07768353717525
            mpm:  -3.0776835371752534025702905760369098240067021435377924270391562503748632884950909
            dpm:  -3.0776835371752534025702905760369098240067021435377924270391562503748632884950909
            gpm:  -3.077683537175253402570290576036909824006702143537792427039156250374863288495090924
            apm: [-3.077683537175253402570290576036909824006702143537792427039156250374863288495091 +/- 2.32e-79]
          sreal:  -3.077683
          dreal:  -3.07768353717525
          ereal:  -3.0776835371752534016
          qreal:  -3.07768353717525340257029057603691
          oreal:  -3.0776835371752534025702905760369098240067021435377924270391562503748633
          mreal:  -3.077683537175253402570290576036909824006702143537792427039156250374863288495091




|newpage|

.. method:: dist_cauchy.mode()

    Returns the mode of a random variable `X`, following an Cauchy distribution. 

    .. math:: \text{mode}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).mode()))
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

.. method:: dist_cauchy.median()

    Returns the median of a random variable `X`, following an Cauchy distribution:

    .. math:: \text{median}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).median()))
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

.. method:: dist_cauchy.mean()

    Returns ``NaN``, since the mean does not exist.



|cr|

.. method:: dist_cauchy.variance()

    Returns ``NaN``, since the variance does not exist.



|cr|

.. method:: dist_cauchy.stdev()

    Returns ``NaN``, since the standard deviation does not exist.



|cr|

.. method:: dist_cauchy.skewness()

    Returns ``NaN``, since the skewness does not exist.


|cr|

.. method:: dist_cauchy.kurtosis()

    Returns ``NaN``, since the kurtosis does not exist.


|cr|

.. method:: dist_cauchy.kurtosis_excess()

    Returns ``NaN``, since the kurtosis excess does not exist.



|cr|

.. method:: dist_cauchy.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Cauchy distribution:

    .. math:: \text{SupportLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).support_lower_endpoint()))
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

.. method:: dist_cauchy.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Cauchy distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).support_upper_endpoint()))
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

.. method:: dist_cauchy.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Cauchy distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).range_lower_endpoint()))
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

.. method:: dist_cauchy.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Cauchy distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_cauchy(a, b).range_upper_endpoint()))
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

.. method:: dist_cauchy.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a Cauchy distribution:

    .. math:: C_X(t) =  \exp(a \cdot i t - b |t|).


    The following function from `D02_Cauchy.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [-2], b = [4], tlim = [-2, 2])
            print('</H2>')




    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D02_Cauchy/fpm_dist_cauchy_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -2; b = 4; t = 0.5; gui.setdps(35)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_cauchy(a, b).c_x(t)))
            fpm:  (0.0731219655980596, -0.113880714064368)
            mpm:  (0.073121965598059632365991398510155985, -0.11388071406436808922861893029680009)
            dpm:  (0.073121965598059632365991398510155985, -0.11388071406436808922861893029680009)
            gpm:  (0.073121965598059632365991398510155985274, -0.11388071406436808922861893029680008554)
            apm: ([0.073121965598059632365991398510155985 +/- 4.95e-37], [-0.11388071406436808922861893029680009 +/- 5.03e-36])


|newpage|

.. method:: dist_cauchy.m_x(t)

    Returns ``NaN``, since the moment generating function does not exist.



.. method:: dist_cauchy.k_x(t)

    Returns ``NaN``, since the cumulant generating function does not exist.




.. method:: dist_cauchy.moments(k)

    Returns ``NaN``, since moments do not exist.



.. method:: dist_cauchy.cumulants(k)

    Returns ``NaN``, since cumulants do not exist.



