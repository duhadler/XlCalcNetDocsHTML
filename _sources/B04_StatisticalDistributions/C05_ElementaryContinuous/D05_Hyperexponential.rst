

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_hyperexponential: 

Hyperexponential Distribution
-------------------------------------------------------------------------------

The hyperexponential distribution is a continuous probability mixture distribution with weights `w_j > 0`, 
rate parameters `\lambda_j > 0`, `j=1 \ldots k`, and the support interval `(0, +\infty)`. 
The weights are interpreted as relative weights, to ensure that `\sum_{j=1}^{k} w_j = 1`.

It is called the hyperexponential distribution as it has a coefficient of variation greater than one, compared to the hypoexponential distribution which has coefficient of variation less than one and the exponential distribution which has coefficient of variation of one. 

See also Wikipedia :cite:p:`WikipediaDis44`, MathWorld :cite:p:`WolframDis44`, BoostMath :cite:p:`BoostDis44`.

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential.cs>`__. 




|cr|

.. _Ctx_HyperexpPdf:

.. method:: math53.hyperexponential_pdf(wj, lj, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the hyperexponential distribution:

    .. math:: \text{pdf}(x) = \sum_{j=1}^{k} w_j \cdot \lambda_j e^{-\lambda_j x}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; x = 0.75
        >>> print('math53:', math53.hyperexponential_pdf(wj, lj, x))
        >>> print(' dreal:', dreal.dist_hyperexponential(wj, lj).pdf(x))
        >>> print('   fpm:', fpm.dist_hyperexponential(wj, lj).pdf(x))
            math53: 0.4539282442201639
             dreal: 0.4539282442201639
               fpm: 0.4539282442201639


|cr|

.. _Ctx_HyperexpCdf:

.. method:: math53.hyperexponential_cdf(wj, lj, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the hyperexponential distribution:

    .. math:: \text{cdf}(x) = \sum_{j=1}^{k} w_j (1-e^{-\lambda_j x}) =  -\sum_{j=1}^{k} w_j \cdot \mathrm{expm1}(-\lambda_j x).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; x = 0.75
        >>> print('math53:', math53.hyperexponential_cdf(wj, lj, x))
        >>> print(' dreal:', dreal.dist_hyperexponential(wj, lj).cdf(x))
        >>> print('   fpm:', fpm.dist_hyperexponential(wj, lj).cdf(x))
            math53: 0.5585059447403262
             dreal: 0.5585059447403262
               fpm: 0.558505944740326



|cr|

.. _Ctx_HyperexpQtf:

.. method:: math53.hyperexponential_qtf(wj, lj, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the hyperexponential distribution:

    There is no known closed form for `\text{qtf}(q)`. The function is computed  with the starting value `x_0 = -\mathrm{log1p}(-q) \sum_{j=1}^{k} (w_j/\lambda_j)` using Newton iterations.

    The following example shows both forms of the syntax:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; q = 0.9
        >>> print('math53:', math53.hyperexponential_qtf(wj, lj, q))
        >>> print(' dreal:', dreal.dist_hyperexponential(wj, lj).qtf(q))
        >>> print('   fpm:', fpm.dist_hyperexponential(wj, lj).qtf(q))
            math53: 2.41443779772006
             dreal: 2.41443779772006
               fpm: 2.41443779772006



|cr|


.. py:class:: ctx.dist_hyperexponential(wj, lj)

    Returns an instance of the ``dist_hyperexponential`` class. An example:

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> dist_hyperexponential = mpm.dist_hyperexponential(w=[0.5, 0.5], l=[1, 2]) # create a hyperexponential distribution
        >>> dist_hyperexponential.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.57560002995921533')



|newpage|

.. method:: dist_hyperexponential.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a hyperexponential distribution:

    .. math:: \text{pdf}_X(x) = \sum_{j=1}^{k} w_j \cdot \lambda_j e^{-\lambda_j x}.

    The following function from `D05_Hyperexponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        print('<H2 Title="demo_manual_plot_pdf()">')
        gui_plot(ctx = dreal, target = 'pdf', xlim = [0.0, 2], \
            wlist = [[0.2, 0.3, 0.5], [0.3, 0.3, 0.4], [0.6, 0.3, 0.1]], \
            llist = [[0.5, 1.0, 1.5], [1.5, 2.0, 3.5], [2.5, 4.0, 6.5]])
        print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential/dreal_dist_hyperexponential_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; x = 0.75; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).pdf(x)))
            fpm:  0.453928244220164
            mpm:  0.453928244220163929343735302301985726859647855921732903730962
            dpm:  0.453928244220163929343735302301985726859647855921732903730961
            gpm:  0.453928244220163929343735302301985726859647855921732903730961667
            apm: [0.453928244220163929343735302301985726859647855921732903730962 +/- 6.20e-61]
          sreal:  0.4539283
          dreal:  0.453928244220164
          ereal:  0.45392824422016392935
          qreal:  0.453928244220163929343735302301986
          oreal:  0.45392824422016392934373530230198572685964785592173290373096169707342396
          mreal:  0.453928244220163929343735302301985726859647855921732903730962



