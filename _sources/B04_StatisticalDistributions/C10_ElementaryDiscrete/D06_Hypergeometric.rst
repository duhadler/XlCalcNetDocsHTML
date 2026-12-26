

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_hypergeometric: 

Hypergeometric distribution 
===============================================================================


The hypergeometric distribution is a discrete (lattice) probability distribution  with `k` successes (random draws for which the object drawn has a specified feature) in `n \in \{0, 1 ,2, \ldots, N \}` draws, without replacement, from a finite population of size `N \in \{0, 1 ,2, \ldots \}`` that contains exactly `K \in \{0, 1 ,2, \ldots, N \}` objects with that feature, wherein each draw is either a success or a failure, and the support interval `(\max(0,n+K-N), \min(K,n))`.

See also  Wikipedia :cite:p:`WikipediaDis35`, MathWorld :cite:p:`WolframDis35`, BoostMath :cite:p:`BoostDis35`, R (Statistical System) :cite:p:`RDis35`, :cite:t:`Berkopec2007`, :cite:t:`Johnson2005` page 251,  :cite:t:`Ehrhardt2018` (3.9.11).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric.cs>`__. 





|cr|

.. _Ctx_HypergeoPmf:

.. method:: math53.hypergeometric_pmf(r, n, N, k)

    Returns `\text{pmf}(k)`, the value of the probability mass function (:ref:`Pmf <Dist_Pmf>`) of the hypergeometric distribution. 

    .. math:: \text{pmf}_X(k) = \frac{\displaystyle\binom{K}{k} \binom{N-K}{n-k}}{\displaystyle\binom{N}{n}}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 50; K = 70; N = 500;  x = 8
        >>> print('math53:', math53.hypergeometric_pmf(n, K, N, x))
        >>> print(' dreal:', dreal.dist_hypergeometric(n, K, N).pmf(x))
        >>> print('   fpm:', fpm.dist_hypergeometric(n, K, N).pmf(x))
            math53: 0.14775241966527114
             dreal: 0.14775241966527108
               fpm: 0.14775241966527108



|cr|

.. _Ctx_HypergeoCdf:

.. method:: math53.hypergeometric_cdf(r, n, N, k)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the hypergeometric distribution:

    .. math:: \text{cdf}_X(k) = \sum_{j=\max(0,n+K-N)}^{k} \text{pmf}_X(j).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 50; K = 70; N = 500;  x = 8
        >>> print('math53:', math53.hypergeometric_cdf(n, K, N, x))
        >>> print(' dreal:', dreal.dist_hypergeometric(n, K, N).cdf(x))
        >>> print('   fpm:', fpm.dist_hypergeometric(n, K, N).cdf(x))
            math53: 0.7480712325069646
             dreal: 0.7480712325069645
               fpm: 0.748071232506964



|cr|

.. _Ctx_HypergeoQtf:

