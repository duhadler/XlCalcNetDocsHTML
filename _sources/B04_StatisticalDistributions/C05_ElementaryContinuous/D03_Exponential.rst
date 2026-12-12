

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_exponential: 

Exponential distribution 
-------------------------------------------------------------------------------


The exponential distribution is a continuous probability distribution  with rate parameter `\lambda_1 > 0`, and the support interval `[0, +\infty)`.

See also Wikipedia :cite:p:`WikipediaDis12`, MathWorld :cite:p:`WolframDis12`, BoostMath :cite:p:`BoostDis12`, :cite:t:`CharfunDis12`, R (Statistical System) :cite:p:`RDis12`, :cite:t:`Ehrhardt2018` (3.9.7).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential.cs>`__. 


|cr|

.. _Ctx_ExponentialPdf:

.. method:: math53.exponential_pdf(lambda1, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the exponential distribution:

    .. math:: \text{pdf}(x) = \lambda_1 \exp(-\lambda_1 x).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> lambda1 = 10; x = 1.6
        >>> print('math53:', math53.exponential_pdf(lambda1, x))
        >>> print(' dreal:', dreal.dist_exponential(lambda1).pdf(x))
        >>> print('   fpm:', fpm.dist_exponential(lambda1).pdf(x))
            math53: 1.1253517471925912e-06
             dreal: 1.1253517471925912e-06
               fpm: 1.1253517471925912e-06


|cr|

.. _Ctx_ExponentialCdf:

.. method:: math53.exponential_cdf(lambda1, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the exponential distribution:

    .. math:: \text{cdf}(x) = 1 - \exp(-\lambda_1 x) = -\text{expm1}(-\lambda_1 x).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> lambda1 = 10; x = 1.6
        >>> print('math53:', math53.exponential_cdf(lambda1, x))
        >>> print(' dreal:', dreal.dist_exponential(lambda1).cdf(x))
        >>> print('   fpm:', fpm.dist_exponential(lambda1).cdf(x))
            math53: 0.9999998874648253
             dreal: 0.9999998874648253
               fpm: 0.999999887464825



|cr|

.. _Ctx_ExponentialQtf:

.. method:: math53.exponential_qtf(lambda1, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the exponential distribution:

    .. math:: \text{qtf}(q) =  - \text{log1p}(-q)/\lambda_1.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> lambda1 = 10; q = 0.9;
        >>> print('math53:', math53.exponential_qtf(lambda1, q))
        >>> print(' dreal:', dreal.dist_exponential(lambda1).qtf(q))
        >>> print('   fpm:', fpm.dist_exponential(lambda1).qtf(q))
            math53: 0.23025850929940458
             dreal: 0.23025850929940458
               fpm: 0.230258509299405



|cr|



.. py:class:: ctx.dist_exponential(lambda1)

    Returns an instance of the ``dist_exponential`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_exponential = mpm.dist_exponential(lambda1=2) # create an exponential distribution with lambda1=2
        >>> dist_exponential.pdf(x=3) # evaluate the pdf at x=3
            mpf('0.004957504353332717')




|newpage|