|newpage|


.. method:: dist_hyperexponential.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a hyperexponential distribution:

    .. math:: \text{cdf}_X(x) = \sum_{j=1}^{k} w_j (1-e^{-\lambda_j x}) =  -\sum_{j=1}^{k} w_j \cdot \mathrm{expm1}(-\lambda_j x).


    The following function from `D05_Hyperexponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', xlim = [0.0, 2], \
                wlist = [[0.2, 0.3, 0.5], [0.3, 0.3, 0.4], [0.6, 0.3, 0.1]], \
                llist = [[0.5, 1.0, 1.5], [1.5, 2.0, 3.5], [2.5, 4.0, 6.5]])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential/dreal_dist_hyperexponential_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; x = 0.75; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).cdf(x)))
            fpm:  0.558505944740326
            mpm:  0.558505944740326283251011498151480912071927468302194253382106
            dpm:  0.558505944740326283251011498151480912071927468302194253382106
            gpm:  0.558505944740326283251011498151480912071927468302194253382105522
            apm: [0.558505944740326283251011498151480912071927468302194253382105 +/- 7.25e-61]
          sreal:  0.558506
          dreal:  0.558505944740326
          ereal:  0.55850594474032628329
          qreal:  0.558505944740326283251011498151481
          oreal:  0.5585059447403262832510114981514809120719274683021942533821054889041807
          mreal:  0.558505944740326283251011498151480912071927468302194253382106




|newpage|

.. method:: dist_hyperexponential.sf(x)

    Returns `\text{sf}_X(x)`, the survival function function (sf) of a random variable `X`, following a hyperexponential distribution:

    .. math:: \text{sf}_X(x) = 1 - \sum_{j=1}^{k} w_j (1-e^{-\lambda_j x}) = \sum_{j=1}^{k} w_j \cdot \exp(-\lambda_j x).


    The following function from `D05_Hyperexponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', xlim = [0.0, 2], \
                wlist = [[0.2, 0.3, 0.5], [0.3, 0.3, 0.4], [0.6, 0.3, 0.1]], \
                llist = [[0.5, 1.0, 1.5], [1.5, 2.0, 3.5], [2.5, 4.0, 6.5]])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential/dreal_dist_hyperexponential_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; x = 0.75; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).sf(x)))
            fpm:  0.441494055259674
            mpm:  0.441494055259673716748988501848519087928072531697805746617894
            dpm:  0.441494055259673716748988501848519087928072531697805746617894
            gpm:  0.441494055259673716748988501848519087928072531697805746617894478
            apm: [0.441494055259673716748988501848519087928072531697805746617894 +/- 6.75e-61]
          sreal:  0.441494
          dreal:  0.441494055259674
          ereal:  0.44149405525967371676
          qreal:  0.441494055259673716748988501848519
          oreal:  0.44149405525967371674898850184851908792807253169780574661789451109581931
          mreal:  0.441494055259673716748988501848519087928072531697805746617894




|newpage|