.. method:: math53.hypergeometric_qtf(r, n, N, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the hypergeometric distribution:

    There is no known closed exact form for `\text{qtf}(q)` or `\text{isf}(q)`.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 50; K = 70; N = 500; q = 0.9;
        >>> print('math53:', math53.hypergeometric_qtf(n, K, N, q))
        >>> print(' dreal:', dreal.dist_hypergeometric(n, K, N).qtf(q))
        >>> print('   fpm:', fpm.dist_hypergeometric(n, K, N).qtf(q))
            math53: 10.0
             dreal: 10.0
               fpm: 10.0




|cr|


.. py:class:: ctx.dist_hypergeometric(n, K, N)

    Returns an ``dist_hypergeometric`` object, which gives access to the functions described below:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_hypergeometric = mpm.dist_hypergeometric(n=10, K=5, N=20) # create a hypergeometric distribution with the specified parameters
        >>> dist_hypergeometric.pmf(k=0) # evaluate the pmf at x=0
            mpf('0.016253869969040248')




|newpage|

.. method:: dist_hypergeometric.pmf(x)

    Returns `\text{pmf}_X(x)`, the probability mass function (pmf) of a random variable `X`, following a hypergeometric distribution:


    .. math:: \text{pmf}_X(x) =   \binom{K}{k}  \binom{N-K}{n-k}  \bigg/  \binom{N}{n} .



    The following recursions are used for the PMF:

    .. math:: f(k+1)= \frac{(n_1 - k)(n-k)}{(k+1)(n_2 - n+k+1} f(k)

    .. math:: f(k-1)= \frac{k(n_2 - n + k)}{(n_1 - k+1)(n-k+1} f(k)


    The following function from `D06_Hypergeometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric/dreal_dist_hypergeometric_pmf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 50; K = 70; N = 500;  x = 20; gui.setdps(90) gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).pdf(x)))
            fpm:  9.44942968692745E-07
            mpm:  0.000000944942968692744856215419819287891985951524884896365463897211002164893351684367388442561977
            dpm:  9.44942968692744856215419819287891985951524884896365463897211002164893351684367388442561977E-7
            gpm:  9.4494296869274485621541981928789198595152488489636546389721100216489335168436738844256197746e-07
            apm: [9.4494296869274485621541981928789198595152488489636546389721100216489335168436738844256198e-7 +/- 4.04e-96]
          sreal:  9.44943E-07
          dreal:  9.44942968692745E-07
          ereal:  9.4494296869274485604e-07
          qreal:  9.44942968692744856215419819287892e-07
          oreal:  9.4494296869274485621541981928789198595152488489636546389721100216489335e-07
          mreal:  9.44942968692744856215419819287891985951524884896365463897211002164893351684367388442561977E-07




|newpage|


.. method:: dist_hypergeometric.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a hypergeometric distribution:

    .. math:: \text{cdf}_X(k) = \sum_{j=\max(0,n+K-N)}^{k} \text{pmf}_X(j) = 1 - \text{pmf}_X(k+1) \times {}_3F_2(1,k+1-K,k+1-n;k+2,N+k+2-K-n;1),

    where `{}_3F_2(\cdot)` is a generalized hypergeometric function.


    The following function from `D06_Hypergeometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric/dreal_dist_hypergeometric_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 50; K = 70; N = 500;  x = 20; gui.setdps(90) gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).cdf(x)))
            fpm:  0.999999800134077
            mpm:  0.999999800134076764704352741222564481840539387868383551607063258388719898847526933665601472
            dpm:  0.999999800134076764704352741222564481840539387868383551607063258388719898847526933665601472
            gpm:  0.99999980013407676470435274122256448184053938786838355160706325838871989884752693366560147206
            apm: [0.999999800134076764704352741222564481840539387868383551607063258388719898847526933665601472 +/- 3.02e-91]
          sreal:  0.9999998
          dreal:  0.999999800134077
          ereal:  0.99999980013407676471
          qreal:  0.999999800134076764704352741222564
          oreal:  0.9999998001340767647043527412225644818405393878683835516070632583887199
          mreal:  0.999999800134076764704352741222564481840539387868383551607063258388719898847526933665601473





|newpage|

