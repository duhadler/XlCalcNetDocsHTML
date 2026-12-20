

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_student_t: 

Boost: Student `t` (Pearson Type VII) distribution 
===============================================================================


The Student `t` distribution is a continuous probability distribution with `n > 0` degrees of freedom and the support interval `(-\infty, +\infty)`.

See also Wikipedia :cite:p:`WikipediaDis07`, MathWorld :cite:p:`WolframDis07`, BoostMath :cite:p:`BoostDis07`, :cite:t:`Broda2007`, :cite:t:`Witkovsky2001`, :cite:t:`CharfunDis07`, R (Statistical System) :cite:p:`RDis07`, :cite:t:`Ehrhardt2018` (3.9.29).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT.cs>`__. 





|cr|

.. _Ctx_StudentTPdf:

.. method:: math53.student_t_pdf(n, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Student t distribution:

    .. math:: \text{pdf}(x) = \frac{\Gamma((n+1)/2)}{\sqrt{n\pi}\Gamma(n/2)} \left(\frac{n}{n+t^2}\right)^{(n+1)/2}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 12; x = 0.6
        >>> print('math53:', math53.student_t_pdf(n, x))
        >>> print(' dreal:', dreal.dist_student_t(n).pdf(x))
        >>> print('   fpm:', fpm.dist_student_t(n).pdf(x))
            math53: 0.32242647110547695
             dreal: 0.32242647110547723
               fpm: 0.322426471105477



|cr|

.. _Ctx_StudentTCdf:

.. method:: math53.student_t_cdf(n, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Student t distribution:

    .. math:: 
        \text{cdf}(x) =\begin{cases}
        1-p, & x > 0,\\
        p & x \le 0.
        \end{cases},   
        \quad \text{where }
        p =\begin{cases}
        \text{ibeta}(n/2, 1/2, n/(n+x^2))/2, & n < 2x^2,\\
        \text{ibetac}(1/2, n/2, x^2/(n+x^2))/2, & n \ge 2x^2.
        \end{cases}   

    Here `\text{ibeta}(\cdot)` denotes the real normalised incomplete beta function (:ref:`RealIBeta <rst_mpm_ibeta>`), and `\text{ibetac}(\cdot)` denotes the real normalised complementary incomplete beta function (:ref:`RealIBetac <rst_mpm_ibetac>`).


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 12; x = 0.6;
        >>> print('math53:', math53.student_t_cdf(n, x))
        >>> print(' dreal:', dreal.dist_student_t(n).cdf(x))
        >>> print('   fpm:', fpm.dist_student_t(n).cdf(x))
            math53: 0.7201668849771004
             dreal: 0.7201668849771001
               fpm: 0.7201668849771002



|cr|

.. _Ctx_StudentTQtf:

.. method:: math53.student_t_qtf(n, q)

    where ``Ctx`` is ``Math53`` or ``CtxBoost``.

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Student t distribution:

    .. math:: \text{qtf}(q) = t_{\nu, \alpha} =  \text{sign}(q-0.5) \sqrt{n (1-x)/x}, \quad \text{where } x = \mathrm{ibeta\_inv}\left(\tfrac{1}{2} n, \tfrac{1}{2}, 2 \cdot \text{min}(q, 1-q)\right).

    Here `\mathrm{ibeta\_inv}(\cdot)` denotes the inverse of the real normalised incomplete beta function (:ref:`RealIBetaInv <rst_mpm_real_ibeta_inv>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 12; q = 0.9;
        >>> print('math53:', math53.student_t_qtf(n, q))
        >>> print(' dreal:', dreal.dist_student_t(n).qtf(q))
        >>> print('   fpm:', fpm.dist_student_t(n).qtf(q))
            math53: 1.3562173340232047
             dreal: 1.356217334023205
               fpm: 1.35621733402321




