

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_negative_binomial: 

Negative binomial distribution 
===============================================================================


The negative binomial distribution is a discrete (lattice) probability distribution with target for number of successful trials `r > 0` and success probability `0 \le p \le 1`.

See also  Wikipedia :cite:p:`WikipediaDis34`, MathWorld :cite:p:`WolframDis34`, BoostMath :cite:p:`BoostDis34` , and :cite:t:`CharfunDis34`, R (Statistical System) :cite:p:`RDis34`, :cite:t:`Ehrhardt2018` (3.9.23).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_NegBinomial.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_NegBinomial.cs>`__. 




|cr|

.. _Ctx_NegbinomPmf:

.. method:: math53.negbinomial_pmf(r, p, k)

    Returns `\text{pmf}(x)`, the value of the probability mass function (:ref:`Pmf <Dist_Pmf>`) of the negative binomial distribution:

    .. math:: \text{pmf}(x) = \frac{\Gamma(k+r)}{k! \Gamma(r)} p^r (1-p)^k.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; x = 8
        >>> print('math53:', math53.math53.negbinomial_pmf(r, p, x))
        >>> print(' dreal:', dreal.dist_negbinomial(r, p).pmf(x))
        >>> print('   fpm:', fpm.dist_negbinomial(r, p).pmf(x))
            math53: 0.02088900058879519
             dreal: 0.02088900058879515
               fpm: 0.02088900058879517



|cr|

.. _Ctx_NegbinomCdf:

.. method:: math53.negbinomial_cdf(r, p, k)

    where ``Ctx`` is ``Math53`` or ``CtxBoost``.

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the negative binomial distribution:

    .. math:: \text{cdf}(x) = \sum_{j=0}^{k} \text{pmf}_X(j) = \text{ibeta}(r, k+1, p).

    Here `\text{ibeta}(\cdot)` denotes the real normalised incomplete beta function (:ref:`RealIBeta <rst_mpm_ibeta>`).


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; x = 8
        >>> print('math53:', math53.bernoulli_cdf(nu, x))
        >>> print(' dreal:', dreal.dist_negbinomial(r, p).cdf(x))
        >>> print('   fpm:', fpm.dist_negbinomial(r, p).cdf(x))
            math53: 0.9806522204016801
             dreal: 0.9806522204016801
               fpm: 0.9806522204016801



|cr|

.. _Ctx_NegbinomQtf:

.. method:: math53.negbinomial_qtf(r, p, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the negative binomial distribution:

    .. math:: \text{qtf}(q) = \mathrm{ibeta\_invb}(r, p, q) - 1.

    Here `\mathrm{ibeta\_invb}(\cdot)` denotes the inverse (on parameter b) of the real normalised incomplete beta function.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p = 0.75; q = 0.9;
        >>> print('math53:', math53.math53.negbinomial_qtf(r, p, q))
        >>> print(' dreal:', dreal.dist_negbinomial(r, p).qtf(q))
        >>> print('   fpm:', fpm.dist_negbinomial(r, p).qtf(q))
            math53: 6.0
             dreal: 6.0
               fpm: 6.0




|cr|


.. py:class:: ctx.dist_negbinomial(r, p)

    Returns an ``dist_negbinomial`` object, which gives access to the functions described below:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_negbinomial = mpm.dist_negbinomial(r=5, p=0.3) # create a negative binomial distribution with parameters r=5 and p=0.3
        >>> dist_negbinomial.pmf(k=0) # evaluate the pmf at x=0
            mpf('0.0024299999999999994')



|newpage|

.. method:: dist_negbinomial.pmf(x)

    Returns `\text{pmf}_X(x)`, the probability mass function (pmf) of a random variable `X`, following an negative binomial distribution:

    .. math:: \text{pmf}_X(x) = \frac{\Gamma(n+k)}{K! \Gamma(n)} P^n (1-P)^k.

    and `f_{\text{Beta}}(\cdot)` and  `F_{\text{Beta}}(\cdot)`  denote the PDF and CDF, respectively, of the central beta distribution. The following recursions are used for the PMF:

    .. math:: \text{Pr}(X=k+1 |n) = \frac{(n+k) (1-P)}{(k+1) } \text{Pr}(X=k |n)

    .. math:: \text{Pr}(X=k-1 |n) = \frac{k}{(n-k+1)(1-P)} \text{Pr}(X=k |n)

    The following function from `D05_Negbinomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial/dreal_dist_negbinomial_pmf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).pdf(x)))
            fpm:  0.107915172289597
            mpm:  0.107915172289596617166012791648563787791159080754319922752721013690131695403268863256104962
            dpm:  0.107915172289596617166012791648563787791159080754319922752721013690131695403268863256104962
            gpm:  0.10791517228959661716601279164856378779115908075431992275272101369013169540326886325610496225
            apm: [0.107915172289596617166012791648563787791159080754319922752721013690131695403268863256104962 +/- 8.41e-91]
          sreal:  0.1079152
          dreal:  0.107915172289597
          ereal:  0.10791517228959661721
          qreal:  0.107915172289596617166012791648564
          oreal:  0.1079151722895966171660127916485637877911590807543199227527210136901317
          mreal:  0.107915172289596617166012791648563787791159080754319922752721013690131695403268863256104965