.. method:: dist_exponential.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an exponential distribution:

    .. math:: \text{pdf}_X(x) = \lambda_1 \exp(-\lambda_1 x).

    The following function from `D03_Exponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'pdf', lambda1 = [3, 5, 7], xlim = [0.0, 2])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential/dreal_dist_exponential_pdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).pdf(x)))
            fpm:  0.0247875217666636
            mpm:  0.024787521766663584230451674308166678915064795855339450508786240062761942282939901823747204
            dpm:  0.0247875217666635842304516743081666789150647958553394505087862400627619422829399018237472040
            gpm:  0.024787521766663584230451674308166678915064795855339450508786240062761942282939901823747204018
            apm: [0.024787521766663584230451674308166678915064795855339450508786240062761942282939901823747204 +/- 9.70e-92]
          sreal:  0.02478752
          dreal:  0.0247875217666636
          ereal:  0.02478752176666358423
          qreal:  0.0247875217666635842304516743081667
          oreal:  0.024787521766663584230451674308166678915064795855339450508786240062761942
          mreal:  0.024787521766663584230451674308166678915064795855339450508786240062761942282939901823747204




|newpage|


.. method:: dist_exponential.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an exponential distribution:

    .. math:: \text{cdf}_X(x) = 1 - \exp(-\lambda_1 x) = -\text{expm1}(-\lambda_1 x).


    The following function from `D03_Exponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'cdf', lambda1 = [3, 5, 7], xlim = [0.0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential/dreal_dist_exponential_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> lambda1 = 10; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).cdf(x)))
            fpm:  0.997521247823334
            mpm:  0.99752124782333364157695483256918333210849352041446605494912137599372380577170600981762528
            dpm:  0.99752124782333364157695483256918333210849352041446605494912137599372380577170600981762528
            gpm:  0.99752124782333364157695483256918333210849352041446605494912137599372380577170600981762527957
            apm: [0.997521247823333641576954832569183332108493520414466054949121375993723805771706009817625280 +/- 5.60e-91]
          sreal:  0.9975212
          dreal:  0.997521247823334
          ereal:  0.99752124782333364156
          qreal:  0.997521247823333641576954832569183
          oreal:  0.9975212478233336415769548325691833321084935204144660549491213759937238
          mreal:  0.99752124782333364157695483256918333210849352041446605494912137599372380577170600981762528





|newpage|

.. method:: dist_exponential.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an exponential distribution:

    .. math:: \text{sf}_X(x) = \exp(-\lambda_1 x).


    The following function from `D03_Exponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'sf', lambda1 = [3, 5, 7], xlim = [0.0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential/dreal_dist_exponential_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> lambda1 = 10; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).sf(x)))
            fpm:  0.00247875217666636
            mpm:  0.0024787521766663584230451674308166678915064795855339450508786240062761942282939901823747204
            dpm:  0.00247875217666635842304516743081666789150647958553394505087862400627619422829399018237472040
            gpm:  0.0024787521766663584230451674308166678915064795855339450508786240062761942282939901823747204017
            apm: [0.00247875217666635842304516743081666789150647958553394505087862400627619422829399018237472040 +/- 9.60e-93]
          sreal:  0.002478752
          dreal:  0.00247875217666636
          ereal:  0.002478752176666358423
          qreal:  0.00247875217666635842304516743081667
          oreal:  0.0024787521766663584230451674308166678915064795855339450508786240062761942
          mreal:  0.0024787521766663584230451674308166678915064795855339450508786240062761942282939901823747204






|newpage|

.. method:: dist_exponential.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an exponential distribution:

    .. math:: \text{hf}_X(x) = \lambda_1


    The following function from `D03_Exponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'hf', lambda1 = [3, 5, 7], xlim = [0.0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential/dreal_dist_exponential_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> lambda1 = 10; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).hf(x)))
            fpm:  10.0
            mpm:  10.0
            dpm:  10.0
            gpm:  10.0
            apm: [10.0 +/- 1.11e-15]
          sreal:  10.0
          dreal:  10.0
          ereal:  10.0
          qreal:  10.0
          oreal:  10.0
          mreal:  10.0




|newpage|

.. method:: dist_exponential.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an exponential distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D03_Exponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'chf', lambda1 = [3, 5, 7], xlim = [0.0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential/dreal_dist_exponential_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> lambda1 = 10; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).chf(x)))
            fpm:  6
            mpm:  6.0
            dpm:  6.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
            gpm:  6.0
            apm: [6.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 4.53e-90]
          sreal:  6
          dreal:  6
          ereal:  6
          qreal:  6
          oreal:  6
          mreal:  6





|newpage|