.. method:: dist_hyperexponential.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an hyperexponential distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D05_Hyperexponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', xlim = [0.0, 2], \
                wlist = [[0.2, 0.3, 0.5], [0.3, 0.3, 0.4], [0.6, 0.3, 0.1]], \
                llist = [[0.5, 1.0, 1.5], [1.5, 2.0, 3.5], [2.5, 4.0, 6.5]])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential/dreal_dist_hyperexponential_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; x = 0.75; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).hf(x)))
            fpm:  1.02816388762738
            mpm:  1.02816388762738105548543323064067041291258342023229971841166
            dpm:  1.02816388762738105548543323064067041291258342023229971841166
            gpm:  1.02816388762738105548543323064067041291258342023229971841166196
            apm: [1.02816388762738105548543323064067041291258342023229971841166 +/- 3.07e-60]
          sreal:  1.028164
          dreal:  1.02816388762738
          ereal:  1.0281638876273810555
          qreal:  1.02816388762738105548543323064067
          oreal:  1.0281638876273810554854332306406704129125834202322997184116619193538205
          mreal:  1.02816388762738105548543323064067041291258342023229971841166




|newpage|

.. method:: dist_hyperexponential.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an hyperexponential distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D05_Hyperexponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', xlim = [0.0, 2], \
                wlist = [[0.2, 0.3, 0.5], [0.3, 0.3, 0.4], [0.6, 0.3, 0.1]], \
                llist = [[0.5, 1.0, 1.5], [1.5, 2.0, 3.5], [2.5, 4.0, 6.5]])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential/dreal_dist_hyperexponential_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; x = 0.75; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).chf(x)))
            fpm:  0.817590723899276
            mpm:  0.817590723899275738317830664023760253971461284749858656165553
            dpm:  0.817590723899275738317830664023760253971461284749858656165555
            gpm:  0.81759072389927573831783066402376025397146128474985865616555252
            apm: [0.81759072389927573831783066402376025397146128474985865616555 +/- 3.28e-60]
          sreal:  0.8175907
          dreal:  0.817590723899276
          ereal:  0.81759072389927573831
          qreal:  0.81759072389927573831783066402376
          oreal:  0.81759072389927573831783066402376025397146128474985865616555240403030904
          mreal:  0.817590723899275738317830664023760253971461284749858656165553








|newpage|

.. method:: dist_hyperexponential.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function function (qtf) of a random variable `X`, following a hyperexponential distribution.

    There is no known closed form for `\text{qtf}_X(q)`. The function is computed  with the starting value `x_0 = -\mathrm{log1p}(-q) \sum_{j=1}^{k} (w_j/\lambda_j)` using Newton iterations.


    The following function from `D05_Hyperexponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', xlim = [0.0, 1], \
                wlist = [[0.2, 0.3, 0.5], [0.3, 0.3, 0.4], [0.6, 0.3, 0.1]], \
                llist = [[0.5, 1.0, 1.5], [1.5, 2.0, 3.5], [2.5, 4.0, 6.5]])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential/dreal_dist_hyperexponential_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; q = 0.9; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).qtf(q)))
            fpm:  2.41443779772006
            mpm:  2.41443779772006029590424230828061
            dpm:  2.41443779772006029590424230828061
            gpm:  2.41443779772006029590424230828060999999999999999999999999999989
            apm: [2.41443779772006029590424230828061000000000000000000000000000 +/- 4.17e-61]
          sreal:  2.414437
          dreal:  2.41443779772006
          ereal:  2.4144377977200602956
          qreal:  2.41443779772006029590424230828061
          oreal:  2.4144377977200602959042423082806058453696220592151151840065337820356362
          mreal:  2.41443779772006029590424230828060584536962205921511518400653




|newpage|

.. method:: dist_hyperexponential.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function function (isf) of a random variable `X`, following a hyperexponential distribution.

    There is no known closed form for `\text{isf}_X(q)`. The function is computed  with the starting value `x_0 = -\log(q) \sum_{j=1}^{k} (w_j/\lambda_j)` using Newton iterations.


    The following function from `D05_Hyperexponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', xlim = [0.0, 1], \
                wlist = [[0.2, 0.3, 0.5], [0.3, 0.3, 0.4], [0.6, 0.3, 0.1]], \
                llist = [[0.5, 1.0, 1.5], [1.5, 2.0, 3.5], [2.5, 4.0, 6.5]])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential/dreal_dist_hyperexponential_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; q = 0.9; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).isf(q)))
            fpm:  0.0921851471180063
            mpm:  0.0921851471180063444361288855060343
            dpm:  0.0921851471180063444361288855060343
            gpm:  0.0921851471180063444361288855060342999999999999999999999999999998
            apm: [0.0921851471180063444361288855060343000000000000000000000000000 +/- 9.99e-63]
          sreal:  0.09218518
          dreal:  0.0921851471180063
          ereal:  0.092185147118006344475
          qreal:  0.0921851471180063444361288855060343
          oreal:  0.092185147118006344436128885506034395762804642267908222666280418411754208
          mreal:  0.0921851471180063444361288855060343957628046422679082226662809