|newpage|


.. method:: dist_negbinomial.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an negative binomial distribution:

    .. math:: \text{cdf}_X(x) = \sum_{j=0}^{k} \text{pmf}_X(j) = F_{\text{Beta}}(1-p; r,k+1).

    and `f_{\text{Beta}}(\cdot)` and  `F_{\text{Beta}}(\cdot)`  denote the PDF and CDF, respectively, of the central beta distribution.


    The following function from `D05_Negbinomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial/dreal_dist_negbinomial_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).cdf(x)))
            fpm:  0.131649920661691
            mpm:  0.131649920661690518759687926091184006232476316677294817231316509951922413326081461750843373
            dpm:  0.131649920661690518759687926091184006232476316677294817231316509951922413326081461750843373
            gpm:  0.13164992066169051875968792609118400623247631667729481723131650995192241332608146175084337301
            apm: [0.13164992066169051875968792609118400623247631667729481723131650995192241332608146175084337 +/- 5.05e-90]
          sreal:  0.1316499
          dreal:  0.131649920661691
          ereal:  0.13164992066169051887
          qreal:  0.131649920661690518759687926091184
          oreal:  0.13164992066169051875968792609118400623247631667729481723131650995192242
          mreal:  0.131649920661690518759687926091184006232476316677294817231316509951922410794305948771750701




|newpage|

.. method:: dist_negbinomial.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an negative binomial distribution:

    .. math:: \text{sf}_X(x) = 1 - \text{cdf}_X(x).


    The following function from `D05_Negbinomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial/dreal_dist_negbinomial_sf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).sf(x)))
            fpm:  0.868350079338309
            mpm:  0.868350079338309481240312073908815993767523683322705182768683490048077586673918538249156627
            dpm:  0.868350079338309481240312073908815993767523683322705182768683490048077586673918538249156627
            gpm:  0.86835007933830948124031207390881599376752368332270518276868349004807758667391853824915662699
            apm: [0.86835007933830948124031207390881599376752368332270518276868349004807758667391853824915663 +/- 5.27e-90]
          sreal:  0.8683501
          dreal:  0.868350079338309
          ereal:  0.86835007933830948119
          qreal:  0.868350079338309481240312073908816
          oreal:  0.86835007933830948124031207390881599376752368332270518276868349004807758
          mreal:  0.868350079338309481240312073908815993767523683322705182768683490048077589205694051228249299




|newpage|