|cr|


    .. py:class:: ctx.dist_student_t(n)

    Returns an instance of the ``dist_student_t`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_student_t = mpm.dist_student_t(n=1.3) # create a Student t distribution with degrees of freedom 1.3
        >>> dist_student_t.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.25169762560060027')




|newpage|

.. method:: dist_student_t.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a central Student t distribution:

    .. math:: \text{pdf}_X(x) = \frac{\Gamma((n+1)/2)}{\sqrt{n\pi}\Gamma(n/2)} \left(\frac{n}{n+t^2}\right)^{(n+1)/2}.

    The following function from `D03_StudentT.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [1, 3, 100],  xlim = [-5, 5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT/dreal_dist_student_t_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).pdf(x)))
            fpm:  0.322426471105477
            mpm:  0.32242647110547720255959131276215496702172244896527263131591036893360623994429769
            dpm:  0.32242647110547720255959131276215496702172244896527263131591036893360623994429769
            gpm:  0.3224264711054772025595913127621549670217224489652726313159103689336062399442976925
            apm: [0.3224264711054772025595913127621549670217224489652726313159103689336062399442977 +/- 2.07e-80]
          sreal:  0.3224265
          dreal:  0.322426471105477
          ereal:  0.32242647110547720246
          qreal:  0.322426471105477202559591312762155
          oreal:  0.32242647110547720255959131276215496702172244896527263131591036893360626
          mreal:  0.32242647110547720255959131276215496702172244896527263131591036893360623994429769



|newpage|