|newpage|

.. method:: dist_hyperexponential.mode()

    Returns the mode of a random variable `X`, following an hyperexponential distribution. 

    .. math:: \text{mode}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).mode()))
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

.. method:: dist_hyperexponential.median()

    Returns the median of a random variable `X`, following an hyperexponential distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).median()))
            fpm:  0.630143261421538
            mpm:  0.630143261421538320739550788925448
            dpm:  0.630143261421538320739550788925448
            gpm:  0.630143261421538320739550788925447999999999999999999999999999962
            apm: [0.630143261421538320739550788925448000000000000000000000000000 +/- 1.17e-61]
          sreal:  0.6301433
          dreal:  0.630143261421539
          ereal:  0.63014326142153832073
          qreal:  0.630143261421538320739550788925448
          oreal:  0.63014326142153832073955078892544756233805086336942223428231165306492965
          mreal:  0.630143261421538320739550788925447562338050863369422234282312



|cr|

.. method:: dist_hyperexponential.mean()

    Returns the mean of a random variable `X`, following an hyperexponential distribution:


    .. math:: \text{mean}_X = \mu'_1

    where `\mu'_1` is the first raw moment of the distribution (see below).


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).mean()))
            fpm:  1.03333333333333
            mpm:  1.03333333333333333333333333333333333333333333333333333333333
            dpm:  1.03333333333333333333333333333333333333333333333333333333333
            gpm:  1.03333333333333333333333333333333333333333333333333333333333331
            apm: [1.03333333333333333333333333333333333333333333333333333333333 +/- 3.70e-60]
          sreal:  1.033333
          dreal:  1.03333333333333
          ereal:  1.0333333333333333334
          qreal:  1.03333333333333333333333333333333
          oreal:  1.0333333333333333333333333333333333333333333333333333333333333333333333
          mreal:  1.03333333333333333333333333333333333333333333333333333333333



|cr|

.. method:: dist_hyperexponential.variance()

    Returns the variance of a random variable `X`, following an hyperexponential distribution:

    .. math:: \text{variance}_X = \mu'_2 - (\mu'_1)^2

    where `\mu'_1` and `\mu'_2` are the first and second raw moments of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).variance()))
            fpm:  1.57666666666667
            mpm:  1.57666666666666666666666666666666666666666666666666666666667
            dpm:  1.57666666666666666666666666666666666666666666666666666666667
            gpm:  1.57666666666666666666666666666666666666666666666666666666666677
            apm: [1.57666666666666666666666666666666666666666666666666666666667 +/- 5.75e-60]
          sreal:  1.576666
          dreal:  1.57666666666667
          ereal:  1.5766666666666666666
          qreal:  1.57666666666666666666666666666667
          oreal:  1.5766666666666666666666666666666666666666666666666666666666666666666667
          mreal:  1.57666666666666666666666666666666666666666666666666666666667



|cr|