.. method:: dist_hypergeometric.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a hypergeometric distribution:

    .. math:: \text{sf}_X(k) = \sum_{j=k+1}^{\min(K,n)} \text{pmf}_X(j) = \text{pmf}_X(k+1) \times {}_3F_2(1,k+1-K,k+1-n;k+2,N+k+2-K-n;1),

    where `{}_3F_2(\cdot)` is a generalized hypergeometric function.


    The following function from `D06_Hypergeometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric/dreal_dist_hypergeometric_sf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 50; K = 70; N = 500;  x = 20; gui.setdps(90) gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).sf(x)))
            fpm:  1.99865923235296E-07
            mpm:  0.000000199865923235295647258777435518159460612131616448392936741611280101152473066334398527784363
            dpm:  1.99865923235295647258777435518159460612131616448392936741611280101152473066334398527784363E-7
            gpm:  1.99865923235295647258777435518159460612131616448392936741611280101152473066334398527784363e-07
            apm: [1.99865923235295647258777435518159460612131616448392936741611280101152473066334398527784363e-7 +/- 3.50e-97]
          sreal:  1.998659E-07
          dreal:  1.99865923235296E-07
          ereal:  1.9986592323529564719e-07
          qreal:  1.99865923235295647258777435518159e-07
          oreal:  1.9986592323529564725877743551815946061213161644839293674161128010115248e-07
          mreal:  1.99865923235295647258777435518159460612131616448392936741611280101152473066334398527784363E-07




|newpage|

.. method:: dist_hypergeometric.hf(x)

    Returns `\text{hazard}(x)`, the value of the hazard function (:ref:`Hf <Dist_Hf>`) of the hypergeometric distribution. 


    The following function from `D06_Hypergeometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric/dreal_dist_hypergeometric_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 50; K = 70; N = 500;  x = 20; gui.setdps(90) gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).hf(x)))
            fpm:  4.72788434064517
            mpm:  4.7278843406451746660118506731235125417991683019452671133988779037914230092228961728077152
            dpm:  4.7278843406451746660118506731235125417991683019452671133988779037914230092228961728077152
            gpm:  4.7278843406451746660118506731235125417991683019452671133988779037914230092228961728077152001
            apm: [4.7278843406451746660118506731235125417991683019452671133988779037914230092228961728077152 +/- 1.88e-89]
          sreal:  4.727884
          dreal:  4.72788434064518
          ereal:  4.7278843406451746666
          qreal:  4.72788434064517466601185067312351
          oreal:  4.7278843406451746660118506731235125417991683019452671133988779037914229
          mreal:  4.7278843406451746660118506731235125417991683019452671133988779037914230092228961728077152



|newpage|

.. method:: dist_hypergeometric.chf(x)

    Returns `\text{chf}(x)`, the value of the cumulative hazard function (:ref:`Chf <Dist_Chf>`) of the hypergeometric distribution. 


    The following function from `D06_Hypergeometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric/dreal_dist_hypergeometric_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 50; K = 70; N = 500;  x = 20; gui.setdps(90) gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).chf(x)))
            fpm:  15.4256190790296
            mpm:  15.4256190790296089131169897334408246639705605959750286301676858565495105209309321297429556
            dpm:  15.4256190790296089131169897334408246639705605959750286301676858565495105209309321297429556
            gpm:  15.425619079029608913116989733440824663970560595975028630167685856549510520930932129742955571
            apm: [15.4256190790296089131169897334408246639705605959750286301676858565495105209309321297429556 +/- 3.48e-89]
          sreal:  15.42562
          dreal:  15.4256190790296
          ereal:  15.425619079029608913
          qreal:  15.4256190790296089131169897334408
          oreal:  15.42561907902960891311698973344082466397056059597502863016768585654951
          mreal:  15.4256190790296089131169897334408246639705605959750286301676858565495105209309321297429556





|newpage|

.. method:: dist_hypergeometric.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a hypergeometric distribution.


    The following function from `D06_Hypergeometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric/dreal_dist_hypergeometric_qtf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 50; K = 70; N = 500; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).qtf(q)))
            fpm:  10
            mpm:  10.0
            dpm:  10
            gpm:  10.0
            apm:  10.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  10
          dreal:  10
          ereal:  10
          qreal:  10
          oreal:  10
          mreal:  10





|newpage|

