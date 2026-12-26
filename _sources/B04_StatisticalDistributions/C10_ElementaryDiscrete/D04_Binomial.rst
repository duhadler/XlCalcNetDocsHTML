

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_binomial: 

Binomial distribution 
===============================================================================

The binomial distribution is a discrete (lattice) probability distribution  with number of trials `n \ge 0` and success probability `0 \le p \le 1`.

See also  Wikipedia :cite:p:`WikipediaDis33`, MathWorld :cite:p:`WolframDis33`, BoostMath :cite:p:`BoostDis33`, :cite:t:`CharfunDis33`, R (Statistical System) :cite:p:`RDis33`, :cite:t:`Ehrhardt2018` (3.9.3).


Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial.cs>`__. 



|cr|

.. _Ctx_BinomialPmf:

.. method:: math53.binomial_pmf(n, p, k)

    Returns `\text{pmf}(x)`, the value of the probability density function (:ref:`Pmf <Dist_Pmf>`) of the binomial distribution:

    .. math:: \text{pmf}(x) = \binom{n}{k} p^k (1-p)^{n-k} = f_{\text{Beta}}(k+1,n-k+1,p)/(n+1).

    Here `f_{\text{Beta}}(\cdot)` denotes the PDF of the central beta distribution. 


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; x = 8
        >>> print('math53:', math53.bernoulli_pmf(nu, x))
        >>> print(' dreal:', dreal.dist_binomial(n, p).pmf(x))
        >>> print('   fpm:', fpm.dist_binomial(n, p).pmf(x))
            math53: 0.281567573547363
             dreal: 0.2815675735473632
               fpm: 0.2815675735473633



|cr|

.. _Ctx_BinomialCdf:

.. method:: math53.binomial_cdf(n, p, k)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the binomial distribution:

    .. math:: \text{cdf}(x) = \sum_{j=0}^{k} \text{pmf}_X(j) = \text{ibetac}(k+1, n-k, p).

    Here `\text{ibetac}(\cdot)` denotes the real normalised complementary incomplete beta function (:ref:`RealIBetac <rst_mpm_ibetac>`).


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; x = 8
        >>> print('math53:', math53.bernoulli_cdf(nu, x))
        >>> print(' dreal:', dreal.dist_binomial(n, p).cdf(x))
        >>> print('   fpm:', fpm.dist_binomial(n, p).cdf(x))
            math53: 0.7559747695922852
             dreal: 0.7559747695922852
               fpm: 0.7559747695922852



|cr|

.. _Ctx_BinomialQtf:

.. method:: math53.binomial_qtf(n, p, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the binomial distribution:


    There is no known closed form for `\text{qtf}(q)`: it is computed with Newton iterations where the starting values are from the corresponding Boost functions.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; q = 0.9;
        >>> print('math53:', math53.bernoulli_qtf(nu, q))
        >>> print(' dreal:', dreal.dist_binomial(n, p).qtf(q))
        >>> print('   fpm:', fpm.dist_binomial(n, p).qtf(q))
            math53: 9.0
             dreal: 9.0
               fpm: 9.0




|cr|


.. py:class:: ctx.dist_binomial(n, p)

    Returns an ``dist_binomial`` object, which gives access to the functions described below:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_binomial = mpm.dist_binomial(n=10, p=0.3) # create a binomial distribution with parameters n=10 and p=0.3
        >>> dist_binomial.pmf(k=0) # evaluate the pmf at x=0
            mpf('0.028247524899999984')




|newpage|

.. method:: dist_binomial.pmf(x)

    Returns `\text{pmf}_X(x)`, the probability mass function (pmf) of a random variable `X`, following an binomial distribution:

    .. math:: \text{pmf}_X(x) = \binom{n}{k} p^k (1-p)^{n-k} = f_{\text{Beta}}(k+1,n-k+1,p)/(n+1).

    and `f_{\text{Beta}}(\cdot)` and  `F_{\text{Beta}}(\cdot)`  denote the PDF and CDF, respectively, of the central beta distribution. 

    The following function from `D04_Binomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial/dreal_dist_binomial_pmf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p=0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).pdf(x)))
            fpm:  8.31376260782584E-06
            mpm:  0.00000831376260782584354650817212893963712224349115294444686650751864433939588739727037658959948
            dpm:  0.00000831376260782584354650817212893963712224349115294444686650751864433939588739727037658959947
            gpm:  8.3137626078258435465081721289396371222434911529444468665075186443393958873972703765895994728e-06
            apm: [8.313762607825843546508172128939637122243491152944446866507518644339395887397270376589599e-6 +/- 6.75e-94]
          sreal:  8.313767E-06
          dreal:  8.31376260782585E-06
          ereal:  8.3137626078258435472e-06
          qreal:  8.31376260782584354650817212893964e-06
          oreal:  8.3137626078258435465081721289396371222434911529444468665075186443393949e-06
          mreal:  8.31376260782584354650817212893963712224349115294444686650751864433939588739727037658959913E-06