.. method:: dist_student_t.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a central Student t distribution:

    .. math:: 
        \text{cdf}_X(x) =\begin{cases}
        1-p, & x > 0,\\
        p & x \le 0.
        \end{cases},   
        \quad \text{where }
        p =\begin{cases}
        \text{ibeta}(n/2, 1/2, n/(n+x^2))/2, & n < 2x^2,\\
        \text{ibetac}(1/2, n/2, x^2/(n+x^2))/2, & n \ge 2x^2.
        \end{cases}   


    Here `\text{ibeta}(\cdot)` denotes the real normalised incomplete beta function, and `\text{ibetac}(\cdot)` denotes the real normalised complementary incomplete beta function.


    The following function from `D03_StudentT.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [1, 3, 100],  xlim = [-5, 5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT/dreal_dist_student_t_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> n = 12; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).cdf(x)))
            fpm:  0.7201668849771
            mpm:  0.72016688497710028381598460398145118691414333158584242512720264881891050573868093
            dpm:  0.72016688497710028381598460398145118691414333158584242512720264881891050573868093
            gpm:  0.72016688497710028381598460398145118691414333158584242512720264881891050573868093
            apm: [0.72016688497710028381598460398145118691414333158584242512720264881891050573868093 +/- 4.53e-81]
          sreal:  0.7201669
          dreal:  0.7201668849771
          ereal:  0.7201668849771002838
          qreal:  0.720166884977100283815984603981451
          oreal:  0.72016688497710028381598460398145118691414333158584242512720264881891052
          mreal:  0.72016688497710028381598460398145118691414333158584242512720264881891050573868092




|newpage|

.. method:: dist_student_t.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a central Student t distribution:


    .. math:: \text{sf}_X(x)  = \text{cdf}_X(-x)


    The following function from `D03_StudentT.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT.py>`__ produces a plot of the survival function:

    .. code-block:: python


        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [1, 3, 100],  xlim = [-5, 5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT/dreal_dist_student_t_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> n = 12; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).sf(x)))
            fpm:  0.2798331150229
            mpm:  0.27983311502289971618401539601854881308585666841415757487279735118108949426131907
            dpm:  0.27983311502289971618401539601854881308585666841415757487279735118108949426131907
            gpm:  0.27983311502289971618401539601854881308585666841415757487279735118108949426131907
            apm: [0.27983311502289971618401539601854881308585666841415757487279735118108949426131907 +/- 4.53e-81]
          sreal:  0.2798331
          dreal:  0.2798331150229
          ereal:  0.27983311502289971622
          qreal:  0.279833115022899716184015396018549
          oreal:  0.27983311502289971618401539601854881308585666841415757487279735118108948
          mreal:  0.27983311502289971618401539601854881308585666841415757487279735118108949426131908





|newpage|

.. method:: dist_student_t.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following a central Student t distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D03_StudentT.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [1, 3, 100],  xlim = [-5, 5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT/dreal_dist_student_t_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 12; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).hf(x)))
            fpm:  1.15220984864172
            mpm:  1.1522098486417232072096560622289674598511592352460655475406046919898150688040653
            dpm:  1.1522098486417232072096560622289674598511592352460655475406046919898150688040653
            gpm:  1.152209848641723207209656062228967459851159235246065547540604691989815068804065272
            apm: [1.152209848641723207209656062228967459851159235246065547540604691989815068804065 +/- 3.48e-79]
          sreal:  1.15221
          dreal:  1.15220984864172
          ereal:  1.1522098486417232067
          qreal:  1.15220984864172320720965606222897
          oreal:  1.1522098486417232072096560622289674598511592352460655475406046919898152
          mreal:  1.1522098486417232072096560622289674598511592352460655475406046919898150688040652




|newpage|

.. method:: dist_student_t.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a central Student t distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D03_StudentT.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [1, 3, 100],  xlim = [-5, 5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT/dreal_dist_student_t_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> n = 12; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).chf(x)))
            fpm:  1.27356187127745
            mpm:  1.2735618712774473283865903766350668141476680912753028586688064480012176129395075
            dpm:  1.2735618712774473283865903766350668141476680912753028586688064480012176129395075
            gpm:  1.273561871277447328386590376635066814147668091275302858668806448001217612939507461
            apm: [1.2735618712774473283865903766350668141476680912753028586688064480012176129395075 +/- 6.10e-80]
          sreal:  1.273562
          dreal:  1.27356187127745
          ereal:  1.2735618712774473283
          qreal:  1.27356187127744732838659037663507
          oreal:  1.2735618712774473283865903766350668141476680912753028586688064480012177
          mreal:  1.2735618712774473283865903766350668141476680912753028586688064480012176129395074









|newpage|

.. method:: dist_student_t.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a central Student t distribution:


    .. math:: \text{qtf}_X(q) = \text{sign}(q-0.5) \sqrt{n (1-x)/x}, \quad \text{where } x = \mathrm{ibeta\_inv}\left(\tfrac{1}{2} n, \tfrac{1}{2}, 2 \cdot \text{min}(q, 1-q)\right).



    Here `\mathrm{ibeta\_inv}(\cdot)` denotes the inverse of the real normalised incomplete beta function.


    The following function from `D03_StudentT.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT.py>`__ produces a plot of the quantile function:


    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [1, 3, 100], xlim = [-5, 5], ylim = [-5, 5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT/dreal_dist_student_t_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).qtf(q)))
            fpm:  1.35621733402321
            mpm:  1.356217334023205433796215688008858653117944795693485934083655082493829021703537
            dpm:  1.3562173340232054337962156880088586531179447956934859340836550824938290217035370
            gpm:  1.356217334023205433796215688008858653117944795693485934083655082493829021703537026
            apm: [1.3562173340232054337962156880088586531179447956934859340836550824938290217035370 +/- 3.48e-80]
          sreal:  1.356217
          dreal:  1.35621733402321
          ereal:  1.3562173340232054337
          qreal:  1.35621733402320543379621568800886
          oreal:  1.3562173340232054337962156880088586531179447956934859340836550824761486
          mreal:  1.3562173340232054337962156880088586531179447956934859340836550824761486421742743





|newpage|

.. method:: dist_student_t.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a central Student t distribution:

    .. math:: \text{isf}_X(q) = -\text{qtf}_X(q).


    The following function from `D03_StudentT.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [1, 3, 100],  xlim = [-5, 5], ylim = [-5, 5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT/dreal_dist_student_t_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).isf(q)))
            fpm:  -1.35621733402321
            mpm:  -1.356217334023205433796215688008858653117944795693485934083655082493829021703537
            dpm:  -1.3562173340232054337962156880088586531179447956934859340836550824938290217035370
            gpm:  -1.356217334023205433796215688008858653117944795693485934083655082493829021703537026
            apm: [-1.3562173340232054337962156880088586531179447956934859340836550824938290217035370 +/- 3.48e-80]
          sreal:  -1.356217
          dreal:  -1.35621733402321
          ereal:  -1.3562173340232054337
          qreal:  -1.35621733402320543379621568800886
          oreal:  -1.3562173340232054337962156880088586531179447956934859340836550824761486
          mreal:  -1.3562173340232054337962156880088586531179447956934859340836550824761486421742743