.. method:: dist_hypergeometric.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a hypergeometric distribution:

    .. math:: \text{isf}_X(q) = \text{qtf}_X(1-q).


    The following function from `D06_Hypergeometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric/dreal_dist_hypergeometric_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 50; K = 70; N = 500; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).isf(q)))
            fpm:  3
            mpm:  3.0
            dpm:  3
            gpm:  3.0
            apm:  3.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  3
          dreal:  3
          ereal:  3
          qreal:  3
          oreal:  3
          mreal:  3





|newpage|

.. method:: dist_hypergeometric.mode()

    Returns the :ref:`mode <Dist_Mode>` of the hypergeometric distribution, which is `0` if `(p < 0.5)` else `1`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).mode()))
            fpm:  42
            mpm:  42.0
            dpm:  42
            gpm:  42.0
            apm:  42.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  42
          dreal:  42
          ereal:  42
          qreal:  42
          oreal:  42
          mreal:  42




|cr|

.. method:: dist_hypergeometric.median()

    Returns the :ref:`median <Dist_Median>`  of the hypergeometric distribution. Calculated as `\displaystyle tbd`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).median()))
            fpm:  42
            mpm:  42.0
            dpm:  42
            gpm:  42.0
            apm:  42.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  42
          dreal:  42
          ereal:  42
          qreal:  42
          oreal:  42
          mreal:  42



|cr|

.. method:: dist_hypergeometric.mean()

    Returns the  :ref:`mean <Dist_Mean>` (expected value) of the hypergeometric distribution, which is `p`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; gui.setdps(90)
        >>> ffor ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).mean()))
            fpm:  42
            mpm:  42.0
            dpm:  42
            gpm:  42.0
            apm:  42.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  42
          dreal:  42
          ereal:  42
          qreal:  42
          oreal:  42
          mreal:  42



|cr|

.. method:: dist_hypergeometric.variance()

    Returns the :ref:`variance <Dist_Variance>` of the hypergeometric distribution. Calculated as `\displaystyle p (1-p)`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).variance()))
            fpm:  14.4769539078156
            mpm:  14.4769539078156312625250501002004008016032064128256513026052104208416833667334669338677355
            dpm:  14.47695390781563126252505010020040080160320641282565130260521042084168336673346693386774
            gpm:  14.47695390781563126252505010020040080160320641282565130260521042084168336673346693386773546
            apm: [14.476953907815631262525050100200400801603206412825651302605210420841683366733466933867735 +/- 7.12e-88]
          sreal:  14.47695
          dreal:  14.4769539078156
          ereal:  14.476953907815631263
          qreal:  14.4769539078156312625250501002004
          oreal:  14.476953907815631262525050100200400801603206412825651302605210420841683
          mreal:  14.4769539078156312625250501002004008016032064128256513026052104208416833667334669338677355




|cr|

.. method:: dist_hypergeometric.stdev()

    Returns the :ref:`standard deviation <Dist_Stdev>` of the hypergeometric distribution. Calculated as `\displaystyle \sqrt{p (1-p)}`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).stdev()))
            fpm:  3.80485924940932
            mpm:  3.80485924940931701510064317248407900971351419550208543771712382968480573261996309471151717
            dpm:  3.80485924940931701510064317248407900971351419550208543771712382968480573261996309471151776
            gpm:  3.8048592494093170151006431724840790097135141955020854377171238296848057326199630947115171651
            apm: [3.8048592494093170151006431724840790097135141955020854377171238296848057326199630947115172 +/- 6.90e-89]
          sreal:  3.804859
          dreal:  3.80485924940932
          ereal:  3.8048592494093170151
          qreal:  3.80485924940931701510064317248408
          oreal:  3.8048592494093170151006431724840790097135141955020854377171238296848057
          mreal:  3.80485924940931701510064317248407900971351419550208543771712382968480573261996309471151717



|cr|

.. method:: dist_hypergeometric.skewness()

    Returns the :ref:`skewness <Dist_Skewness>` of the hypergeometric distribution. Calculated as `\displaystyle (1-2p)/\sqrt{p(1-p)}`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).skewness()))
            fpm:  -0.0379983341763023
            mpm:  -0.037998334176344898341576691011278778086039378448455762586976039527132811523383132215127201
            dpm:  -0.0379983341763448983415766910112787780860393784484557625869760395271328115233831322151341162
            gpm:  -0.037998334176344898341576691011278778086039378448455762586976039527132811523383132215127201018
            apm: [-0.03799833417634489834157669101127877808603937844845576258697603952713281152338313221513 +/- 5.23e-87]
          sreal:  -0.03799833
          dreal:  -0.0379983341763449
          ereal:  -0.037998334176344898344
          qreal:  -0.0379983341763448983415766910112788
          oreal:  -0.037998334176344898341576691011278778086039378448455762586976039527132812
          mreal:  -0.0379983341763448983415766910112787780860393784484557625869760395271328115233831322151272278




|cr|

.. method:: dist_hypergeometric.kurtosis()

    Returns the 'proper' :ref:`kurtosis <Dist_Kurtosis>` (normalized fourth moment) of the hypergeometric distribution. Calculated as `\displaystyle 3+(1-6p(1-p))/(p(1-p))`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).kurtosis()))
            fpm:  2.97949647342827
            mpm:  2.97949647343023571253133552680343089370523800584128931348702765096899023462044062531266933
            dpm:  2.97949647343023571253133552680343089370523800584128931348702765096899023462044062531283039
            gpm:  2.9794964734302357125313355268034308937052380058412893134870276509689902346204406253126693277
            apm: [2.979496473430235712531335526803430893705238005841289313487027650968990234620440625313 +/- 4.61e-85]
          sreal:  2.979497
          dreal:  2.97949647343024
          ereal:  2.9794964734302357128
          qreal:  2.97949647343023571253133552680343
          oreal:  2.9794964734302357125313355268034308937052380058412893134870276509689903
          mreal:  2.9794964734302357125313355268034308937052380058412893134870276509689902346204406253126707




|cr|

.. method:: dist_hypergeometric.kurtosis_excess()

    Returns the :ref:`kurtosis excess <Dist_KurtosisExcess>` of the hypergeometric distribution. Calculated as `\displaystyle (1-6p(1-p))/(p(1-p))`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).kurtosis_excess()))
            fpm:  -0.0205035265717344
            mpm:  -0.0205035265697642874686644731965691062947619941587106865129723490310097653795593746873306722
            dpm:  -0.0205035265697642874686644731965691062947619941587106865129723490310097653795593746871696053
            gpm:  -0.020503526569764287468664473196569106294761994158710686512972349031009765379559374687330672184
            apm: [-0.020503526569764287468664473196569106294761994158710686512972349031009765379559374687 +/- 4.61e-85]
          sreal:  -0.02050328
          dreal:  -0.0205035265697644
          ereal:  -0.020503526569764287399
          qreal:  -0.0205035265697642874686644731965692
          oreal:  -0.020503526569764287468664473196569106294761994158710686512972349031009757
          mreal:  -0.0205035265697642874686644731965691062947619941587106865129723490310097653795593746873293017




|cr|

.. method:: dist_hypergeometric.support_lower_endpoint()

    Returns the :ref:`support <Dist_Support_Lower_Endpoint>` of the hypergeometric distribution as a tuple (left, right).

    .. math:: \text{SupportLowerEndpoint}_X = 0



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).support_lower_endpoint()))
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

.. method:: dist_hypergeometric.support_upper_endpoint()

    Returns the :ref:`support <Dist_Support_Upper_Endpoint>` of the hypergeometric distribution as a tuple (left, right).

    .. math:: \text{SupportUpperEndpoint}_X = \text{ctx.maxvalue()}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).support_upper_endpoint()))
            fpm:  50
            mpm:  50.0
            dpm:  50
            gpm:  50.0
            apm:  50.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  50
          dreal:  50
          ereal:  50
          qreal:  50
          oreal:  50
          mreal:  50




|cr|

.. method:: dist_hypergeometric.range_lower_endpoint()

    Returns the valid :ref:`range <Dist_Range_Lower_Endpoint>` of the hypergeometric distribution as a tuple (left, right).

    .. math:: \text{RangeLowerEndpoint}_X = 0


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).range_lower_endpoint()))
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

.. method:: dist_hypergeometric.range_upper_endpoint()

    Returns the valid :ref:`range <Dist_Range_Upper_Endpoint>` of the hypergeometric distribution as a tuple (left, right).

    .. math:: \text{RangeUpperEndpoint}_X =  +\infty


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).range_upper_endpoint()))
            fpm:  50
            mpm:  50.0
            dpm:  50
            gpm:  50.0
            apm:  50.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  50
          dreal:  50
          ereal:  50
          qreal:  50
          oreal:  50
          mreal:  50







|newpage|

.. method:: dist_hypergeometric.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a hypergeometric distribution:

    .. math::  C_X(t) = {}_2F_1(-n, -K; N-K-n+1; e^{it}) \binom{N-K}{n}  \bigg/  \binom{N}{n} .

    where `{}_2F_1(\cdot)` is the Gauss hypergeometric function (see  :ref:`hyp2f1() <rst_mpm_hyp2f1>`.)

    The following function from `D06_Hypergeometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', n = [120], tlim = [-0.25, 0.25])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric/fpm_dist_hypergeometric_c_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; t = 0.9; gui.setdps(40)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_hypergeometric(n, K, N).c_x(t)))
            fpm:  (0.106490198131823, -0.0403070904010905)
            mpm:  (0.1064901981318280218018075043927475489102, -0.04030709040109001521312517784686430074868)
            dpm:  (0.1064901981318280218018075043927475489102, -0.04030709040109001521312517784686430074874)
            gpm:  (0.106490198131828021801807504392747548910173, -0.0403070904010900152131251778468643007486714)
            apm: (nan, nan)