.. method:: dist_negbinomial.hf(x)

    Returns `\text{hazard}(x)`, the value of the hazard function (:ref:`Hf <Dist_Hf>`) of the negative binomial distribution. 


    The following function from `D05_Negbinomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial/dreal_dist_negbinomial_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).hf(x)))
            fpm:  0.124276112661646
            mpm:  0.124276112661645568826957981173535588870838213653314600837869575578283398212120345554905436
            dpm:  0.124276112661645568826957981173535588870838213653314600837869575578283398212120345554905435
            gpm:  0.12427611266164556882695798117353558887083821365331460083786957557828339821212034555490543561
            apm: [0.12427611266164556882695798117353558887083821365331460083786957557828339821212034555490544 +/- 6.20e-90]
          sreal:  0.1242761
          dreal:  0.124276112661646
          ereal:  0.12427611266164556889
          qreal:  0.124276112661645568826957981173536
          oreal:  0.12427611266164556882695798117353558887083821365331460083786957557828341
          mreal:  0.124276112661645568826957981173535588870838213653314600837869575578283397849778904733315235



|newpage|

.. method:: dist_negbinomial.chf(x)

    Returns `\text{chf}(x)`, the value of the cumulative hazard function (:ref:`Chf <Dist_Chf>`) of the negative binomial distribution. 


    The following function from `D05_Negbinomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial/dreal_dist_negbinomial_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).chf(x)))
            fpm:  0.141160328422277
            mpm:  0.141160328422276984577217732484387507872885496006683900520676482931057605524247536787883751
            dpm:  0.141160328422276984577217732484387507872885496006683900520676482931057605524247536787883750
            gpm:  0.14116032842227698457721773248438750787288549600668390052067648293105760552424753678788375148
            apm: [0.14116032842227698457721773248438750787288549600668390052067648293105760552424753678788375 +/- 4.28e-90]
          sreal:  0.1411603
          dreal:  0.141160328422277
          ereal:  0.14116032842227698464
          qreal:  0.141160328422276984577217732484388
          oreal:  0.14116032842227698457721773248438750787288549600668390052067648293105761
          mreal:  0.141160328422276984577217732484387507872885496006683900520676482931057602608631389313896955









|newpage|

.. method:: dist_negbinomial.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an negative binomial distribution:

    .. math:: \text{qtf}_X(q) =  a-b \: \text{ln}\left((1-y)/y\right).


    The following function from `D05_Negbinomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial/dreal_dist_negbinomial_qtf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).qtf(q)))
            fpm:  6
            mpm:  6.0
            dpm:  6
            gpm:  6.0
            apm:  6.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  6
          dreal:  6
          ereal:  6
          qreal:  6
          oreal:  6
          mreal:  6




|newpage|

.. method:: dist_negbinomial.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an negative binomial distribution:

    .. math:: \text{isf}_X(q) = \text{qtf}_X(1-q) = \text{cdf}^{-1}_X(1-q).


    The following function from `D05_Negbinomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial/dreal_dist_negbinomial_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).isf(q)))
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

.. method:: dist_negbinomial.mode()

    Returns the :ref:`mode <Dist_Mode>` of the negative binomial distribution, which is `0` if `(p < 0.5)` else `1`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).mode()))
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




|cr|

.. method:: dist_negbinomial.median()

    Returns the :ref:`median <Dist_Median>`  of the negative binomial distribution. Calculated as `\displaystyle tbd`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).median()))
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



|cr|

.. method:: dist_negbinomial.mean()

    Returns the  :ref:`mean <Dist_Mean>` (expected value) of the negative binomial distribution, which is `p`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; gui.setdps(90)
        >>> ffor ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).mean()))
            fpm:  3.33333333333333
            mpm:  3.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm:  3.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm:  3.3333333333333333333333333333333333333333333333333333333333333333333333333333333333333333332
            apm: [3.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 3.67e-90]
          sreal:  3.333333
          dreal:  3.33333333333333
          ereal:  3.3333333333333333333
          qreal:  3.33333333333333333333333333333333
          oreal:  3.3333333333333333333333333333333333333333333333333333333333333333333333
          mreal:  3.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333



