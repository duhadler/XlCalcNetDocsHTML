

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_geometric: 

Geometric distribution 
===============================================================================


The geometric distribution is a (discrete or continuous) probability distribution with parameter `p, 0 \le p \le 1` (`p` is the probability that any one trial will be successful, it is also known as "success fraction"). The function returns the probability of obtaining exactly `k` failures from `k` trials with success fraction `p`. For this implementation, the set of trials includes zero (unlike another definition where the set of trials starts at one, sometimes named shifted), so the support interval for `k` is `(0, \infty)`. 

See also  Wikipedia :cite:p:`WikipediaDis31`, MathWorld :cite:p:`WolframDis31`, BoostMath :cite:p:`BoostDis31` , and :cite:t:`CharfunDis31`, R (Statistical System) :cite:p:`RDis31`.

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric.cs>`__. 




|cr|

.. _Ctx_GeometricPmf:

.. method:: math53.geometric_pmf(p, k)

    Returns `\text{pmf}(x)`, the value of the probability mass function (:ref:`Pmf <Dist_Pmf>`) of the geometric distribution:

    .. math:: \text{pmf}_X(k) = p (1-p)^k = p \cdot \exp\left(k \text{log1p}(-p)\right).


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 1
        >>> print('math53:', math53.geometric_pmf(p, x))
        >>> print(' dreal:', dreal.dist_geometric(p).pmf(x))
        >>> print('   fpm:', fpm.dist_geometric(p).pmf(x))
            math53: 0.1875
             dreal: 0.1875
               fpm: 0.1875



|cr|

.. _Ctx_GeometricCdf:

.. method:: math53.geometric_cdf(p, k)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the geometric distribution. The cumulative distribution function returns the probability of obtaining `k` failures or fewer from `k` trials with success fraction `p` and success on the last trial.

    .. math:: \text{cdf}(x) = 1 - (1-p)^{k+1} = -\text{expm1}\left(\text{log1p}(-p) (k+1)\right).


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 1
        >>> print('math53:', math53.geometric_cdf(p, x))
        >>> print(' dreal:', dreal.dist_geometric(p).cdf(x))
        >>> print('   fpm:', fpm.dist_geometric(p).cdf(x))
            math53: 0.9375
             dreal: 0.9375
               fpm: 0.9375




|cr|

.. _Ctx_GeometricQtf:

.. method:: math53.geometric_qtf(p, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the geometric distribution. The quantile function returns the greatest number of failures `k` expected to be observed from `k` trials with success fraction `p`, at probability `q`. Note that the value returned is a real-number, and not an integer. Depending on the use case you may want to take either the floor or ceiling of the real result.

    .. math:: \text{qtf}(q) = \frac{\text{log1p}(-q)}{\text{log1p}(-p)} -1.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; q = 0.9;
        >>> print('math53:', math53.geometric_qtf(p, q))
        >>> print(' dreal:', dreal.dist_geometric(p).qtf(q))
        >>> print('   fpm:', fpm.dist_geometric(p).qtf(q))
            math53: 0.6609640474436813
             dreal: 0.6609640474436813
               fpm: 0.660964047443681




|cr|



.. py:class:: ctx.dist_geometric(p)

    Returns an ``dist_geometric`` object, which gives access to the functions described below:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_geometric = mpm.dist_geometric(p=0.3) # create a Geometric distribution with success probability 0.3
        >>> dist_geometric.pmf(k=0) # evaluate the pmf at x=0
            mpf('0.29999999999999999')




|newpage|

.. method:: dist_geometric.pmf(x)

    Returns `\text{pmf}_X(x)`, the probability mass function (pmf) of a random variable `X`, following an geometric distribution:

    .. math:: \text{pmf}_X(k) = p (1-p)^k = p \cdot \exp\left(k \text{log1p}(-p)\right)

    The following function from `D02_Geometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric/dreal_dist_geometric_pmf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).pdf(x)))
            fpm:  0.1875
            mpm:  0.1875
            dpm:  0.187500000000000000000000000000000000000000000000000000000000000000000000000000000000000001
            gpm:  0.1875
            apm: [0.187500000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 9.03e-92]
          sreal:  0.1875
          dreal:  0.1875
          ereal:  0.1875
          qreal:  0.1875
          oreal:  0.1875
          mreal:  0.1875




|newpage|