|newpage|

.. method:: dist_hypergeometric.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a hypergeometric distribution:

    .. math:: M_X(t) =  {}_2F_1(-n, -K; N-K-n+1; e^t) \binom{N-K}{n}  \bigg/  \binom{N}{n}.

    .. math:: L_X(t) = {}_2F_1(-n, -K; N-K-n+1; e^{-t}) \binom{N-K}{n}  \bigg/  \binom{N}{n}.

    where `{}_2F_1(\cdot)` is the Gauss hypergeometric function (see  :ref:`hyp2f1() <rst_mpm_hyp2f1>`.)

    The following function from `D06_Hypergeometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', n = [3, 5, 7], tlim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric/fpm_dist_hypergeometric_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).m_x(t)))
            fpm:  7430.43573020514
            mpm:  7430.43573020711619316240448303362580283076968395653984815304332289144447738843076563922271
            dpm:  7430.43573020711619316240448303362580283076968395653984815304332289144447738843076563922288
            gpm:  7430.4357302071161931624044830336258028307696839565398481530433228914444773884307656392227143
            apm: [7430.435730207116193162404483033625802830769683956539848153043322891444477388430765639223 +/- 4.49e-85]










|newpage|

.. method:: dist_hypergeometric.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following a hypergeometric distribution:

    .. math:: K_X(t) = \log  \left[(  {}_2F_1(-n, -K; N-K-n+1; e^t) \binom{N-K}{n}  \bigg/  \binom{N}{n}  \right].

    where `{}_2F_1(\cdot)` is the Gauss hypergeometric function (see  :ref:`hyp2f1() <rst_mpm_hyp2f1>`.)


    `K_X(t)`, the cumulant generating function, and its `j^{\text{th}}` derivatives, `K_X^{(j)}(t), j = 1 \ldots k`, of a random variable `X`, following a hypergeometric distribution, are defined as


    .. math::  K_X(t) = \log \left(T \cdot {}_2F_1(a, b; c; e^t)\right), \quad \text{where } a=-n, b=-K, c=N-K-n+1,  T = \binom{N-K}{n}  \bigg/  \binom{N}{n}.

    .. math::  K_X^{(1)}(t) = \frac{a \cdot b \cdot e^x \cdot G_1(x)}{c \cdot G_0(x)}, \quad \text{where } G_i(x)={}_2F_1(a+i, b+i; c+i; e^t),

    .. math::  K_X^{(2)}(t) = -\frac{a^2 \cdot b^2 \cdot e^{2x} \cdot (G_1(x))^2}{c^2 \cdot (G_0(x))^2} + \frac{a \cdot b \cdot e^x \cdot G_1(x)}{c \cdot G_0(x)} + \frac{a(a+1) \cdot b(b+1) \cdot e^{2x} \cdot G_2(x)}{c(c+1) \cdot G_0(x)}, 


    .. math::  K_X^{(3)}(t) = \frac{2 a^3 \cdot b^3 \cdot e^{3x} \cdot (G_1(x))^3}{c^3 \cdot (G_0(x))^3} - \frac{3 a^2 \cdot b^2 \cdot e^{2x} \cdot (G_1(x))^2}{c^2 \cdot (G_0(x))^2}  - \frac{3 a^2(a+1) \cdot b^2(b+1) \cdot e^{3x} \cdot G_2(x)\cdot G_1(x)}{c(c+1) \cdot G_0(x)}  \\
        + \frac{a \cdot b \cdot e^x \cdot G_1(x)}{c \cdot G_0(x)} + \frac{3 a(a+1) \cdot b(b+1) \cdot e^{2x} \cdot G_2(x)}{c(c+1) \cdot G_0(x)}   + \frac{a(a+1)(a+2) \cdot b(b+1)(b+2) \cdot e^{3x} \cdot G_3(x)}{c(c+1)(c+2) \cdot G_0(x)}


    and for `j \ge 4` the derivatives are calculated by numerically differentiating `K_X^{(3)}(t)`. We also have

    .. math::  \frac{\mathrm{d}}{\mathrm{d}z} \biggl({}_2F_1(a,b,c;z)\biggr) = \frac{ab}{c} \cdot {}_2F_1(a+1,b+1,c+1;z), \quad \text{and }

    .. math::  z(1-z) \cdot \frac{\mathrm{d}^2}{\mathrm{d}z^2} \biggl({}_2F_1(a,b,c;z)\biggr) + (c-(a+b+1)z) \cdot \frac{\mathrm{d}}{\mathrm{d}z} \biggl({}_2F_1(a,b,c;z)\biggr) - ab \cdot{}_2F_1(a,b,c;z) = 0.


    The following function from `D06_Hypergeometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', n = [3, 5, 7], klim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D06_Hypergeometric/fpm_dist_hypergeometric_k_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_hypergeometric(n, K, N).k_x(t)))
            fpm:  8.91333978070359
            mpm:  8.91333978070386131305671362842026528659147006199674649806336979828010539754684687005151467
            dpm:  8.91333978070386131305671362842026528659147006199674649806336979828010539754684687005151470
            gpm:  8.9133397807038613130567136284202652865914700619967464980633697982801053975468468700515146723
            apm: [8.9133397807038613130567136284202652865914700619967464980633697982801053975468468700515147 +/- 5.21e-89]