|cr|

.. method:: dist_negbinomial.variance()

    Returns the :ref:`variance <Dist_Variance>` of the negative binomial distribution. Calculated as `\displaystyle p (1-p)`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).variance()))
            fpm:  4.44444444444444
            mpm:  4.44444444444444444444444444444444444444444444444444444444444444444444444444444444444444444
            dpm:  4.44444444444444444444444444444444444444444444444444444444444444444444444444444444444444444
            gpm:  4.4444444444444444444444444444444444444444444444444444444444444444444444444444444444444444442
            apm: [4.44444444444444444444444444444444444444444444444444444444444444444444444444444444444444444 +/- 5.21e-90]
          sreal:  4.444445
          dreal:  4.44444444444444
          ereal:  4.4444444444444444445
          qreal:  4.44444444444444444444444444444444
          oreal:  4.4444444444444444444444444444444444444444444444444444444444444444444444
          mreal:  4.44444444444444444444444444444444444444444444444444444444444444444444444444444444444444445




|cr|

.. method:: dist_negbinomial.stdev()

    Returns the :ref:`standard deviation <Dist_Stdev>` of the negative binomial distribution. Calculated as `\displaystyle \sqrt{p (1-p)}`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).stdev()))
            fpm:  2.10818510677892
            mpm:  2.10818510677891955466592902962181235581303675955014455123833656852839629242615881422949874
            dpm:  2.10818510677891955466592902962181235581303675955014455123833656852839629242615881422949874
            gpm:  2.1081851067789195546659290296218123558130367595501445512383365685283962924261588142294987389
            apm: [2.10818510677891955466592902962181235581303675955014455123833656852839629242615881422949874 +/- 1.86e-90]
          sreal:  2.108185
          dreal:  2.10818510677892
          ereal:  2.1081851067789195546
          qreal:  2.10818510677891955466592902962181
          oreal:  2.1081851067789195546659290296218123558130367595501445512383365685283963
          mreal:  2.10818510677891955466592902962181235581303675955014455123833656852839629242615881422949874




|cr|

.. method:: dist_negbinomial.skewness()

    Returns the :ref:`skewness <Dist_Skewness>` of the negative binomial distribution. Calculated as `\displaystyle (1-2p)/\sqrt{p(1-p)}`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).skewness()))
            fpm:  0.790569415042095
            mpm:  0.790569415042094832999723386108179633429888784831304206714376213198148609659809555336062027
            dpm:  0.790569415042094832999723386108179633429888784831304206714376213198148609659809555336062028
            gpm:  0.79056941504209483299972338610817963342988878483130420671437621319814860965980955533606202714
            apm: [0.79056941504209483299972338610817963342988878483130420671437621319814860965980955533606203 +/- 3.96e-90]
          sreal:  0.7905694
          dreal:  0.790569415042095
          ereal:  0.79056941504209483299
          qreal:  0.79056941504209483299972338610818
          oreal:  0.79056941504209483299972338610817963342988878483130420671437621319814861
          mreal:  0.790569415042094832999723386108179633429888784831304206714376213198148609659809555336062027




|cr|

.. method:: dist_negbinomial.kurtosis()

    Returns the 'proper' :ref:`kurtosis <Dist_Kurtosis>` (normalized fourth moment) of the negative binomial distribution. Calculated as `\displaystyle 3+(1-6p(1-p))/(p(1-p))`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).kurtosis()))
            fpm:  3.825
            mpm:  3.825
            dpm:  3.82500000000000000000000000000000000000000000000000000000000000000000000000000000000000000
            gpm:  3.8249999999999999999999999999999999999999999999999999999999999999999999999999999999999999994
            apm: [3.82500000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 6.67e-90]
          sreal:  3.825
          dreal:  3.825
          ereal:  3.8249999999999999998
          qreal:  3.825
          oreal:  3.825
          mreal:  3.825




|cr|