.. method:: dist_exponential.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an exponential distribution:

    .. math:: \text{qtf}_X(q) =  - \text{log1p}(-q)/\lambda_1.


    The following function from `D03_Exponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'qtf', lambda1 = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential/dreal_dist_exponential_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).qtf(q)))
            fpm:  0.230258509299405
            mpm:  0.230258509299404568401799145468436420760110148862877297603332790096757260967735248023599721
            dpm:  0.230258509299404568401799145468436420760110148862877297603332790096757260967735248023599721
            gpm:  0.23025850929940456840179914546843642076011014886287729760333279009675726096773524802359972056
            apm: [0.230258509299404568401799145468436420760110148862877297603332790096757260967735248023599720 +/- 5.82e-91]
          sreal:  0.2302585
          dreal:  0.230258509299405
          ereal:  0.23025850929940456838
          qreal:  0.230258509299404568401799145468436
          oreal:  0.23025850929940456840179914546843642076011014886287729760333279009675727
          mreal:  0.23025850929940456840179914546843642076011014886287729760333279009675726096773524802359972





|newpage|

.. method:: dist_exponential.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an exponential distribution:

    .. math:: \text{isf}_X(q) =  - \text{log}(q)/\lambda_1.


    The following function from `D03_Exponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            #from xlcalcnet import *
            gui_plot(ctx = dreal, target = 'isf', lambda1 = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential/dreal_dist_exponential_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).isf(q)))
            fpm:  0.0105360515657826
            mpm:  0.0105360515657826301227500980839312798306120372983274072563939233692584023240134546488765695
            dpm:  0.0105360515657826301227500980839312798306120372983274072563939233692584023240134546488765695
            gpm:  0.010536051565782630122750098083931279830612037298327407256393923369258402324013454648876569541
            apm: [0.0105360515657826301227500980839312798306120372983274072563939233692584023240134546488765696 +/- 6.46e-92]
          sreal:  0.01053605
          dreal:  0.0105360515657826
          ereal:  0.010536051565782630125
          qreal:  0.0105360515657826301227500980839313
          oreal:  0.010536051565782630122750098083931279830612037298327407256393923369258403
          mreal:  0.0105360515657826301227500980839312798306120372983274072563939233692584023240134546488765696







|newpage|

.. method:: dist_exponential.mode()

    Returns the mode of a random variable `X`, following an exponential distribution.

    .. math:: \text{mode}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).mode()))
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

.. method:: dist_exponential.median()

    Returns the median of a random variable `X`, following an exponential distribution:

    .. math:: \text{median}_X =  - \text{log}(0.5)/\lambda_1.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).median()))
            fpm:  0.0693147180559945
            mpm:  0.0693147180559945309417232121458176568075500134360255254120680009493393621969694715605863327
            dpm:  0.0693147180559945309417232121458176568075500134360255254120680009493393621969694715605863327
            gpm:  0.069314718055994530941723212145817656807550013436025525412068000949339362196969471560586332698
            apm: [0.0693147180559945309417232121458176568075500134360255254120680009493393621969694715605863327 +/- 1.94e-92]
          sreal:  0.06931472
          dreal:  0.0693147180559945
          ereal:  0.069314718055994530943
          qreal:  0.0693147180559945309417232121458177
          oreal:  0.069314718055994530941723212145817656807550013436025525412068000949339362
          mreal:  0.0693147180559945309417232121458176568075500134360255254120680009493393621969694715605863327



|cr|

.. method:: dist_exponential.mean()

    Returns the mean of a random variable `X`, following an exponential distribution:

    .. math:: \text{mean}_X = \frac{1}{\lambda_1}.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).mean()))
            fpm:  0.1
            mpm:  0.1
            dpm:  0.1
            gpm:  0.099999999999999999999999999999999999999999999999999999999999999999999999999999999999999999997
            apm: [0.100000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.85e-92]
          sreal:  0.1
          dreal:  0.1
          ereal:  0.1
          qreal:  0.1
          oreal:  0.1
          mreal:  0.1



|cr|

.. method:: dist_exponential.variance()

    Returns the variance of a random variable `X`, following an exponential distribution:

    .. math:: \text{variance}_X = \frac{1}{\lambda_1^2}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(a, b).variance()))
            fpm:  0.01
            mpm:  0.01
            dpm:  0.01
            gpm:  0.010000000000000000000000000000000000000000000000000000000000000000000000000000000000000000003
            apm: [0.010000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 9.90e-93]
          sreal:  0.01
          dreal:  0.01
          ereal:  0.010000000000000000001
          qreal:  0.01
          oreal:  0.01
          mreal:  0.01