|newpage|


.. method:: dist_binomial.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an binomial distribution:

    .. math:: \text{cdf}_X(x) = \sum_{j=0}^{k} \text{pmf}_X(j) = F_{\text{Beta}}(1-p; n-k, k+1).

    and `f_{\text{Beta}}(\cdot)` and  `F_{\text{Beta}}(\cdot)`  denote the PDF and CDF, respectively, of the central beta distribution.


    The following function from `D04_Binomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial/dreal_dist_binomial_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p=0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).cdf(x)))
            fpm:  8.47183919085112E-06
            mpm:  0.00000847183919085112223397266726221096260415479570962745751519719826528029877162245870325279944
            dpm:  0.00000847183919085112223397266726221096260415479570962745751519719826528029877162245870325279944
            gpm:  8.4718391908511222339726672622109626041547957096274575151971982652802987716224587032527994395e-06
            apm: [8.471839190851122233972667262210962604154795709627457515197198265280298771622458703e-6 +/- 9.08e-88]
          sreal:  8.471844E-06
          dreal:  8.47183919085111E-06
          ereal:  8.4718391908511222332e-06
          qreal:  8.47183919085112223397266726221097e-06
          oreal:  8.4718391908511222339726672622109626041547957096274575151971982652802988e-06
          mreal:  8.47183919085112223397266726221096260415479570962745751519719826528029877162245870325279911E-06




|newpage|

.. method:: dist_binomial.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an binomial distribution:

    .. math:: \text{sf}_X(x) = 1 - \text{cdf}_X(x).


    The following function from `D04_Binomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial/dreal_dist_binomial_sf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p=0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).sf(x)))
            fpm:  0.999991528160809
            mpm:  0.999991528160809148877766027332737789037395845204290372542484802801734719701228377541296747
            dpm:  0.999991528160809148877766027332737789037395845204290372542484802801734719701228377541296747
            gpm:  0.99999152816080914887776602733273778903739584520429037254248480280173471970122837754129674701
            apm: [0.999991528160809148877766027332737789037395845204290372542484802801734719701228377541297 +/- 9.08e-88]
          sreal:  0.9999915
          dreal:  0.999991528160809
          ereal:  0.99999152816080914878
          qreal:  0.999991528160809148877766027332738
          oreal:  0.99999152816080914887776602733273778903739584520429037254248480280173472
          mreal:  0.999991528160809148877766027332737789037395845204290372542484802801734719701228377541296748




|newpage|