.. method:: dist_negbinomial.kurtosis_excess()

    Returns the :ref:`kurtosis excess <Dist_KurtosisExcess>` of the negative binomial distribution. Calculated as `\displaystyle (1-6p(1-p))/(p(1-p))`.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).kurtosis_excess()))
            fpm:  0.825
            mpm:  0.824999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
            dpm:  0.824999999999999999999999999999999999999999999999999999999999999999999999999999999999999996
            gpm:  0.82499999999999999999999999999999999999999999999999999999999999999999999999999999999999999929
            apm: [0.82500000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 5.81e-90]
          sreal:  0.825
          dreal:  0.825
          ereal:  0.82499999999999999999
          qreal:  0.825
          oreal:  0.825
          mreal:  0.825




|cr|

.. method:: dist_negbinomial.support_lower_endpoint()

    Returns the :ref:`support <Dist_Support_Lower_Endpoint>` of the negative binomial distribution as a tuple (left, right).

    .. math:: \text{SupportLowerEndpoint}_X = 0



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).support_lower_endpoint()))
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

.. method:: dist_negbinomial.support_upper_endpoint()

    Returns the :ref:`support <Dist_Support_Upper_Endpoint>` of the negative binomial distribution as a tuple (left, right).

    .. math:: \text{SupportUpperEndpoint}_X = \text{ctx.maxvalue()}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).support_upper_endpoint()))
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

.. method:: dist_negbinomial.range_lower_endpoint()

    Returns the valid :ref:`range <Dist_Range_Lower_Endpoint>` of the negative binomial distribution as a tuple (left, right).

    .. math:: \text{RangeLowerEndpoint}_X = 0


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).range_lower_endpoint()))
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

.. method:: dist_negbinomial.range_upper_endpoint()

    Returns the valid :ref:`range <Dist_Range_Upper_Endpoint>` of the negative binomial distribution as a tuple (left, right).

    .. math:: \text{RangeUpperEndpoint}_X =  +\infty


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).range_upper_endpoint()))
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

.. method:: dist_negbinomial.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an negative binomial distribution:

    .. math::  C_X(t) = \left(\frac{1}{P} - \frac{1-P}{P} e^{it} \right)^{-n}.

    The following function from `D05_Negbinomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', n = [120], tlim = [-0.25, 0.25])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial/fpm_dist_negbinomial_c_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; t = 0.9; gui.setdps(40)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_negbinomial(r, p).c_x(t)))
            fpm:  (-0.152516614013537, 0.178312023214128)
            mpm:  (-0.1525166140135366813037635283183537139728, 0.178312023214127539744647840012305329367)
            dpm:  (-0.1525166140135366813037635283183537139732, 0.1783120232141275397446478400123053293675)
            gpm:  (-0.152516614013536681303763528318353713972765, 0.17831202321412753974464784001230532936703)
            apm: ([-0.152516614013536681303763528318353713973 +/- 5.46e-40], [0.178312023214127539744647840012305329367 +/- 3.06e-40])




|newpage|

.. method:: dist_negbinomial.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an negative binomial distribution:

    .. math:: M_X(t) =  \left(\frac{1}{P} - \frac{1-P}{P} e^{t} \right)^{-n}.

    .. math:: L_X(t) = \left(\frac{1}{P} - \frac{1-P}{P} e^{t} \right)^{-n}.

    The following function from `D05_Negbinomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', n = [3, 5, 7], tlim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial/fpm_dist_negbinomial_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p = 0.75; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).m_x(t)))
            fpm:  785.029937648606
            mpm:  785.029937648605130429943927023511026210316135024641336542774393241167501195953240695809688
            dpm:  785.02993764860513042994392702351102621031613502464133654277439324116750119595324069580972
            gpm:  785.02993764860513042994392702351102621031613502464133654277439324116750119595324069580968841
            apm: [785.0299376486051304299439270235110262103161350246413365427743932411675011959532406958097 +/- 1.97e-86]




|newpage|