|cr|

.. method:: dist_exponential.stdev()

    Returns the standard deviation of a random variable `X`, following an exponential distribution:

    .. math:: \text{stdev}_X = \frac{1}{\lambda_1}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).stdev()))
            fpm:  0.1
            mpm:  0.1
            dpm:  0.1
            gpm:  0.10000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001
            apm: [0.100000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 7.79e-92]
          sreal:  0.1
          dreal:  0.1
          ereal:  0.1
          qreal:  0.1
          oreal:  0.1
          mreal:  0.1



|cr|

.. method:: dist_exponential.skewness()

    Returns the skewness of a random variable `X`, following an dist_exponential distribution:

    .. math:: \text{skewness}_X = 2

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).skewness()))
            fpm:  2
            mpm:  2.0
            dpm:  2
            gpm:  1.999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
            apm: [2.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 9.67e-90]
          sreal:  2
          dreal:  2
          ereal:  2
          qreal:  2
          oreal:  2
          mreal:  2


|cr|

.. method:: dist_exponential.kurtosis()

    Returns the kurtosis of a random variable `X`, following an exponential distribution:

    .. math:: \text{kurtosis}_X = 9

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).kurtosis()))
            fpm:  9
            mpm:  8.99999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
            dpm:  9
            gpm:  8.9999999999999999999999999999999999999999999999999999999999999999999999999999999999999999921
            apm: [9.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 5.22e-89]
          sreal:  9
          dreal:  9
          ereal:  9
          qreal:  9
          oreal:  9
          mreal:  9



|cr|

.. method:: dist_exponential.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an exponential distribution:

    .. math:: \text{KurtosisExcess}_X =  6

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).kurtosis_excess()))
            fpm:  6
            mpm:  5.99999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
            dpm:  6
            gpm:  5.9999999999999999999999999999999999999999999999999999999999999999999999999999999999999999931
            apm: [6.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 5.22e-89]
          sreal:  6
          dreal:  6
          ereal:  6
          qreal:  6
          oreal:  6
          mreal:  6


|cr|

.. method:: dist_exponential.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an dist_exponential distribution:

    .. math:: \text{SupportLowerEndpoint}_X = \text{ctx.lowestvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).support_lower_endpoint()))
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

.. method:: dist_exponential.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an exponential distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).support_upper_endpoint()))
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

.. method:: dist_exponential.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an exponential distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).range_lower_endpoint()))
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

.. method:: dist_exponential.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an exponential distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).range_upper_endpoint()))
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

.. method:: dist_exponential.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an exponential distribution:

    .. math:: C_X(t) = \frac{\lambda}{\lambda - i t}.


    The following function from `D03_Exponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            #from xlcalcnet import *
            gui_plot(ctx = fpm, target = 'c_x', lambda1 = [4], tlim = [-0.25, 0.25])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential/fpm_dist_exponential_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; t = 0.9; gui.setdps(40)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_exponential(lambda1).c_x(t)))
            fpm:  (0.991965082829084, 0.0892768574546176)
            mpm:  (0.9919650828290844162285487550838210494991, 0.08927685745461759746056938795754389445491)
            dpm:  (0.9919650828290844162285487550838210494991, 0.08927685745461759746056938795754389445492)
            gpm:  (0.991965082829084416228548755083821049499061, 0.0892768574546175974605693879575438944549145)
            apm: ([0.9919650828290844162285487550838210494990 +/- 9.00e-41], [0.0892768574546175974605693879575438944549 +/- 1.93e-41])






|newpage|

.. method:: dist_exponential.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an exponential distribution:

    .. math::  M_X(t) =  \frac{\lambda}{\lambda - t}, \quad \text{for } t < \lambda.

    The following function from `D03_Exponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            #from xlcalcnet import *
            gui_plot(ctx = fpm, target = 'm_x', lambda1 = [3, 5, 7], tlim = [-2, 2])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential/fpm_dist_exponential_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; t = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).m_x(t)))
            fpm:  1.0989010989011
            mpm:  1.0989010989010989010989010989010989010989010989010989010989010989010989010989011
            dpm:  1.0989010989010989010989010989010989010989010989010989010989010989010989010989011
            gpm:  1.0989010989010989010989010989010989010989010989010989010989010989010989010989011
            apm: [1.0989010989010989010989010989010989010989010989010989010989010989010989010989011 +/- 6.61e-81]