.. method:: dist_hyperexponential.stdev()

    Returns the standard deviation of a random variable `X`, following an hyperexponential distribution:

    .. math:: \text{stdev}_X = \sigma_X = \sqrt{\text{variance}_X}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).stdev()))
            fpm:  1.25565388012249
            mpm:  1.25565388012249086772688611211482146535950491269022058001465
            dpm:  1.25565388012249086772688611211482146535950491269022058001465
            gpm:  1.2556538801224908677268861121148214653595049126902205800146485
            apm: [1.25565388012249086772688611211482146535950491269022058001465 +/- 2.82e-60]
          sreal:  1.255654
          dreal:  1.25565388012249
          ereal:  1.2556538801224908677
          qreal:  1.25565388012249086772688611211482
          oreal:  1.2556538801224908677268861121148214653595049126902205800146483992723778
          mreal:  1.25565388012249086772688611211482146535950491269022058001465



|cr|

.. method:: dist_hyperexponential.skewness()

    Returns the skewness of a random variable `X`, following an hyperexponential distribution:


    .. math:: \text{skewness}_X = \frac{\mu'_3 - 3\mu'_1\mu'_2 + 2{\mu'_1}^3}{\sigma_X^3}

    where `\mu'_1`, `\mu'_2`, and `\mu'_3` are the first, second, and third raw moments of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).skewness()))
            fpm:  3.18113874499638
            mpm:  3.18113874499638092111460991163756854069969970162816752807863
            dpm:  3.18113874499638092111460991163756854069969970162816752807863
            gpm:  3.18113874499638092111460991163756854069969970162816752807862513
            apm: [3.1811387449963809211146099116375685406996997016281675280786 +/- 4.26e-59]
          sreal:  3.181139
          dreal:  3.18113874499638
          ereal:  3.1811387449963809215
          qreal:  3.18113874499638092111460991163757
          oreal:  3.1811387449963809211146099116375685406996997016281675280786255262553305
          mreal:  3.18113874499638092111460991163756854069969970162816752807863


|cr|

.. method:: dist_hyperexponential.kurtosis()

    Returns the kurtosis of a random variable `X`, following an hyperexponential distribution:


    .. math:: \text{kurtosis}_X = \frac{\mu'_4 - 4\mu'_1\mu'_3 + 6{\mu'_1}^2\mu'_2 - 3{\mu'_1}^4}{\sigma_X^4}

    where `\mu'_1`, `\mu'_2`, `\mu'_3`, and `\mu'_4` are the first, second, third, and fourth raw moments of the distribution (see below).

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).kurtosis()))
            fpm:  19.7507386168087
            mpm:  19.7507386168087284169687434351380464758703610171233948214134
            dpm:  19.7507386168087284169687434351380464758703610171233948214134
            gpm:  19.7507386168087284169687434351380464758703610171233948214133999
            apm: [19.750738616808728416968743435138046475870361017123394821413 +/- 5.30e-58]
          sreal:  19.75074
          dreal:  19.7507386168087
          ereal:  19.750738616808728417
          qreal:  19.750738616808728416968743435138
          oreal:  19.75073861680872841696874343513804647587036101712339482141340639791891
          mreal:  19.7507386168087284169687434351380464758703610171233948214134


|cr|

.. method:: dist_hyperexponential.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an hyperexponential distribution:

    .. math:: \text{KurtosisExcess}_X =  \sqrt{\text{Kurtosis}_X} - 3

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).kurtosis_excess()))
            fpm:  16.7507386168087
            mpm:  16.7507386168087284169687434351380464758703610171233948214134
            dpm:  16.7507386168087284169687434351380464758703610171233948214134
            gpm:  16.7507386168087284169687434351380464758703610171233948214133999
            apm: [16.750738616808728416968743435138046475870361017123394821413 +/- 5.30e-58]
          sreal:  16.75074
          dreal:  16.7507386168087
          ereal:  16.750738616808728417
          qreal:  16.750738616808728416968743435138
          oreal:  16.75073861680872841696874343513804647587036101712339482141340639791891
          mreal:  16.7507386168087284169687434351380464758703610171233948214134


|cr|

.. method:: dist_hyperexponential.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an hyperexponential distribution:

    .. math:: \text{SupportLowerEndpoint}_X = \text{ctx.lowestvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).support_lower_endpoint()))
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