.. method:: dist_geometric.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an geometric distribution:

    .. math:: \text{cdf}_X(x) = 1 - (1-p)^{k+1} = -\text{expm1}\left(\text{log1p}(-p) (k+1)\right)


    The following function from `D02_Geometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric/dreal_dist_geometric_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).cdf(x)))
            fpm:  0.9375
            mpm:  0.9375
            dpm:  0.9375
            gpm:  0.9375
            apm: [0.937500000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.27e-91]
          sreal:  0.9375
          dreal:  0.9375
          ereal:  0.9375
          qreal:  0.9375
          oreal:  0.9375
          mreal:  0.9375





|newpage|

.. method:: dist_geometric.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an geometric distribution:

    .. math:: \text{sf}_X(x) = (1-p)^{k+1} =  \exp\left(\text{log1p}(-p) (k+1)\right)


    The following function from `D02_Geometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric/dreal_dist_geometric_sf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).sf(x)))
            fpm:  0.0625
            mpm:  0.0625
            dpm:  0.0625000000000000000000000000000000000000000000000000000000000000000000000000000000000000005
            gpm:  0.0625
            apm: [0.0625000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.93e-92]
          sreal:  0.0625
          dreal:  0.0625
          ereal:  0.062499999999999999997
          qreal:  0.0625
          oreal:  0.0625
          mreal:  0.0625




|newpage|

.. method:: dist_geometric.hf(x)

    Returns `\text{hazard}(x)`, the value of the hazard function (:ref:`Hf <Dist_Hf>`) of the Geometric distribution. 


    The following function from `D02_Geometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric/dreal_dist_geometric_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).hf(x)))
            fpm:  3
            mpm:  3.0
            dpm:  2.99999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
            gpm:  3.0
            apm: [3.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.49e-90]
          sreal:  3
          dreal:  3
          ereal:  3.0000000000000000002
          qreal:  3
          oreal:  3
          mreal:  3



|newpage|

.. method:: dist_geometric.chf(x)

    Returns `\text{chf}(x)`, the value of the cumulative hazard function (:ref:`Chf <Dist_Chf>`) of the Geometric distribution. 


    The following function from `D02_Geometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric/dreal_dist_geometric_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; x = 1; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).chf(x)))
            fpm:  2.77258872223978
            mpm:  2.77258872223978123766892848583270627230200053744102101648272003797357448787877886242345331
            dpm:  2.77258872223978123766892848583270627230200053744102101648272003797357448787877886242345330
            gpm:  2.772588722239781237668928485832706272302000537441021016482720037973574487878778862423453308
            apm: [2.77258872223978123766892848583270627230200053744102101648272003797357448787877886242345331 +/- 2.47e-90]
          sreal:  2.772589
          dreal:  2.77258872223978
          ereal:  2.7725887222397812377
          qreal:  2.77258872223978123766892848583271
          oreal:  2.7725887222397812376689284858327062723020005374410210164827200379735745
          mreal:  2.77258872223978123766892848583270627230200053744102101648272003797357448787877886242345331




|newpage|

.. method:: dist_geometric.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an geometric distribution:

    .. math:: \text{qtf}_X(q) = \frac{\text{log1p}(-q)}{\text{log1p}(-p)} -1


    The following function from `D02_Geometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric/dreal_dist_geometric_qtf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).qtf(q)))
            fpm:  0.660964047443681
            mpm:  0.660964047443681173935159714744695087932415696512290306027378197907967388304312607925069872
            dpm:  0.66096404744368117393515971474469508793241569651229030602737819790796738830431260792506988
            gpm:  0.6609640474436811739351597147446950879324156965122903060273781979079673883043126079250698721
            apm: [0.66096404744368117393515971474469508793241569651229030602737819790796738830431260792506987 +/- 2.40e-90]
          sreal:  0.6609639
          dreal:  0.660964047443681
          ereal:  0.6609640474436811738
          qreal:  0.660964047443681173935159714744695
          oreal:  0.66096404744368117393515971474469508793241569651229030602737819790796743
          mreal:  0.66096404744368117393515971474469508793241569651229030602737819790796738830431260792506987




|newpage|

.. method:: dist_geometric.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an geometric distribution:

    .. math:: \text{isf}_X(q) = \frac{\log(q)}{\text{log1p}(-p)} -1


    The following function from `D02_Geometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric/dreal_dist_geometric_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).isf(q)))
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

.. method:: dist_geometric.mode()

    Returns the :ref:`mode <Dist_Mode>` of the Bernoulli distribution, which is `0` if `(p < 0.5)` else `1`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).mode()))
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

.. method:: dist_geometric.median()

    Returns the :ref:`median <Dist_Median>`  of the Bernoulli distribution. Calculated as `\displaystyle tbd`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).median()))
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

