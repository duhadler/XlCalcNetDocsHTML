

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}









Bernoulli distribution
-------------------------------------------------------------------------------


The Bernoulli distribution is a discrete distribution of the outcome of a single trial with only two results, 0 (failure) or 1 (success), with a probability of success p.

See also   Wikipedia :cite:p:`WikipediaDis30`, MathWorld :cite:p:`WolframDis30`,  BoostMath :cite:p:`BoostDis30` .

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli.cs>`__. 




|cr|

.. _Ctx_BernoulliPmf:

.. method:: math53.bernoulli_pmf(p, k)

    Returns `\text{pmf}(x)`, the value of the probability mass function (:ref:`Pmf <Dist_Pmf>`) of the Bernoulli distribution. It is calculated using the relation `\text{pmf}(k) = 1 - p` for `k = 0`, else `p`.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 1
        >>> print('math53:', math53.bernoulli_pmf(nu, x))
        >>> print(' dreal:', dreal.dist_bernoulli(p).pmf(x))
        >>> print('   fpm:', fpm.dist_bernoulli(p).pmf(x))
            math53: 0.75
             dreal: 0.75
               fpm: 0.75



|cr|

.. _Ctx_BernoulliCdf:

.. method:: math53.bernoulli_cdf(p, k)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Bernoulli distribution. It is calculated using the relation `\text{cdf}(k) = 1 - p` for `k = 0`, else `1`.


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 1
        >>> print('math53:', math53.bernoulli_cdf(nu, x))
        >>> print(' dreal:', dreal.dist_bernoulli(p).cdf(x))
        >>> print('   fpm:', fpm.dist_bernoulli(p).cdf(x))
            math53: 1.0
             dreal: 1.0
               fpm: 1.0



|cr|

.. _Ctx_BernoulliQtf:

.. method:: math53.bernoulli_qtf(p, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Bernoulli distribution.  It is calculated using the relation `\text{qtf}(k) = 0` for `k \le (1-p)`, else `1`.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; q = 0.9;
        >>> print('math53:', math53.bernoulli_qtf(nu, q))
        >>> print(' dreal:', dreal.dist_bernoulli(p).qtf(q))
        >>> print('   fpm:', fpm.dist_bernoulli(p).qtf(q))
            math53: 1.0
             dreal: 1.0
               fpm: 1.0




|cr|

.. py:class:: ctx.dist_bernoulli(p)

    Returns an ``dist_bernoulli`` object, which gives access to the functions described below:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_bernoulli = mpm.dist_bernoulli(p=0.3) # create a Bernoulli distribution with success probability 0.3
        >>> dist_bernoulli.pmf(k=0) # evaluate the pmf at x=0
            mpf('0.69999999999999996')





|newpage|

.. method:: dist_bernoulli.pmf(x)

    Returns `\text{pmf}(x)`, the value of the probability mass function of the Bernoulli distribution.  It is calculated using the relation `\text{pmf}(k) = 1 - p` for `k = 0`, else `p`. 

    The following function from `D01_Bernoulli.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli/dreal_dist_bernoulli_pmf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).pdf(x)))
            fpm:  0.75
            mpm:  0.75
            dpm:  0.75
            gpm:  0.75
            apm:  0.750000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  0.75
          dreal:  0.75
          ereal:  0.75
          qreal:  0.75
          oreal:  0.75
          mreal:  0.75






|newpage|

.. method:: dist_bernoulli.cdf(x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function of the Bernoulli distribution. It is calculated using the relation `\text{cdf}(k) = 1 - p` for `k = 0`, else `1`.


    The following function from `D01_Bernoulli.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli/dreal_dist_bernoulli_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).cdf(x)))
            fpm:  1
            mpm:  1.0
            dpm:  1
            gpm:  1.0
            apm:  1.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  1
          dreal:  1
          ereal:  1
          qreal:  1
          oreal:  1
          mreal:  1






|newpage|

.. method:: dist_bernoulli.sf(x)

    Returns `\text{sf}(x)`, the value of the survival function (:ref:`Sf <Dist_Sf>`) of the Bernoulli distribution. It is calculated using the relation `\text{sf}(k) = p` for `k = 0`, else `0`.


    The following function from `D01_Bernoulli.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli/dreal_dist_bernoulli_sf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).sf(x)))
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