.. method:: dist_hyperexponential.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an hyperexponential distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).support_upper_endpoint()))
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

.. method:: dist_hyperexponential.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an hyperexponential distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).range_lower_endpoint()))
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

.. method:: dist_hyperexponential.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an hyperexponential distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).range_upper_endpoint()))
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

.. method:: dist_hyperexponential.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a hyperexponential distribution:

    .. math:: C_X(t) = \sum_{j=1}^{k} w_j \frac{\lambda_j}{\lambda_j - it}.


    The following function from `D05_Hyperexponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', tlim = [-3, 3], \
                wlist = [[0.2, 0.3, 0.5]], \
                llist = [[0.5, 1.0, 1.5]])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential/fpm_dist_hyperexponential_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; t = 0.9; gui.setdps(35)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_hyperexponential(wj, lj).c_x(t)))
            fpm:  (0.580562726497875, 0.454665166389708)
            mpm:  (0.58056272649787528896683243296276084, 0.4546651663897081818237562928851307)
            dpm:  (0.58056272649787528896683243296276084, 0.45466516638970818182375629288513070)
            gpm:  (0.58056272649787528896683243296276083715, 0.45466516638970818182375629288513070189)
            apm: ([0.58056272649787528896683243296276084 +/- 8.98e-36], [0.45466516638970818182375629288513070 +/- 4.47e-36])




|newpage|

.. method:: dist_hyperexponential.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a hyperexponential distribution:

    .. math:: M_X(t) =  \sum_{j=1}^{k} w_j \frac{\lambda_j}{\lambda_j - t}, \quad \text{for } \min(\lambda_j)>t.


    The following function from `D05_Hyperexponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', xlim = [-2, 0.9], \
                wlist = [[0.2, 0.3, 0.5], [0.3, 0.3, 0.4], [0.6, 0.3, 0.1]], \
                llist = [[1.5, 1.0, 1.5], [1.5, 2.0, 3.5], [2.5, 4.0, 6.5]])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential/fpm_dist_hyperexponential_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; t = 0.1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).m_x(t)))
            fpm:  1.11904761904762
            mpm:  1.1190476190476190476190476190476190476190476190476190476190476190476190476190476
            dpm:  1.1190476190476190476190476190476190476190476190476190476190476190476190476190476
            gpm:  1.119047619047619047619047619047619047619047619047619047619047619047619047619047619
            apm: [1.1190476190476190476190476190476190476190476190476190476190476190476190476190476 +/- 2.93e-80]





|newpage|