.. method:: dist_geometric.mean()

    Returns the  :ref:`mean <Dist_Mean>` (expected value) of the Bernoulli distribution, which is `p`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> ffor ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).mean()))
            fpm:  0.333333333333333
            mpm:  0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm:  0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm:  0.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333299
            apm: ([0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 7.53e-91], 0)
          sreal:  0.3333333
          dreal:  0.333333333333333
          ereal:  0.33333333333333333334
          qreal:  0.333333333333333333333333333333333
          oreal:  0.33333333333333333333333333333333333333333333333333333333333333333333333
          mreal:  0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333



|cr|

.. method:: dist_geometric.variance()

    Returns the :ref:`variance <Dist_Variance>` of the Bernoulli distribution. Calculated as `\displaystyle p (1-p)`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).variance()))
            fpm:  0.444444444444444
            mpm:  0.444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444
            dpm:  0.444444444444444444444444444444444444444444444444444444444444444444444444444444444444444445
            gpm:  0.4444444444444444444444444444444444444444444444444444444444444444444444444444444444444444449
            apm: ([0.44444444444444444444444444444444444444444444444444444444444444444444444444444444444444444 +/- 5.58e-90], 0)
          sreal:  0.4444444
          dreal:  0.444444444444444
          ereal:  0.44444444444444444444
          qreal:  0.444444444444444444444444444444444
          oreal:  0.44444444444444444444444444444444444444444444444444444444444444444444444
          mreal:  0.444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444




|cr|

.. method:: dist_geometric.stdev()

    Returns the :ref:`standard deviation <Dist_Stdev>` of the Bernoulli distribution. Calculated as `\displaystyle \sqrt{p (1-p)}`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).stdev()))
            fpm:  0.666666666666667
            mpm:  0.666666666666666666666666666666666666666666666666666666666666666666666666666666666666666667
            dpm:  0.666666666666666666666666666666666666666666666666666666666666666666666666666666666666666667
            gpm:  0.66666666666666666666666666666666666666666666666666666666666666666666666666666666666666666695
            apm: ([0.66666666666666666666666666666666666666666666666666666666666666666666666666666666666666667 +/- 4.89e-90], 0)
          sreal:  0.6666667
          dreal:  0.666666666666667
          ereal:  0.66666666666666666668
          qreal:  0.666666666666666666666666666666667
          oreal:  0.66666666666666666666666666666666666666666666666666666666666666666666667
          mreal:  0.666666666666666666666666666666666666666666666666666666666666666666666666666666666666666666




|cr|

.. method:: dist_geometric.skewness()

    Returns the :ref:`skewness <Dist_Skewness>` of the Bernoulli distribution. Calculated as `\displaystyle (1-2p)/\sqrt{p(1-p)}`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).skewness()))
            fpm:  2.5
            mpm:  2.5
            dpm:  2.49999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
            gpm:  2.4999999999999999999999999999999999999999999999999999999999999999999999999999999999999999971
            apm: ([2.5000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.96e-89], 0)
          sreal:  2.5
          dreal:  2.5
          ereal:  2.5
          qreal:  2.5
          oreal:  2.5
          mreal:  2.5




|cr|

.. method:: dist_geometric.kurtosis()

    Returns the 'proper' :ref:`kurtosis <Dist_Kurtosis>` (normalized fourth moment) of the Bernoulli distribution. Calculated as `\displaystyle 3+(1-6p(1-p))/(p(1-p))`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).kurtosis()))
            fpm:  11.25
            mpm:  11.25
            dpm:  11.2500000000000000000000000000000000000000000000000000000000000000000000000000000000000000
            gpm:  11.249999999999999999999999999999999999999999999999999999999999999999999999999999999999999963
            apm: ([11.250000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.25e-88], 0)
          sreal:  11.25
          dreal:  11.25
          ereal:  11.25
          qreal:  11.25
          oreal:  11.25
          mreal:  11.25




|cr|

.. method:: dist_geometric.kurtosis_excess()

    Returns the :ref:`kurtosis excess <Dist_KurtosisExcess>` of the Bernoulli distribution. Calculated as `\displaystyle (1-6p(1-p))/(p(1-p))`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).kurtosis_excess()))
            fpm:  8.25
            mpm:  8.25
            dpm:  8.24999999999999999999999999999999999999999999999999999999999999999999999999999999999999997
            gpm:  8.2499999999999999999999999999999999999999999999999999999999999999999999999999999999999999627
            apm: ([8.250000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.25e-88], 0)
          sreal:  8.25
          dreal:  8.25
          ereal:  8.25
          qreal:  8.25
          oreal:  8.25
          mreal:  8.25




|cr|