.. method:: dist_binomial.hf(x)

    Returns `\text{hazard}(x)`, the value of the hazard function (:ref:`Hf <Dist_Hf>`) of the Binomial distribution. 


    The following function from `D04_Binomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial/dreal_dist_binomial_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p=0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).hf(x)))
            fpm:  8.31383304128243E-06
            mpm:  0.00000831383304128242887596513289007680015118598970411648343425584665788494385080053664470239461
            dpm:  0.00000831383304128242887596513289007680015118598970411648343425584665788494385080053664470239461
            gpm:  8.3138330412824288759651328900768001511859897041164834342558466578849438508005366447023946106e-06
            apm: [8.3138330412824288759651328900768001511859897041164834342558466578849438508005366447024e-6 +/- 1.10e-92]
          sreal:  8.313837E-06
          dreal:  8.31383304128243E-06
          ereal:  8.3138330412824288776e-06
          qreal:  8.3138330412824288759651328900768e-06
          oreal:  8.313833041282428875965132890076800151185989704116483434255846657884943e-06
          mreal:  8.31383304128242887596513289007680015118598970411648343425584665788494385080053664470239426E-06



|newpage|

.. method:: dist_binomial.chf(x)

    Returns `\text{chf}(x)`, the value of the cumulative hazard function (:ref:`Chf <Dist_Chf>`) of the Binomial distribution. 


    The following function from `D04_Binomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial/dreal_dist_binomial_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p=0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).chf(x)))
            fpm:  8.4718750769907E-06
            mpm:  0.00000847187507708344179048042124856924037556337635784069117905209017539126579168949868396224788
            dpm:  0.00000847187507708344179048042124856924037556337635784069117905209017539126579168949868396617219
            gpm:  8.4718750770834417904804212485692403755633763578406911790520901753912657916894986839624933333e-06
            apm: [8.471875077083441790480421248569240375563376357840691179052090175391265791689498684e-6 +/- 6.83e-88]
          sreal:  8.463895E-06
          dreal:  8.47187507673708E-06
          ereal:  8.4718750770835360041e-06
          qreal:  8.47187507708344179048042124866928e-06
          oreal:  8.4718750770834417904804212485692403755633763578406911790520901753958448e-06
          mreal:  8.47187507708344179048042124856924037556337635784069117905209017539126579168949868396124408E-06






|newpage|

.. method:: dist_binomial.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an binomial distribution. There is no closed form for the qtf: It is computed with Newton iterations where the starting values are from Boost.

    .. math:: \text{qtf}_X(q) =  tbd.


    The following function from `D04_Binomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial/dreal_dist_binomial_qtf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).qtf(q)))
            fpm:  9
            mpm:  9.0
            dpm:  9
            gpm:  9.0
            apm:  9.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  9
          dreal:  9
          ereal:  9
          qreal:  9
          oreal:  9
          mreal:  9




|newpage|

.. method:: dist_binomial.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an binomial distribution:

    .. math:: \text{isf}_X(q) = \text{qtf}_X(1-q).


    The following function from `D04_Binomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial/dreal_dist_binomial_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).isf(q)))
            fpm:  5
            mpm:  5.0
            dpm:  5
            gpm:  5.0
            apm:  5.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  5
          dreal:  5
          ereal:  5
          qreal:  5
          oreal:  5
          mreal:  5





|newpage|

.. method:: dist_binomial.mode()

    Returns the :ref:`mode <Dist_Mode>` of the binomial distribution, which is `0` if `(p < 0.5)` else `1`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).mode()))
            fpm:  8
            mpm:  8.0
            dpm:  8
            gpm:  8.0
            apm:  8.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  8
          dreal:  8
          ereal:  8
          qreal:  8
          oreal:  8
          mreal:  8




|cr|

.. method:: dist_binomial.median()

    Returns the :ref:`median <Dist_Median>`  of the binomial distribution. Calculated as `\displaystyle tbd`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).median()))
            fpm:  7
            mpm:  7.0
            dpm:  7
            gpm:  7.0
            apm:  7.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  7
          dreal:  7
          ereal:  7
          qreal:  7
          oreal:  7
          mreal:  7



|cr|

.. method:: dist_binomial.mean()

    Returns the  :ref:`mean <Dist_Mean>` (expected value) of the binomial distribution, which is `p`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; gui.setdps(90)
        >>> ffor ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).mean()))
            fpm:  7.5
            mpm:  7.5
            dpm:  7.50
            gpm:  7.5
            apm:  7.50000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  7.5
          dreal:  7.5
          ereal:  7.5
          qreal:  7.5
          oreal:  7.5
          mreal:  7.5



|cr|

.. method:: dist_binomial.variance()

    Returns the :ref:`variance <Dist_Variance>` of the binomial distribution. Calculated as `\displaystyle p (1-p)`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).variance()))
            fpm:  1.875
            mpm:  1.875
            dpm:  1.8750
            gpm:  1.875
            apm:  1.87500000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  1.875
          dreal:  1.875
          ereal:  1.875
          qreal:  1.875
          oreal:  1.875
          mreal:  1.875




|cr|