.. method:: dist_hyperexponential.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following a hyperexponential distribution:

    .. math:: K_X(t) = \log \left[ \sum_{j=1}^{k} w_j \frac{\lambda_j}{\lambda_j - t}  \right], \quad \text{for } \min(\lambda_j)>t.


    The following function from `D05_Hyperexponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', xlim = [-2, 0.9], \
                wlist = [[0.2, 0.3, 0.5], [0.3, 0.3, 0.4], [0.6, 0.3, 0.1]], \
                llist = [[1.5, 1.0, 1.5], [1.5, 2.0, 3.5], [2.5, 4.0, 6.5]])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D05_Hyperexponential/fpm_dist_hyperexponential_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; t = 0.1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hyperexponential(wj, lj).k_x(t)))
            fpm:  0.11247798342669
            mpm:  0.11247798342669028090312056794829170653597508025535813888574385373835043556542812
            dpm:  0.11247798342669028090312056794829170653597508025535813888574385373835043556542811
            gpm:  0.1124779834266902809031205679482917065359750802553581388857438537383504355654281225
            apm: [0.1124779834266902809031205679482917065359750802553581388857438537383504355654281 +/- 3.15e-80]






|newpage|

.. method:: dist_hyperexponential.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following a hyperexponential distribution: 

    .. math::  \mu_{X}(r) = r! \sum_{j=1}^{k}\frac{w_j}{\lambda_j^r} 


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
                mu = ctx.dist_hyperexponential(wj, lj).moments(i)
                print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 1.0333333333333332
            mpm, mu[1]: 1.033333333333333333333333333333333333333333333333333333333333333333333
            dpm, mu[1]: 1.033333333333333333333333333333333333333333333333333333333333333333333
            gpm, mu[1]: 1.033333333333333333333333333333333333333333333333333333333333333333333347
            apm, mu[1]: [1.033333333333333333333333333333333333333333333333333333333333333333333 +/- 3.83e-70]

            fpm, mu[2]: 2.644444444444445
            mpm, mu[2]: 2.644444444444444444444444444444444444444444444444444444444444444444444
            dpm, mu[2]: 2.644444444444444444444444444444444444444444444444444444444444444444444
            gpm, mu[2]: 2.644444444444444444444444444444444444444444444444444444444444444444444472
            apm, mu[2]: [2.644444444444444444444444444444444444444444444444444444444444444444444 +/- 5.81e-70]

            fpm, mu[3]: 12.28888888888889
            mpm, mu[3]: 12.28888888888888888888888888888888888888888888888888888888888888888889
            dpm, mu[3]: 12.28888888888888888888888888888888888888888888888888888888888888888889
            gpm, mu[3]: 12.28888888888888888888888888888888888888888888888888888888888888888888894
            apm, mu[3]: [12.28888888888888888888888888888888888888888888888888888888888888888889 +/- 2.32e-69]

            fpm, mu[4]: 86.37037037037037
            mpm, mu[4]: 86.37037037037037037037037037037037037037037037037037037037037037037037
            dpm, mu[4]: 86.37037037037037037037037037037037037037037037037037037037037037037036
            gpm, mu[4]: 86.37037037037037037037037037037037037037037037037037037037037037037037028
            apm, mu[4]: [86.37037037037037037037037037037037037037037037037037037037037037037037 +/- 8.33e-69]





|newpage|

.. method:: dist_hyperexponential.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following a hyperexponential distribution. The cumulants are calculated from the moments. 


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> wj = [0.2, 0.3, 0.5]; lj = [0.5, 1.0, 1.5]; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
                kappa = ctx.dist_hyperexponential(wj, lj).cumulants(i)
                print(ctx.fmtname + ', mu['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, mu[1]: 1.0333333333333332
            mpm, mu[1]: 1.033333333333333333333333333333333333333333333333333333333333333333333
            dpm, mu[1]: 1.033333333333333333333333333333333333333333333333333333333333333333333
            gpm, mu[1]: 1.033333333333333333333333333333333333333333333333333333333333333333333347
            apm, mu[1]: [1.033333333333333333333333333333333333333333333333333333333333333333333 +/- 3.83e-70]

            fpm, mu[2]: 1.5766666666666673
            mpm, mu[2]: 1.576666666666666666666666666666666666666666666666666666666666666666667
            dpm, mu[2]: 1.576666666666666666666666666666666666666666666666666666666666666666667
            gpm, mu[2]: 1.576666666666666666666666666666666666666666666666666666666666666666666663
            apm, mu[2]: [1.576666666666666666666666666666666666666666666666666666666666666666667 +/- 6.68e-70]

            fpm, mu[3]: 6.297851851851851
            mpm, mu[3]: 6.297851851851851851851851851851851851851851851851851851851851851851852
            dpm, mu[3]: 6.297851851851851851851851851851851851851851851851851851851851851851855
            gpm, mu[3]: 6.297851851851851851851851851851851851851851851851851851851851851851851855
            apm, mu[3]: [6.29785185185185185185185185185185185185185185185185185185185185185185 +/- 4.15e-69]

            fpm, mu[4]: 41.64028888888888
            mpm, mu[4]: 41.64028888888888888888888888888888888888888888888888888888888888888889
            dpm, mu[4]: 41.64028888888888888888888888888888888888888888888888888888888888888888
            gpm, mu[4]: 41.64028888888888888888888888888888888888888888888888888888888888888888813
            apm, mu[4]: [41.6402888888888888888888888888888888888888888888888888888888888888889 +/- 3.32e-68]