|newpage|

.. method:: dist_hypergeometric.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following a hypergeometric distribution (Wikipedia). 

    .. math::  \mu'^{}_X(r) = \sum_{j=1}^{j_{\text{max}}} S_{r,j} T_j, \quad \text{where } j_{\text{max}} = \text{min}(r, n, M, N), 

    .. math::  S_{r,1} = S_{r,r} = 1, \quad S_{r+1,j} = j S_{r,j} + S_{r,j-1},  \quad \text{and} 

    .. math::  T_1 = nM/N,  \quad  T_{j+1} = T_j (n-j) (M-j) / (N-j).



    .. math::  \mu'_{[r]} = \frac{n! K! (K+(N-K)-r)! }{(n-r)! (K-r)! (K+(N-K))!}  

    .. math::  \mu'_{[r]} = \frac{n! K! (N-r)! }{(n-r)! (K-r)! N!}  


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_hypergeometric(n, K, N).moments(k)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 42.0
            mpm, mu[1]: 42.0
            dpm, mu[1]: 42
            gpm, mu[1]: 42.0
            apm, mu[1]: 42.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[2]: 1778.4769539078156
            mpm, mu[2]: 1778.47695390781563126252505010020040080160320641282565130260521042084168336673346693386774
            dpm, mu[2]: 1778.47695390781563126252505010020040080160320641282565130260521042084168336673346693386774
            gpm, mu[2]: 1778.4769539078156312625250501002004008016032064128256513026052104208416833667334669338677355
            apm, mu[2]: [1778.47695390781563126252505010020040080160320641282565130260521042084168336673346693386774 +/- 4.80e-87]

            fpm, mu[3]: 75910.00313880775
            mpm, mu[3]: 75910.0031388077359538353816065866673105246637854021295603254702175435207764927445251949682
            dpm, mu[3]: 75910.0031388077359538353816065866673105246637854021295603254702175435207764927445251949685
            gpm, mu[3]: 75910.003138807735953835381606586667310524663785402129560325470217543520776492744525194968241
            apm, mu[3]: [75910.003138807735953835381606586667310524663785402129560325470217543520776492744525194968 +/- 3.11e-85]

            fpm, mu[4]: 3265192.896568634
            mpm, mu[4]: 3265192.8965686336188412800486430182611957327177688143978437104992268603046921945026996127
            dpm, mu[4]: 3265192.89656863361884128004864301826119573271776881439784371049922686030469219450269961272
            gpm, mu[4]: 3265192.8965686336188412800486430182611957327177688143978437104992268603046921945026996126981
            apm, mu[4]: [3265192.89656863361884128004864301826119573271776881439784371049922686030469219450269961270 +/- 6.43e-84]