|newpage|

.. method:: dist_student_t.mode()

    Returns the mode of a random variable `X`, following an beta distribution. 

    .. math:: \text{mode}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).mode()))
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

.. method:: dist_student_t.median()

    Returns the median of a random variable `X`, following an beta distribution:

    .. math:: \text{median}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).median()))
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

.. method:: dist_student_t.mean()

    Returns the mean of a random variable `X`, following an beta distribution:

    .. math:: \text{mean}_X = 0, \quad \text{for } n > 1

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).mean()))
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

.. method:: dist_student_t.variance()

    Returns the variance of a random variable `X`, following an beta distribution:

    .. math:: \text{variance}_X = \frac{n}{n-2}, \quad \text{for } n > 2

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).variance()))
            fpm:  1.2
            mpm:  1.2
            dpm:  1.2000000000000000000000000000000000000000000000000000000000000000000000000000000
            gpm:  1.2
            apm: [1.2000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 9.31e-81]
          sreal:  1.2
          dreal:  1.2
          ereal:  1.2
          qreal:  1.2
          oreal:  1.2
          mreal:  1.2



|cr|

.. method:: dist_student_t.stdev()

    Returns the standard deviation of a random variable `X`, following an beta distribution:

    .. math:: \text{stdev}_X = \sqrt{\frac{n}{n-2}}, \quad \text{for } n > 2

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).stdev()))
            fpm:  1.09544511501033
            mpm:  1.0954451150103322269139395656016042679054893899959665084537888994649865542454455
            dpm:  1.0954451150103322269139395656016042679054893899959665084537888994649865542454455
            gpm:  1.095445115010332226913939565601604267905489389995966508453788899464986554245445468
            apm: [1.0954451150103322269139395656016042679054893899959665084537888994649865542454455 +/- 4.04e-80]
          sreal:  1.095445
          dreal:  1.09544511501033
          ereal:  1.0954451150103322269
          qreal:  1.0954451150103322269139395656016
          oreal:  1.0954451150103322269139395656016042679054893899959665084537888994649866
          mreal:  1.0954451150103322269139395656016042679054893899959665084537888994649865542454455



|cr|

.. method:: dist_student_t.skewness()

    Returns the skewness of a random variable `X`, following an beta distribution:

    .. math:: \text{skewness}_X = 0 \, \quad \text{for } n > 3

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).skewness()))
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

.. method:: dist_student_t.kurtosis()

    Returns the kurtosis of a random variable `X`, following an beta distribution:

    .. math:: \text{kurtosis}_X = 3 + \frac{6}{n-4}, \quad \text{for } n > 4

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).kurtosis()))
            fpm:  3.75
            mpm:  3.75
            dpm:  3.7499999999999999999999999999999999999999999999999999999999999999999999999999999
            gpm:  3.75
            apm: [3.750000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.10e-79]
          sreal:  3.75
          dreal:  3.75
          ereal:  3.75
          qreal:  3.75
          oreal:  3.75
          mreal:  3.75


|cr|

.. method:: dist_student_t.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an beta distribution:

    .. math:: \text{KurtosisExcess}_X =  \frac{6}{n-4}, \quad \text{for } n > 4

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).kurtosis_excess()))
            fpm:  0.75
            mpm:  0.75
            dpm:  0.74999999999999999999999999999999999999999999999999999999999999999999999999999986
            gpm:  0.75
            apm: [0.750000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.06e-79]
          sreal:  0.75
          dreal:  0.75
          ereal:  0.75
          qreal:  0.75
          oreal:  0.75
          mreal:  0.75


|cr|

.. method:: dist_student_t.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an beta distribution:

    .. math:: \text{SupportLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).support_lower_endpoint()))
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

.. method:: dist_student_t.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an beta distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).support_upper_endpoint()))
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


|cr|

.. method:: dist_student_t.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an beta distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).range_lower_endpoint()))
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

.. method:: dist_student_t.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an beta distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_student_t(n).range_upper_endpoint()))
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