.. method:: dist_binomial.stdev()

    Returns the :ref:`standard deviation <Dist_Stdev>` of the binomial distribution. Calculated as `\displaystyle \sqrt{p (1-p)}`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).stdev()))
            fpm:  1.36930639376292
            mpm:  1.36930639376291528364242445700200533488186173749495813556723612433123319280680683450214609
            dpm:  1.36930639376291528364242445700200533488186173749495813556723612433123319280680683450214609
            gpm:  1.3693063937629152836424244570020053348818617374949581355672361243312331928068068345021460904
            apm: [1.36930639376291528364242445700200533488186173749495813556723612433123319280680683450214609 +/- 6.39e-91]
          sreal:  1.369306
          dreal:  1.36930639376292
          ereal:  1.3693063937629152836
          qreal:  1.36930639376291528364242445700201
          oreal:  1.3693063937629152836424244570020053348818617374949581355672361243312332
          mreal:  1.36930639376291528364242445700200533488186173749495813556723612433123319280680683450214609




|cr|

.. method:: dist_binomial.skewness()

    Returns the :ref:`skewness <Dist_Skewness>` of the binomial distribution. Calculated as `\displaystyle (1-2p)/\sqrt{p(1-p)}`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).skewness()))
            fpm:  -0.365148371670111
            mpm:  -0.365148371670110742304646521867201422635163129998655502817929633154995518081815155867238957
            dpm:  -0.365148371670110742304646521867201422635163129998655502817929633154995518081815155867238957
            gpm:  -0.36514837167011074230464652186720142263516312999865550281792963315499551808181515586723895743
            apm: [-0.365148371670110742304646521867201422635163129998655502817929633154995518081815155867238957 +/- 6.27e-91]
          sreal:  -0.3651484
          dreal:  -0.365148371670111
          ereal:  -0.3651483716701107423
          qreal:  -0.365148371670110742304646521867201
          oreal:  -0.36514837167011074230464652186720142263516312999865550281792963315499552
          mreal:  -0.365148371670110742304646521867201422635163129998655502817929633154995518081815155867238957




|cr|

.. method:: dist_binomial.kurtosis()

    Returns the 'proper' :ref:`kurtosis <Dist_Kurtosis>` (normalized fourth moment) of the binomial distribution. Calculated as `\displaystyle 3+(1-6p(1-p))/(p(1-p))`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).kurtosis()))
            fpm:  2.93333333333333
            mpm:  2.93333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm:  2.93333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm:  2.9333333333333333333333333333333333333333333333333333333333333333333333333333333333333333334
            apm: [2.93333333333333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 3.39e-90]
          sreal:  2.933333
          dreal:  2.93333333333333
          ereal:  2.9333333333333333334
          qreal:  2.93333333333333333333333333333333
          oreal:  2.9333333333333333333333333333333333333333333333333333333333333333333333
          mreal:  2.93333333333333333333333333333333333333333333333333333333333333333333333333333333333333333




|cr|

.. method:: dist_binomial.kurtosis_excess()

    Returns the :ref:`kurtosis excess <Dist_KurtosisExcess>` of the binomial distribution. Calculated as `\displaystyle (1-6p(1-p))/(p(1-p))`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).kurtosis_excess()))
            fpm:  -0.0666666666666667
            mpm:  -0.0666666666666666666666666666666666666666666666666666666666666666666666666666666666666666667
            dpm:  -0.0666666666666666666666666666666666666666666666666666666666666666666666666666666666666666667
            gpm:  -0.066666666666666666666666666666666666666666666666666666666666666666666666666666666666666666665
            apm: [-0.0666666666666666666666666666666666666666666666666666666666666666666666666666666666666666667 +/- 5.08e-92]
          sreal:  -0.06666667
          dreal:  -0.0666666666666667
          ereal:  -0.06666666666666666667
          qreal:  -0.0666666666666666666666666666666667
          oreal:  -0.066666666666666666666666666666666666666666666666666666666666666666666667
          mreal:  -0.0666666666666666666666666666666666666666666666666666666666666666666666666666666666666666666




|cr|

.. method:: dist_binomial.support_lower_endpoint()

    Returns the :ref:`support <Dist_Support_Lower_Endpoint>` of the binomial distribution as a tuple (left, right).

    .. math:: \text{SupportLowerEndpoint}_X = 0



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).support_lower_endpoint()))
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