|newpage|

.. method:: dist_bernoulli.hf(x)

    Returns `\text{hazard}(x)`, the value of the hazard function (:ref:`Hf <Dist_Hf>`) of the Bernoulli distribution. 


    The following function from `D01_Bernoulli.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli/dreal_dist_bernoulli_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).hf(x)))
            fpm:  0.333333333333333
            mpm:  0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm:  0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm:  0.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333335
            apm: [0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 3.54e-91]
          sreal:  0.3333333
          dreal:  0.333333333333333
          ereal:  0.33333333333333333334
          qreal:  0.333333333333333333333333333333333
          oreal:  0.33333333333333333333333333333333333333333333333333333333333333333333333
          mreal:  0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333



|newpage|

.. method:: dist_bernoulli.chf(x)

    Returns `\text{chf}(x)`, the value of the cumulative hazard function (:ref:`Chf <Dist_Chf>`) of the Bernoulli distribution. 


    The following function from `D01_Bernoulli.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli/dreal_dist_bernoulli_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).chf(x)))
            fpm:  0.287682072451781
            mpm:  0.287682072451780927439219005993827431503509710897761056506665685349292950720780464338110899
            dpm:  0.287682072451780927439219005993827431503509710897761056506665685349292950720780464338110897
            gpm:  0.28768207245178092743921900599382743150350971089776105650666568534929295072078046433811089922
            apm: [0.287682072451780927439219005993827431503509710897761056506665685349292950720780464338110899 +/- 2.79e-91]
          sreal:  0.2876821
          dreal:  0.287682072451781
          ereal:  0.28768207245178092744
          qreal:  0.287682072451780927439219005993827
          oreal:  0.28768207245178092743921900599382743150350971089776105650666568534929294
          mreal:  0.287682072451780927439219005993827431503509710897761056506665685349292950720780464338110899




|newpage|

.. method:: dist_bernoulli.qtf(q)

    Returns `\text{qtf}(q)`, the value of the quantile function of the Bernoulli distribution.   It is calculated using the relation `\text{qtf}(k) = 0` for `k \le (1-p)`, else `1`.


    The following function from `D01_Bernoulli.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli/dreal_dist_bernoulli_qtf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).qtf(q)))
            fpm:  1
            mpm:  1.0
            dpm:  1
            gpm:  1.0
            apm:  1.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  1
          dreal:  1
          ereal:  1
          qreal:  1
          oreal:  1
          mreal:  1





|newpage|

.. method:: dist_bernoulli.isf(q)

    Returns `\text{isf}(q)`, the value of the inverse survival function (:ref:`Isf <Dist_Isf>`) of the Bernoulli distribution. It is calculated using the relation `\text{qtf}(k) = 1` for `k \le (1-p)`, else `0`.


    The following function from `D01_Bernoulli.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli/dreal_dist_bernoulli_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).isf(q)))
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







|newpage|

.. method:: dist_bernoulli.mode()

    Returns the :ref:`mode <Dist_Mode>` of the Bernoulli distribution, which is `0` if `(p < 0.5)` else `1`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).mode()))
            fpm:  1
            mpm:  1.0
            dpm:  1
            gpm:  1.0
            apm:  1.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  1
          dreal:  1
          ereal:  1
          qreal:  1
          oreal:  1
          mreal:  1




|cr|

.. method:: dist_bernoulli.median()

    Returns the :ref:`median <Dist_Median>`  of the Bernoulli distribution. Calculated as `\displaystyle tbd`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).median()))
            fpm:  1
            mpm:  1.0
            dpm:  1
            gpm:  1.0
            apm:  1.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  1
          dreal:  1
          ereal:  1
          qreal:  1
          oreal:  1
          mreal:  1