.. method:: dist_student_t.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a central Student t distribution:

    .. math:: C_X(t) = \frac{K_{n/2}(\sqrt{n}|t|)^{n/2}}{\Gamma(n/2) 2^{n/2-1}},

    where `K_n(\cdot)` denotes the modified Bessel function of the second kind.


    The following function from `D03_StudentT.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', n = [2.0], tlim = [-4, 4])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C08_IncompleteBeta/D03_StudentT/fpm_dist_student_t_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> n = 12; t = 0.9; gui.setdps(35)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_student_t(n).c_x(t)))
            fpm:  0.630546623572707
            mpm:  0.63054662357273583076154821341719093
            dpm:  0.63054662357273583076154821341719094
            gpm:  0.63054662357273583076154821341719094007
            apm: [0.6305466235727358307615482134171909 +/- 8.08e-35]





|newpage|

.. method:: dist_student_t.m_x(t)

    Returns ``NaN``, since the moment generating function does not exist.




|cr|

.. method:: dist_student_t.k_x(t)

    Returns ``NaN``, since the cumulant generating function does not exist.





|cr|

.. method:: dist_student_t.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following a central Student t distribution. The rth moment only exists for `n > 2r`.

    .. math:: \mu'_X(r) = n^{r/2} \frac{ \Gamma\left(\tfrac{1}{2}(n-r)\right)  \Gamma\left(\tfrac{1}{2}(r+1)\right) }{ \sqrt{\pi} \Gamma\left(\tfrac{1}{2}n\right) }.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_student_t(n).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 0.0
            mpm, mu[1]: 0.0
            dpm, mu[1]: 0
            gpm, mu[1]: 0.0
            apm, mu[1]: 0

            fpm, mu[2]: 1.200000000000000025183828657279273694565928423067368737605325446392906
            mpm, mu[2]: 1.2
            dpm, mu[2]: 1.200000000000000000000000000000000000000000000000000000000000000000000
            gpm, mu[2]: 1.200000000000000000000000000000000000000000000000000000000000000000000007
            apm, mu[2]: [1.200000000000000000000000000000000000000000000000000000000000000000000 +/- 5.78e-71]

            fpm, mu[3]: 0.0
            mpm, mu[3]: 0.0
            dpm, mu[3]: 0
            gpm, mu[3]: 0.0
            apm, mu[3]: 0

            fpm, mu[4]: 5.400000000000000647834975866255892127208459943251745657657540649489391
            mpm, mu[4]: 5.4
            dpm, mu[4]: 5.399999999999999999999999999999999999999999999999999999999999999999999
            gpm, mu[4]: 5.399999999999999999999999999999999999999999999999999999999999999999999942
            apm, mu[4]: [5.400000000000000000000000000000000000000000000000000000000000000000000 +/- 3.66e-70]



|newpage|

.. method:: dist_student_t.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following a central Student t distribution. The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_student_t(n).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 0.0
            mpm, kappa[1]: 0.0
            dpm, kappa[1]: 0
            gpm, kappa[1]: 0.0
            apm, kappa[1]: 0

            fpm, kappa[2]: 1.200000000000000025183828657279273694565928423067368737605325446392906
            mpm, kappa[2]: 1.2
            dpm, kappa[2]: 1.200000000000000000000000000000000000000000000000000000000000000000000
            gpm, kappa[2]: 1.200000000000000000000000000000000000000000000000000000000000000000000007
            apm, kappa[2]: [1.200000000000000000000000000000000000000000000000000000000000000000000 +/- 5.78e-71]

            fpm, kappa[3]: 0.0
            mpm, kappa[3]: 0.0
            dpm, kappa[3]: 0E-69
            gpm, kappa[3]: 0.0
            apm, kappa[3]: 0

            fpm, kappa[4]: 1.080000000000000466511409533845119623658097779564334565531055666102036
            mpm, kappa[4]: 1.08
            dpm, kappa[4]: 1.079999999999999999999999999999999999999999999999999999999999999999999
            gpm, kappa[4]: 1.079999999999999999999999999999999999999999999999999999999999999999999901
            apm, kappa[4]: [1.080000000000000000000000000000000000000000000000000000000000000000000 +/- 8.08e-70]