.. method:: dist_negbinomial.k_x(t, k = 0)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an negative binomial distribution:

    .. math:: K_X(t) = -n \log \left(\frac{1}{P} - \frac{1-P}{P} e^t \right).


    `K_X(t)`, the cumulant generating function, and its `j^{\text{th}}` derivatives, `K_X^{(j)}(t), j = 1 \ldots k`, of a random variable `X`, following a negative binomial distribution, are defined as

    .. math:: K_X(t) = r \log \left(\frac{1-p}{1-p \cdot e^t} \right), \quad \text{for } t < -\log(p)


    .. math::  K_X^{(1)}(t) = \frac{p \cdot r \cdot e^x}{1-p \cdot e^x},

    .. math::  K_X^{(2)}(t) = \frac{p \cdot r \cdot e^x}{(1-p \cdot e^x)^2},

    .. math::  K_X^{(3)}(t) = \frac{p \cdot r \cdot e^x (p \cdot e^x +1)}{(1-p \cdot e^x)^3},


    and for `j \ge 4` the derivatives are calculated by numerically differentiating `K_X^{(3)}(t)`.


    The following function from `D05_Negbinomial.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', n = [3, 5, 7], klim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C10_ElementaryDiscrete/D05_Negbinomial/fpm_dist_negbinomial_k_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> r = 10; p=0.75; t = -0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_negbinomial(r, p).k_x(t)))
            fpm:  -1.80494984141851
            mpm:  -1.8049498414185084821455987511233977807410223438170278287091005842757085341583956990793093
            dpm:  -1.80494984141850848214559875112339778074102234381702782870910058427570853415839569907930930
            gpm:  -1.804949841418508482145598751123397780741022343817027828709100584275708534158395699079309302
            apm: [-1.80494984141850848214559875112339778074102234381702782870910058427570853415839569907930930 +/- 5.27e-90]









|newpage|

.. method:: dist_negbinomial.moments(k)

    Returns the first `j` raw moments, `\mu'_j, j = 1 \ldots k`, of a random variable `X`, 
    following an negative binomial distribution. The raw moments are calculated from the central moments `\mu_j, j = 1 \ldots k`, which are calculated recursively from the first two moments `\mu_1` and `\mu_2` (see Rinne, page 263):

    .. math::  \mu^{}_X(j) = \mu_2 \sum_{i=0}^{j-2} \binom{j-1}{i} \mu_i + \frac{1-p}{p} \sum_{i=0}^{j-2}  \binom{j-1}{i} \mu_{i+1},  \quad  j>2; \quad \mu_1 = r \frac{1-p}{p},  \quad  \mu_2 = \frac{\mu_1}{p}.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_negbinomial(r, p).moments(k)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 3.3333333333333335
            mpm, mu[1]: 3.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm, mu[1]: 3.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm, mu[1]: 3.3333333333333333333333333333333333333333333333333333333333333333333333333333333333333333332
            apm, mu[1]: [3.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 3.67e-90]

            fpm, mu[2]: 15.555555555555557
            mpm, mu[2]: 15.5555555555555555555555555555555555555555555555555555555555555555555555555555555555555556
            dpm, mu[2]: 15.5555555555555555555555555555555555555555555555555555555555555555555555555555555555555555
            gpm, mu[2]: 15.555555555555555555555555555555555555555555555555555555555555555555555555555555555555555554
            apm, mu[2]: [15.5555555555555555555555555555555555555555555555555555555555555555555555555555555555555556 +/- 5.25e-89]

            fpm, mu[3]: 88.8888888888889
            mpm, mu[3]: 88.8888888888888888888888888888888888888888888888888888888888888888888888888888888888888889
            dpm, mu[3]: 88.8888888888888888888888888888888888888888888888888888888888888888888888888888888888888886
            gpm, mu[3]: 88.888888888888888888888888888888888888888888888888888888888888888888888888888888888888888877
            apm, mu[3]: [88.888888888888888888888888888888888888888888888888888888888888888888888888888888888888889 +/- 2.27e-88]

            fpm, mu[4]: 594.0740740740741
            mpm, mu[4]: 594.074074074074074074074074074074074074074074074074074074074074074074074074074074074074074
            dpm, mu[4]: 594.074074074074074074074074074074074074074074074074074074074074074074074074074074074074072
            gpm, mu[4]: 594.07407407407407407407407407407407407407407407407407407407407407407407407407407407407407405
            apm, mu[4]: [594.07407407407407407407407407407407407407407407407407407407407407407407407407407407407407 +/- 4.50e-87]