.. method:: dist_geometric.support_lower_endpoint()

    Returns the :ref:`support <Dist_Support_Lower_Endpoint>` of the Bernoulli distribution as a tuple (left, right).

    .. math:: \text{SupportLowerEndpoint}_X = 0



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).support_lower_endpoint()))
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

.. method:: dist_geometric.support_upper_endpoint()

    Returns the :ref:`support <Dist_Support_Upper_Endpoint>` of the Bernoulli distribution as a tuple (left, right).

    .. math:: \text{SupportUpperEndpoint}_X = \text{ctx.maxvalue()}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).support_upper_endpoint()))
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

.. method:: dist_geometric.range_lower_endpoint()

    Returns the valid :ref:`range <Dist_Range_Lower_Endpoint>` of the Bernoulli distribution as a tuple (left, right).

    .. math:: \text{RangeLowerEndpoint}_X = 0


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).range_lower_endpoint()))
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

.. method:: dist_geometric.range_upper_endpoint()

    Returns the valid :ref:`range <Dist_Range_Upper_Endpoint>` of the Bernoulli distribution as a tuple (left, right).

    .. math:: \text{RangeUpperEndpoint}_X =   \text{ctx.maxvalue()}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).range_upper_endpoint()))
            fpm:  1.79769313486232E+308
            mpm:  2.09857871646738769240435811688383907063809796547335262778664622571024044777576820818355304e+323228496
            dpm:  9E+999999999999999999
            gpm:  2.09857871646738769240435811688383907063809796547335262778664622571024044777576820818355304e+323228496
            apm: [2.09857871646738769240435811688383907063809796547335262778664622571024044777576820818355304e+323228496 +/- 4.76e+323228405]
          sreal:  3.402823E+38
          dreal:  1.79769313486232E+308
          ereal:  1.189731495357231765e+4932
          qreal:  1.18973149535723176508575932662801e+4932
          oreal:  1.6113257174857604736195721184520050106440238745496695174763712504960718e+78913
          mreal:  1.04928935823369384620217905844191953531904898273667631389332311285512022388788410409177652E+323228496








|newpage|

.. method:: dist_geometric.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an geometric distribution:

    .. math::  C_X(t) = ??.

    The following function from `D02_Geometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', n = [120], tlim = [-0.25, 0.25])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric/fpm_dist_geometric_c_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; t = 0.9; gui.setdps(40)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_geometric(p).c_x(t)))
            fpm:  (0.842693003918086, 0.195390141553893)
            mpm:  (0.842693003918086289870513819602122473581, 0.1953901415538928071988005020724089182307)
            dpm:  (0.8426930039180862898705138196021224735812, 0.1953901415538928071988005020724089182308)
            gpm:  (0.842693003918086289870513819602122473580963, 0.195390141553892807198800502072408918230729)
            apm: ([0.842693003918086289870513819602122473581 +/- 1.24e-40], [0.1953901415538928071988005020724089182307 +/- 4.68e-41])




|newpage|

.. method:: dist_geometric.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an geometric distribution:

    .. math:: M_X(t) =  ??.

    The following function from `D02_Geometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', n = [3, 5, 7], tlim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric/fpm_dist_geometric_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75;t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).m_x(t)))
            fpm:  1.94755002540496
            mpm:  1.94755002540495738544771626674361144229705747903440735050566631408706603608369658043353507
            dpm:  1.94755002540495738544771626674361144229705747903440735050566631408706603608369658043353508
            gpm:  1.947550025404957385447716266743611442297057479034407350505666314087066036083696580433535072
            apm: [1.94755002540495738544771626674361144229705747903440735050566631408706603608369658043353507 +/- 2.56e-90]




|newpage|