|cr|

.. method:: dist_bernoulli.mean()

    Returns the  :ref:`mean <Dist_Mean>` (expected value) of the Bernoulli distribution, which is `p`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> ffor ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).mean()))
            fpm:  0.75
            mpm:  0.75
            dpm:  0.75
            gpm:  0.75
            apm:  0.750000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  0.75
          dreal:  0.75
          ereal:  0.75
          qreal:  0.75
          oreal:  0.75
          mreal:  0.75



|cr|

.. method:: dist_bernoulli.variance()

    Returns the :ref:`variance <Dist_Variance>` of the Bernoulli distribution. Calculated as `\displaystyle p (1-p)`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).variance()))
            fpm:  0.1875
            mpm:  0.1875
            dpm:  0.1875
            gpm:  0.1875
            apm:  0.187500000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  0.1875
          dreal:  0.1875
          ereal:  0.1875
          qreal:  0.1875
          oreal:  0.1875
          mreal:  0.1875




|cr|

.. method:: dist_bernoulli.stdev()

    Returns the :ref:`standard deviation <Dist_Stdev>` of the Bernoulli distribution. Calculated as `\displaystyle \sqrt{p (1-p)}`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).stdev()))
            fpm:  0.433012701892219
            mpm:  0.433012701892219323381861585376468091735701313452595157013951744862983254227200009270286547
            dpm:  0.433012701892219323381861585376468091735701313452595157013951744862983254227200009270286547
            gpm:  0.43301270189221932338186158537646809173570131345259515701395174486298325422720000927028654668
            apm: [0.433012701892219323381861585376468091735701313452595157013951744862983254227200009270286547 +/- 3.83e-91]
          sreal:  0.4330127
          dreal:  0.433012701892219
          ereal:  0.43301270189221932339
          qreal:  0.433012701892219323381861585376468
          oreal:  0.43301270189221932338186158537646809173570131345259515701395174486298325
          mreal:  0.433012701892219323381861585376468091735701313452595157013951744862983254227200009270286547




|cr|

.. method:: dist_bernoulli.skewness()

    Returns the :ref:`skewness <Dist_Skewness>` of the Bernoulli distribution. Calculated as `\displaystyle (1-2p)/\sqrt{p(1-p)}`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).skewness()))
            fpm:  -1.15470053837925
            mpm:  -1.15470053837925152901829756100391491129520350254025375203720465296795534460586669138743079
            dpm:  -1.15470053837925152901829756100391491129520350254025375203720465296795534460586669138743079
            gpm:  -1.154700538379251529018297561003914911295203502540253752037204652967955344605866691387430791
            apm: [-1.15470053837925152901829756100391491129520350254025375203720465296795534460586669138743079 +/- 1.69e-90]
          sreal:  -1.154701
          dreal:  -1.15470053837925
          ereal:  -1.154700538379251529
          qreal:  -1.15470053837925152901829756100392
          oreal:  -1.1547005383792515290182975610039149112952035025402537520372046529679553
          mreal:  -1.15470053837925152901829756100391491129520350254025375203720465296795534460586669138743079




|cr|

.. method:: dist_bernoulli.kurtosis()

    Returns the 'proper' :ref:`kurtosis <Dist_Kurtosis>` (normalized fourth moment) of the Bernoulli distribution. Calculated as `\displaystyle 3+(1-6p(1-p))/(p(1-p))`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).kurtosis()))
            fpm:  2.33333333333333
            mpm:  2.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm:  2.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm:  2.3333333333333333333333333333333333333333333333333333333333333333333333333333333333333333332
            apm: [2.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 3.79e-90]
          sreal:  2.333333
          dreal:  2.33333333333333
          ereal:  2.3333333333333333335
          qreal:  2.33333333333333333333333333333333
          oreal:  2.3333333333333333333333333333333333333333333333333333333333333333333333
          mreal:  2.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333