.. method:: dist_binomial.support_upper_endpoint()

    Returns the :ref:`support <Dist_Support_Upper_Endpoint>` of the binomial distribution as a tuple (left, right).

    .. math:: \text{SupportUpperEndpoint}_X = \text{ctx.maxvalue()}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).support_upper_endpoint()))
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




|cr|

.. method:: dist_binomial.range_lower_endpoint()

    Returns the valid :ref:`range <Dist_Range_Lower_Endpoint>` of the binomial distribution as a tuple (left, right).

    .. math:: \text{RangeLowerEndpoint}_X = 0


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).range_lower_endpoint()))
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

.. method:: dist_binomial.range_upper_endpoint()

    Returns the valid :ref:`range <Dist_Range_Upper_Endpoint>` of the binomial distribution as a tuple (left, right).

    .. math:: \text{RangeUpperEndpoint}_X =  +\infty


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p = 0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).range_upper_endpoint()))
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

.. method:: dist_binomial.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an binomial distribution:

    .. math::  C_X(t) = \left(P e^{it} + Q\right)^n.

    The following function from `D04_Binomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', n = [120], tlim = [-0.25, 0.25])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial/fpm_dist_binomial_c_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p=0.75; t = 0.9; gui.setdps(40)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_binomial(n, p).c_x(t)))
            fpm:  (0.387457728987243, 0.257578373806911)
            mpm:  (0.3874577289872435038548748335194557566258, 0.2575783738069109554538470761097611753914)
            dpm:  (0.3874577289872435038548748335194557566262, 0.2575783738069109554538470761097611753913)
            gpm:  (0.387457728987243503854874833519455756625791, 0.257578373806910955453847076109761175391431)
            apm: ([0.387457728987243503854874833519455756626 +/- 6.67e-40], [0.257578373806910955453847076109761175391 +/- 7.68e-40])



|newpage|

.. method:: dist_binomial.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an binomial distribution:

    .. math:: M_X(t) = \left(P e^{t} + Q\right)^n.

    .. math:: L_X(t) =  \left(P e^{-t} + Q\right)^n.

    The following function from `D04_Binomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', n = [3, 5, 7], tlim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial/fpm_dist_binomial_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p=0.75; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).m_x(t)))
            fpm:  1626.38426850091
            mpm:  1626.38426850090577588865899208624437549281276071809790350090775049021854895418526252354638
            dpm:  1626.38426850090577588865899208624437549281276071809790350090775049021854895418526252354639
            gpm:  1626.3842685009057758886589920862443754928127607180979035009077504902185489541852625235463799
            apm: [1626.3842685009057758886589920862443754928127607180979035009077504902185489541852625235464 +/- 3.44e-86]




|newpage|