.. method:: dist_geometric.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an geometric distribution:

    .. math:: K_X(t) = ??.


    The following function from `D02_Geometric.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', n = [3, 5, 7], klim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D02_Geometric/fpm_dist_geometric_k_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; t = -0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_geometric(p).k_x(t)))
            fpm:  -0.180494984141851
            mpm:  -0.18049498414185084821455987511233977807410223438170278287091005842757085341583956990793093
            dpm:  -0.180494984141850848214559875112339778074102234381702782870910058427570853415839569907930930
            gpm:  -0.1804949841418508482145598751123397780741022343817027828709100584275708534158395699079309302
            apm: [-0.180494984141850848214559875112339778074102234381702782870910058427570853415839569907930930 +/- 5.43e-91]







|newpage|

.. method:: dist_geometric.moments(k)

    Returns the first `j` central moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, 
    following an geometric distribution (Wikipedia). The raw moments are calculated from the central moments.

    .. math::  \mu_{X}(n) = p \text{Li}_{-n}(1-p), \quad n = 1, \ldots, k,

    where `\text{Li}_{-n}(z)` is the polylogarithm function of order `-n` and argument `z`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_geometric(p).moments(k)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 0.3333333333333333
            mpm, mu[1]: 0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm, mu[1]: 0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm, mu[1]: 0.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333299
            apm, mu[1]: [0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 7.53e-91]

            fpm, mu[2]: 0.5555555555555556
            mpm, mu[2]: 0.555555555555555555555555555555555555555555555555555555555555555555555555555555555555555556
            dpm, mu[2]: 0.555555555555555555555555555555555555555555555555555555555555555555555555555555555555555556
            gpm, mu[2]: 0.55555555555555555555555555555555555555555555555555555555555555555555555555555555555555555577
            apm, mu[2]: [0.55555555555555555555555555555555555555555555555555555555555555555555555555555555555555556 +/- 5.89e-90]

            fpm, mu[3]: 1.222222222222222
            mpm, mu[3]: 1.22222222222222222222222222222222222222222222222222222222222222222222222222222222222222222
            dpm, mu[3]: 1.22222222222222222222222222222222222222222222222222222222222222222222222222222222222222222
            gpm, mu[3]: 1.2222222222222222222222222222222222222222222222222222222222222222222222222222222222222222224
            apm, mu[3]: [1.22222222222222222222222222222222222222222222222222222222222222222222222222222222222222222 +/- 3.19e-90]

            fpm, mu[4]: 3.518518518518519
            mpm, mu[4]: 3.51851851851851851851851851851851851851851851851851851851851851851851851851851851851851852
            dpm, mu[4]: 3.51851851851851851851851851851851851851851851851851851851851851851851851851851851851851852
            gpm, mu[4]: 3.5185185185185185185185185185185185185185185185185185185185185185185185185185185185185185147
            apm, mu[4]: [3.5185185185185185185185185185185185185185185185185185185185185185185185185185185185185185 +/- 3.46e-89]



|newpage|

.. method:: dist_geometric.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, 
    following an geometric distribution. The cumulants are calculated from the moments.

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> p = 0.75; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_geometric(p).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 0.3333333333333333
            mpm, kappa[1]: 0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm, kappa[1]: 0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm, kappa[1]: 0.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333299
            apm, kappa[1]: [0.333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 7.53e-91]

            fpm, kappa[2]: 0.4444444444444445
            mpm, kappa[2]: 0.444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444
            dpm, kappa[2]: 0.444444444444444444444444444444444444444444444444444444444444444444444444444444444444444445
            gpm, kappa[2]: 0.4444444444444444444444444444444444444444444444444444444444444444444444444444444444444444449
            apm, kappa[2]: [0.44444444444444444444444444444444444444444444444444444444444444444444444444444444444444444 +/- 5.58e-90]

            fpm, kappa[3]: 0.7407407407407407
            mpm, kappa[3]: 0.740740740740740740740740740740740740740740740740740740740740740740740740740740740740740741
            dpm, kappa[3]: 0.740740740740740740740740740740740740740740740740740740740740740740740740740740740740740739
            gpm, kappa[3]: 0.74074074074074074074074074074074074074074074074074074074074074074074074074074074074074074095
            apm, kappa[3]: [0.74074074074074074074074074074074074074074074074074074074074074074074074074074074074074074 +/- 4.45e-90]

            fpm, kappa[4]: 1.6296296296296302
            mpm, kappa[4]: 1.62962962962962962962962962962962962962962962962962962962962962962962962962962962962962963
            dpm, kappa[4]: 1.62962962962962962962962962962962962962962962962962962962962962962962962962962962962962963
            gpm, kappa[4]: 1.6296296296296296296296296296296296296296296296296296296296296296296296296296296296296296257
            apm, kappa[4]: [1.6296296296296296296296296296296296296296296296296296296296296296296296296296296296296296 +/- 6.01e-89]










The geometric distribution is used when there are exactly two mutually exclusive outcomes of a Bernoulli trial: these outcomes are labelled "success" and "failure". For Bernoulli trials each with success fraction `p`, the geometric distribution gives the probability of observing `k` trials (failures, events, occurrences, or arrivals) before the first success.

The pmf of a variable following a geometric distribution with parameter `p` is given by

.. math::  f(k;p)= p (1-p)^k 

The CDF of a variable following a geometric distribution with parameter `p` is given by

.. math::  F(k;p)= 1- (1-p)^{k+1} 

The ICDF of a variable following a geometric distribution with parameter `p` is given by

.. math::  F^{-1}(x;p)= \frac{\text{log1p}(-x)}{\text{log1p}(-p)} -1