|cr|

.. method:: dist_bernoulli.kurtosis_excess()

    Returns the :ref:`kurtosis excess <Dist_KurtosisExcess>` of the Bernoulli distribution. Calculated as `\displaystyle (1-6p(1-p))/(p(1-p))`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).kurtosis_excess()))
            fpm:  -0.666666666666667
            mpm:  -0.666666666666666666666666666666666666666666666666666666666666666666666666666666666666666667
            dpm:  -0.666666666666666666666666666666666666666666666666666666666666666666666666666666666666666667
            gpm:  -0.66666666666666666666666666666666666666666666666666666666666666666666666666666666666666666671
            apm: [-0.666666666666666666666666666666666666666666666666666666666666666666666666666666666666666667 +/- 5.38e-91]
          sreal:  -0.6666665
          dreal:  -0.666666666666667
          ereal:  -0.66666666666666666652
          qreal:  -0.666666666666666666666666666666667
          oreal:  -0.66666666666666666666666666666666666666666666666666666666666666666666668
          mreal:  -0.666666666666666666666666666666666666666666666666666666666666666666666666666666666666666667




|cr|

.. method:: dist_bernoulli.support_lower_endpoint()

    Returns the :ref:`support <Dist_Support_Lower_Endpoint>` of the Bernoulli distribution as a tuple (left, right).

    .. math:: \text{SupportLowerEndpoint}_X = 0



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).support_lower_endpoint()))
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

.. method:: dist_bernoulli.support_upper_endpoint()

    Returns the :ref:`support <Dist_Support_Upper_Endpoint>` of the Bernoulli distribution as a tuple (left, right).

    .. math:: \text{SupportUpperEndpoint}_X = \text{ctx.maxvalue()}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).support_upper_endpoint()))
            fpm:  1
            mpm:  1.0
            dpm:  1
            gpm:  1.0
            apm:  1.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  1
          dreal:  1
          ereal:  1
          qreal:  1
          oreal:  1
          mreal:  1




|cr|

.. method:: dist_bernoulli.range_lower_endpoint()

    Returns the valid :ref:`range <Dist_Range_Lower_Endpoint>` of the Bernoulli distribution as a tuple (left, right).

    .. math:: \text{RangeLowerEndpoint}_X = 0


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).range_lower_endpoint()))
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

.. method:: dist_bernoulli.range_upper_endpoint()

    Returns the valid :ref:`range <Dist_Range_Upper_Endpoint>` of the Bernoulli distribution as a tuple (left, right).

    .. math:: \text{RangeUpperEndpoint}_X =  +\infty


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).range_upper_endpoint()))
            fpm:  1
            mpm:  1.0
            dpm:  1
            gpm:  1.0
            apm:  1.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  1
          dreal:  1
          ereal:  1
          qreal:  1
          oreal:  1
          mreal:  1




|newpage|

.. method:: dist_bernoulli.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a Bernoulli distribution:

    .. math:: C_X(t) = (1-p) + pe^{it}.

    The following function from `D01_Bernoulli.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', n = [120], tlim = [-0.25, 0.25])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli/fpm_dist_bernoulli_c_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; t = 0.9; gui.setdps(40)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_bernoulli(p).c_x(t)))
            fpm:  (0.716207476202998, 0.587495182220613)
            mpm:  (0.7162074762029983423635371135553501315413, 0.5874951822206125413460367367851614673551)
            dpm:  (0.7162074762029983423635371135553501315414, 0.5874951822206125413460367367851614673551)
            gpm:  (0.716207476202998342363537113555350131541319, 0.587495182220612541346036736785161467355109)
            apm: ([0.7162074762029983423635371135553501315413 +/- 4.02e-41], [0.5874951822206125413460367367851614673551 +/- 2.79e-41])





|newpage|

.. method:: dist_bernoulli.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a Bernoulli distribution:

    .. math:: M_X(t) = (1-p) + pe^{t}.

    The following function from `D01_Bernoulli.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', n = [3, 5, 7], tlim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli/fpm_dist_bernoulli_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).m_x(t)))
            fpm:  2.09470233336771
            mpm:  2.09470233336771224785009492270185302156632922983006226556140930249309991470752439565287289
            dpm:  2.09470233336771224785009492270185302156632922983006226556140930249309991470752439565287289
            gpm:  2.0947023333677122478500949227018530215663292298300622655614093024930999147075243956528728888
            apm: [2.09470233336771224785009492270185302156632922983006226556140930249309991470752439565287289 +/- 3.01e-90]