.. method:: dist_binomial.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an binomial distribution:

    .. math:: K_X(t) = K_X(t) = n \log \left(P e^t + Q\right).


    `K_X(t)`, the cumulant generating function, and its `j^{\text{th}}` derivatives, `K_X^{(j)}(t), j = 1 \ldots k`, of a random variable `X`, following a binomial distribution, are defined as

    .. math::  K_X(t) = n \log \left(p \cdot e^t + 1-p\right),

    .. math::  K_X^{(1)}(t) = \frac{n \cdot p  \cdot e^x}{p(e^x-1)+1},

    .. math::  K_X^{(2)}(t) = -\frac{n (p-1) p \cdot e^x}{(p(e^x-1)+1)^2},

    .. math::  K_X^{(3)}(t) = \frac{n (p-1) p \cdot e^x ( p \cdot e^x +p-1)}{(p(e^x-1)+1)^3},


    and for `j \ge 4` the derivatives are calculated by numerically differentiating `K_X^{(3)}(t)`.


    The following function from `D04_Binomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', n = [3, 5, 7], klim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D04_Binomial/fpm_dist_binomial_k_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 10; p=0.75; t = -0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_binomial(n, p).k_x(t)))
            fpm:  -5.88918264269437
            mpm:  -5.88918264269437175628139964780515959888612101407894392876695783180438270249176415096401229
            dpm:  -5.88918264269437175628139964780515959888612101407894392876695783180438270249176415096401231
            gpm:  -5.8891826426943717562813996478051595988861210140789439287669578318043827024917641509640122928
            apm: [-5.8891826426943717562813996478051595988861210140789439287669578318043827024917641509640123 +/- 1.12e-89]







|newpage|

.. method:: dist_binomial.moments(k)

    Returns the first `j` central moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, 
    following an binomial distribution. The raw moments are calculated from the central moments `\mu_j, j = 1 \ldots k`, which are calculated recursively from the first two moments `\mu_1` and `\mu_2` (see Rinne, page 260):

    .. math::  \mu^{}_X(j) = n p (1-p) \sum_{i=0}^{j-2} \binom{j-1}{i} \mu_i - p \sum_{i=0}^{j-2}  \binom{j-1}{i} \mu_{i+1},  \quad  j>2; \quad \mu_1 = n p,  \quad  \mu_2 = n p (1-p).


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_binomial(n, p).moments(k)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 7.5
            mpm, mu[1]: 7.5
            dpm, mu[1]: 7.50
            gpm, mu[1]: 7.5
            apm, mu[1]: 7.50000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[2]: 58.125
            mpm, mu[2]: 58.125
            dpm, mu[2]: 58.125000
            gpm, mu[2]: 58.125
            apm, mu[2]: 58.1250000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[3]: 463.125
            mpm, mu[3]: 463.125
            dpm, mu[3]: 463.125000000
            gpm, mu[3]: 463.125
            apm, mu[3]: 463.125000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[4]: 3779.0625
            mpm, mu[4]: 3779.0625
            dpm, mu[4]: 3779.062500000000
            gpm, mu[4]: 3779.0625
            apm, mu[4]: 3779.06250000000000000000000000000000000000000000000000000000000000000000000000000000000000




|newpage|

.. method:: dist_binomial.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, 
    following an binomial distribution. The cumulants are calculated from the central moments `\mu_j, j = 1 \ldots k`, which are calculated recursively from the first two moments `\mu_1` and `\mu_2` (see Rinne, page 260):

    .. math::  \mu^{}_X(j) = n p (1-p) \sum_{i=0}^{j-2} \binom{j-1}{i} \mu_i - p \sum_{i=0}^{j-2}  \binom{j-1}{i} \mu_{i+1},  \quad  j>2; \quad \mu_1 = n p,  \quad  \mu_2 = n p (1-p).



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_binomial(n, p).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 7.5
            mpm, kappa[1]: 7.5
            dpm, kappa[1]: 7.50
            gpm, kappa[1]: 7.5
            apm, kappa[1]: 7.50000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[2]: 1.875
            mpm, kappa[2]: 1.875
            dpm, kappa[2]: 1.8750
            gpm, kappa[2]: 1.875
            apm, kappa[2]: 1.87500000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[3]: -0.9375
            mpm, kappa[3]: -0.9375
            dpm, kappa[3]: -0.9375000
            gpm, kappa[3]: -0.9375
            apm, kappa[3]: -0.937500000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[4]: -0.234375
            mpm, kappa[4]: -0.234375
            dpm, kappa[4]: -0.2343750000
            gpm, kappa[4]: -0.234375
            apm, kappa[4]: -0.234375000000000000000000000000000000000000000000000000000000000000000000000000000000000000






**Approximations**



.. method:: ctx.binomial_ft(x, n, results='cdf')

    where ``ctx`` is ``fpm``, ``mpm``, ``ipm``, ``dec``, ``gmp`` or ``apm``.

    Calculates the pdf, cdf and sf from the characteristic function (see  :ref:`pmf_from_cf_lattice() <rst_pmf_from_cf_lattice>` and  :ref:`cdf_from_cf_lattice() <rst_cdf_from_cf_lattice>`).


.. method:: ctx.binomial_ecf(k, n, p, results='cdf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Edgeworth approximation to the pdf, cdf and sf, support `k \in \{0, \cdots n\}`.



.. method:: ctx.binomial_ecf_inv(q, n, p, results='qtf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Cornish-Fisher approximation to the qtf and isf.




.. method:: ctx.binomial_spa(k, n, p, results='cdf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Luggannini-Rice saddlepoint approximation of the pdf, cdf and sf.

    The saddlepoint is given by

    .. math:: \hat{s}(x)= \log \left( \frac{k Q}{(n-k) P} \right).



.. method:: ctx.binomial_spa_inv(q, n, p, results='qtf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the inverse Jensen saddlepoint approximation of the qtf and isf.