|newpage|

.. method:: dist_negbinomial.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, 
    following an negative binomial distribution. The cumulants are calculated from the central moments `\mu_j, j = 1 \ldots k`, which are calculated recursively from the first two moments `\mu_1` and `\mu_2` (see Rinne, page 263):

    .. math::  \mu^{}_X(j) = \mu_2 \sum_{i=0}^{j-2} \binom{j-1}{i} \mu_i + \frac{1-p}{p} \sum_{i=0}^{j-2}  \binom{j-1}{i} \mu_{i+1},  \quad  j>2; \quad \mu_1 = r \frac{1-p}{p},  \quad  \mu_2 = \frac{\mu_1}{p}.

     
    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_negbinomial(r, p).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 3.3333333333333335
            mpm, kappa[1]: 3.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm, kappa[1]: 3.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm, kappa[1]: 3.3333333333333333333333333333333333333333333333333333333333333333333333333333333333333333332
            apm, kappa[1]: [3.33333333333333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 3.67e-90]

            fpm, kappa[2]: 4.444444444444445
            mpm, kappa[2]: 4.44444444444444444444444444444444444444444444444444444444444444444444444444444444444444444
            dpm, kappa[2]: 4.44444444444444444444444444444444444444444444444444444444444444444444444444444444444444444
            gpm, kappa[2]: 4.4444444444444444444444444444444444444444444444444444444444444444444444444444444444444444442
            apm, kappa[2]: [4.44444444444444444444444444444444444444444444444444444444444444444444444444444444444444444 +/- 5.21e-90]

            fpm, kappa[3]: 7.407407407407407
            mpm, kappa[3]: 7.40740740740740740740740740740740740740740740740740740740740740740740740740740740740740741
            dpm, kappa[3]: 7.40740740740740740740740740740740740740740740740740740740740740740740740740740740740740740
            gpm, kappa[3]: 7.407407407407407407407407407407407407407407407407407407407407407407407407407407407407407407
            apm, kappa[3]: [7.40740740740740740740740740740740740740740740740740740740740740740740740740740740740740741 +/- 7.60e-90]

            fpm, kappa[4]: 16.29629629629629
            mpm, kappa[4]: 16.2962962962962962962962962962962962962962962962962962962962962962962962962962962962962963
            dpm, kappa[4]: 16.2962962962962962962962962962962962962962962962962962962962962962962962962962962962962962
            gpm, kappa[4]: 16.296296296296296296296296296296296296296296296296296296296296296296296296296296296296296282
            apm, kappa[4]: [16.296296296296296296296296296296296296296296296296296296296296296296296296296296296296296 +/- 3.88e-88]









**Approximations**



.. method:: ctx.negbinom_ecf(k, r, p, results='cdf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Edgeworth approximation to the pdf, cdf and sf



.. method:: ctx.negbinom_ecf_inv(q, r, p, results='qtf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Cornish-Fisher approximation to the qtf and isf.



.. method:: ctx.negbinom_spa(k, r, p, results='c')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Luggannini-Rice saddlepoint approximation of the pdf, cdf and sf.


    The saddlepoint is given by:

    .. math:: \hat{s}(x)= \log \left( \frac{k (1-P)}{(n-k) P} \right).





.. method:: ctx.negbinom_spa_inv(q, r, p, results='qtf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the inverse Jensen saddlepoint approximation of the qtf and isf.