|newpage|

.. method:: dist_exponential.k_x(t, k = 0)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an exponential distribution:

    .. math:: K_X(t) =  \log \left( \frac{\lambda}{\lambda - t} \right)  , \quad \text{for } t < \lambda.

    The following function from `D03_Exponential.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            #from xlcalcnet import *
            gui_plot(ctx = fpm, target = 'k_x', lambda1 = [3, 5, 7], tlim = [-2, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D03_Exponential/fpm_dist_exponential_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; t = -0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_exponential(lambda1).k_x(t)))
            fpm:  -0.0861776962410524
            mpm:  -0.086177696241052332341333542840473235858145906245685201008217752745758064840458022
            dpm:  -0.086177696241052332341333542840473235858145906245685201008217752745758064840458021
            gpm:  -0.08617769624105233234133354284047323585814590624568520100821775274575806484045802186
            apm: [-0.08617769624105233234133354284047323585814590624568520100821775274575806484045802 +/- 3.60e-81]







|newpage|

.. method:: dist_exponential.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an exponential distribution.

    .. math:: \mu'_{X}(n) = \frac{n!}{\lambda^n}.



    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_exponential(lambda1).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 0.1
            mpm, mu[1]: 0.1
            dpm, mu[1]: 0.1
            gpm, mu[1]: 0.1000000000000000000000000000000000000000000000000000000000000000000000000000000001
            apm, mu[1]: [0.10000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.11e-82]

            fpm, mu[2]: 0.02
            mpm, mu[2]: 0.02
            dpm, mu[2]: 0.02
            gpm, mu[2]: 0.02000000000000000000000000000000000000000000000000000000000000000000000000000000001
            apm, mu[2]: [0.020000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 5.54e-83]

            fpm, mu[3]: 0.006
            mpm, mu[3]: 0.006
            dpm, mu[3]: 0.006
            gpm, mu[3]: 0.006000000000000000000000000000000000000000000000000000000000000000000000000000000002
            apm, mu[3]: [0.0060000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.50e-83]

            fpm, mu[4]: 0.0024
            mpm, mu[4]: 0.0024
            dpm, mu[4]: 0.0024
            gpm, mu[4]: 0.002399999999999999999999999999999999999999999999999999999999999999999999999999999998
            apm, mu[4]: [0.0024000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 5.99e-84]






|newpage|

.. method:: dist_exponential.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following an exponential distribution. The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> lambda1 = 10; k=4; gui.setdps(80)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_exponential(lambda1).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 0.1
            mpm, kappa[1]: 0.1
            dpm, kappa[1]: 0.1
            gpm, kappa[1]: 0.1000000000000000000000000000000000000000000000000000000000000000000000000000000001
            apm, kappa[1]: [0.10000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.11e-82]

            fpm, kappa[2]: 0.009999999999999998
            mpm, kappa[2]: 0.01
            dpm, kappa[2]: 0.01
            gpm, kappa[2]: 0.01000000000000000000000000000000000000000000000000000000000000000000000000000000001
            apm, kappa[2]: [0.010000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 8.11e-83]

            fpm, kappa[3]: 0.002
            mpm, kappa[3]: 0.002
            dpm, kappa[3]: 0.002
            gpm, kappa[3]: 0.001999999999999999999999999999999999999999999999999999999999999999999999999999999998
            apm, kappa[3]: [0.0020000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 5.45e-83]

            fpm, kappa[4]: 0.0005999999999999998
            mpm, kappa[4]: 0.0006
            dpm, kappa[4]: 0.0006
            gpm, kappa[4]: 0.0005999999999999999999999999999999999999999999999999999999999999999999999999999999964
            apm, kappa[4]: [0.0006000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 3.61e-83]