|newpage|

.. method:: dist_bernoulli.k_x(t)

    Returns `K_X(t)`, the cumulant generating function, and its `j^{\text{th}}` derivatives, `K_X^{(j)}(t), j = 1 \ldots k`, of a random variable `X`, following a Bernoulli distribution:

    .. math:: K_X(t) = \log((1-p) + pe^{t}), \quad t \in \mathbb{R},


    The following function from `D01_Bernoulli.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', n = [3, 5, 7], klim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D01_Bernoulli/fpm_dist_bernoulli_k_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; t = -0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_bernoulli(p).k_x(t)))
            fpm:  -0.588918264269437
            mpm:  -0.588918264269437175628139964780515959888612101407894392876695783180438270249176415096401229
            dpm:  -0.588918264269437175628139964780515959888612101407894392876695783180438270249176415096401231
            gpm:  -0.58891826426943717562813996478051595988861210140789439287669578318043827024917641509640122926
            apm: [-0.58891826426943717562813996478051595988861210140789439287669578318043827024917641509640123 +/- 1.11e-90]






|newpage|

.. method:: dist_bernoulli.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following a Bernoulli distribution: the moments are calculated from the cumulants.


    .. math:: \mu'_{r} = p, \quad r = 1, \ldots, k.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_bernoulli(p).moments(k)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, p[1]: 0.75
            mpm, p[1]: 0.75
            dpm, p[1]: 0.75
            gpm, p[1]: 0.75
            apm, p[1]: 0.750000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, p[2]: 0.75
            mpm, p[2]: 0.75
            dpm, p[2]: 0.75
            gpm, p[2]: 0.75
            apm, p[2]: 0.750000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, p[3]: 0.75
            mpm, p[3]: 0.75
            dpm, p[3]: 0.75
            gpm, p[3]: 0.75
            apm, p[3]: 0.750000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, p[4]: 0.75
            mpm, p[4]: 0.75
            dpm, p[4]: 0.75
            gpm, p[4]: 0.75
            apm, p[4]: 0.750000000000000000000000000000000000000000000000000000000000000000000000000000000000000000





|newpage|

.. method:: dist_bernoulli.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following a Bernoulli distribution. The cumulants are calculated from the moments.

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_bernoulli(p).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 0.75
            mpm, kappa[1]: 0.75
            dpm, kappa[1]: 0.75
            gpm, kappa[1]: 0.75
            apm, kappa[1]: 0.750000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[2]: 0.1875
            mpm, kappa[2]: 0.1875
            dpm, kappa[2]: 0.1875
            gpm, kappa[2]: 0.1875
            apm, kappa[2]: 0.187500000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[3]: -0.09375
            mpm, kappa[3]: -0.09375
            dpm, kappa[3]: -0.093750
            gpm, kappa[3]: -0.09375
            apm, kappa[3]: -0.0937500000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[4]: -0.0234375
            mpm, kappa[4]: -0.0234375
            dpm, kappa[4]: -0.02343750
            gpm, kappa[4]: -0.0234375
            apm, kappa[4]: -0.0234375000000000000000000000000000000000000000000000000000000000000000000000000000000000000