|newpage|

.. method:: dist_hypergeometric.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, 
    following a hypergeometric distribution. The cumulants are calculated from the moments.

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 300; K = 70; N = 500; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_hypergeometric(n, K, N).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 42.0
            mpm, kappa[1]: 42.0
            dpm, kappa[1]: 42.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000
            gpm, kappa[1]: 42.0
            apm, kappa[1]: 42.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[2]: 14.476953907815641
            mpm, kappa[2]: 14.4769539078156312625250501002004008016032064128256513026052104208416833667334669338677355
            dpm, kappa[2]: 14.47695390781563126252505010020040080160320641282565130260521042084168336673346693386774
            gpm, kappa[2]: 14.47695390781563126252505010020040080160320641282565130260521042084168336673346693386773546
            apm, kappa[2]: [14.476953907815631262525050100200400801603206412825651302605210420841683366733466933867735 +/- 7.12e-88]

            fpm, kappa[3]: -2.0930535770312417
            mpm, kappa[3]: -2.09305357703358524277470603858319047734022261390250380278629548253132771567230847236641811
            dpm, kappa[3]: -2.0930535770335852427747060385831904773402226139025038027862954825313277156723084723668
            gpm, kappa[3]: -2.0930535770335852427747060385831904773402226139025038027862954825313277156723084723664181068
            apm, kappa[3]: [-2.093053577033585242774706038583190477340222613902503802786295482531327715672308472366 +/- 5.52e-85]

            fpm, kappa[4]: -4.297174092847854
            mpm, kappa[4]: -4.29717409243495160402696649083111303673944002344347138945948526176884861432842570866375407
            dpm, kappa[4]: -4.29717409243495160402696649083111303673944002344347138945948526176884861432842570863
            gpm, kappa[4]: -4.2971740924349516040269664908311130367394400234434713894594852617688486143284257086637540699
            apm, kappa[4]: [-4.2971740924349516040269664908311130367394400234434713894594852617688486143284257087 +/- 6.35e-83]









**Approximations**


.. method:: ctx.hypergeo_ecf(k, n, K, N, results='cdf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Edgeworth approximation to the  pdf, cdf and sf.



.. method:: ctx.hypergeo_ecf_inv(q, n, K, N, results='qtf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Cornish-Fisher approximation to the qtf and isf.



.. method:: ctx.hypergeo_spa(k, n, K, N, results='cdf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Luggannini-Rice saddlepoint approximation of the pdf, cdf and sf.



.. method:: ctx.hypergeo_spa_inv(q, n, K, N,  results='qtf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the inverse Jensen saddlepoint approximation of the qtf and isf.





