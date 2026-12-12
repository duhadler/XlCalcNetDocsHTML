

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_triangular: 

Triangular Distribution 
-------------------------------------------------------------------------------


The triangular distribution is a continuous probability distribution  with finite `a<b`, mode `c, a \le c \le b`, and the support interval `[a, b]`.

See also Wikipedia :cite:p:`WikipediaDis23`, MathWorld :cite:p:`WolframDis23`, BoostMath :cite:p:`BoostDis23`, :cite:t:`CharfunDis23`, :cite:t:`Ehrhardt2018` (3.9.30).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular.cs>`__. 



|cr|

.. _Ctx_TriangularPdf:

.. method:: math53.triangular_pdf(lower, mode, upper, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the triangular distribution:

    .. math::  
            \text{pdf}(x) = \begin{cases}
            0  & x<a\\
            \frac{2(x-a)}{(b-a)(c-a)} & a \leq x < c\\
            \frac{2}{b-a} & x = c\\
            \frac{2(b-x)}{(b-a)(b-c)} & c < x \leq b\\
            0  & x>b
        \end{cases}


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; x = 0.6
        >>> print('math53:', math53.gumbel_pdf(a, c, b, x))
        >>> print(' dreal:', dreal.dist_triangular(a, c, b).pdf(x))
        >>> print('   fpm:', fpm.dist_triangular(a, c, b).pdf(x))
            math53: 0.18
             dreal: 0.18
               fpm: 0.18


|cr|

.. _Ctx_TriangularCdf:

.. method:: math53.triangular_cdf(lower, mode, upper, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the triangular distribution:

    .. math::  
        \text{cdf}(x) = \begin{cases}
            0  & x<a\\
            \frac{(x-a)^2}{(b-a)(c-a)} & a \leq x < c\\
            \frac{c-a}{b-a} & x = c\\
            1-\frac{(b-x)^2}{(b-a)(b-c)} & c < x \leq b\\
            1  & x>b
        \end{cases}

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; x = 0.6;
        >>> print('math53:', math53.gumbel_cdf(a, c, b, x))
        >>> print(' dreal:', dreal.dist_triangular(a, c, b).cdf(x))
        >>> print('   fpm:', fpm.dist_triangular(a, c, b).cdf(x))
            math53: 0.324
             dreal: 0.324
               fpm: 0.324



|cr|

.. _Ctx_TriangularQtf:

.. method:: math53.triangular_qtf(lower, mode, upper, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the triangular distribution:

    .. math::  
        \text{qtf}(q) = \begin{cases}
            a+\sqrt{(b-a)(c-a)y} & y<(c-a)/(b-a)\\
            c & y=(c-a)/(b-a) \\
            b-\sqrt{(b-a)(b-c)(1-y)} & y>(c-a)/(b-a)
        \end{cases}, 

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; q = 0.9;
        >>> print('math53:', math53.gumbel_qtf(a, c, b, q))
        >>> print(' dreal:', dreal.dist_triangular(a, c, b).qtf(q))
        >>> print('   fpm:', fpm.dist_triangular(a, c, b).qtf(q))
            math53: 3.450806661517033
             dreal: 3.450806661517033
               fpm: 3.45080666151703



|cr|


.. py:class:: ctx.dist_triangular(a, c, b)

    Returns an instance of the ``dist_triangular`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_triangular = mpm.dist_triangular(a=-3, c=2, b=5) # create a triangular distribution with a=-3, c=2, and b=5
        >>> dist_triangular.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.17999999999999999')




|newpage|

.. method:: dist_triangular.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a triangular distribution:

    .. math::  

        \text{pdf}_X(x) = \begin{cases}
            0  & x<a\\
            \frac{2(x-a)}{(b-a)(c-a)} & a \leq x < c\\
            \frac{2}{b-a} & x = c\\
            \frac{2(b-x)}{(b-a)(b-c)} & c < x \leq b\\
            0  & x>b
        \end{cases}


    The following function from `D11_Triangular.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [-2, 1.5, 3], c = [2, 3, 6], b = [8, 11, 14],  xlim = [-2.0, 14])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular/dreal_dist_triangular_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).pdf(x)))
            fpm:  0.18
            mpm:  0.18
            dpm:  0.18
            gpm:  0.1800000000000000000000000000000000000000000000000000000000000000000000000000000001
            apm: [0.18000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 4.33e-82]
          sreal:  0.18
          dreal:  0.18
          ereal:  0.17999999999999999999
          qreal:  0.18
          oreal:  0.18
          mreal:  0.18



|newpage|


.. method:: dist_triangular.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a triangular distribution:


    .. math::  

        \text{cdf}_X(x) = \begin{cases}
            0  & x<a\\
            \frac{(x-a)^2}{(b-a)(c-a)} & a \leq x < c\\
            \frac{c-a}{b-a} & x = c\\
            1-\frac{(b-x)^2}{(b-a)(b-c)} & c < x \leq b\\
            1  & x>b
        \end{cases}


    The following function from `D11_Triangular.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [-2, 1.5, 3], c = [2, 3, 6], b = [8, 11, 14],  xlim = [-2.0, 14])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular/dreal_dist_triangular_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).cdf(x)))
            fpm:  0.324
            mpm:  0.324
            dpm:  0.324
            gpm:  0.3240000000000000000000000000000000000000000000000000000000000000000000000000000003
            apm: [0.32400000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.10e-81]
          sreal:  0.324
          dreal:  0.324
          ereal:  0.32399999999999999997
          qreal:  0.324
          oreal:  0.324
          mreal:  0.324




|newpage|

.. method:: dist_triangular.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a triangular distribution:

    .. math:: \text{sf}_X(x) = 1 - \text{cdf}_X(x) = \int_{x}^{\infty} \text{pdf}_X(x) \mathrm{d} t.


    The following function from `D11_Triangular.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [-2, 1.5, 3], c = [2, 3, 6], b = [8, 11, 14],  xlim = [-2.0, 14])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular/dreal_dist_triangular_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).sf(x)))
            fpm:  0.676
            mpm:  0.676
            dpm:  0.676
            gpm:  0.6759999999999999999999999999999999999999999999999999999999999999999999999999999997
            apm: [0.67600000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.10e-81]
          sreal:  0.676
          dreal:  0.676
          ereal:  0.67600000000000000003
          qreal:  0.676
          oreal:  0.676
          mreal:  0.676



|newpage|

.. method:: dist_triangular.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following a triangular distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D11_Triangular.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [-2, 1.5, 3], c = [2, 3, 6], b = [8, 11, 14],  xlim = [-2.0, 14])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular/dreal_dist_triangular_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).hf(x)))
            fpm:  0.266272189349112
            mpm:  0.26627218934911242603550295857988165680473372781065088757396449704142011834319527
            dpm:  0.26627218934911242603550295857988165680473372781065088757396449704142011834319527
            gpm:  0.2662721893491124260355029585798816568047337278106508875739644970414201183431952665
            apm: [0.26627218934911242603550295857988165680473372781065088757396449704142011834319527 +/- 6.02e-81]
          sreal:  0.2662722
          dreal:  0.266272189349112
          ereal:  0.26627218934911242601
          qreal:  0.266272189349112426035502958579882
          oreal:  0.26627218934911242603550295857988165680473372781065088757396449704142012
          mreal:  0.26627218934911242603550295857988165680473372781065088757396449704142011834319527




|newpage|

.. method:: dist_triangular.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a triangular distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D11_Triangular.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [-2, 1.5, 3], c = [2, 3, 6], b = [8, 11, 14],  xlim = [-2.0, 14])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular/dreal_dist_triangular_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).chf(x)))
            fpm:  0.391562202939173
            mpm:  0.39156220293917296111253523800610227704176830764539418702053266258900125044384765
            dpm:  0.39156220293917296111253523800610227704176830764539418702053266258900125044384766
            gpm:  0.3915622029391729611125352380061022770417683076453941870205326625890012504438476516
            apm: [0.39156220293917296111253523800610227704176830764539418702053266258900125044384765 +/- 5.58e-81]
          sreal:  0.3915622
          dreal:  0.391562202939173
          ereal:  0.39156220293917296107
          qreal:  0.391562202939172961112535238006102
          oreal:  0.39156220293917296111253523800610227704176830764539418702053266258900124
          mreal:  0.39156220293917296111253523800610227704176830764539418702053266258900125044384764







|newpage|

.. method:: dist_triangular.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a triangular distribution:

    .. math::  

        \text{qtf}_X(q) = \begin{cases}
            a+\sqrt{(b-a)(c-a)y} & y<(c-a)/(b-a)\\
            c & y=(c-a)/(b-a) \\
            b-\sqrt{(b-a)(b-c)(1-y)} & y>(c-a)/(b-a)
        \end{cases}, 


    The following function from `D11_Triangular.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [-2, 1.5, 3], c = [2, 3, 6], b = [8, 11, 14], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular/dreal_dist_triangular_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).qtf(q)))
            fpm:  3.45080666151703
            mpm:  3.4508066615170332459282938400870401556668313178833636693649704935546067632252084
            dpm:  3.4508066615170332459282938400870401556668313178833636693649704935546067632252084
            gpm:  3.450806661517033245928293840087040155666831317883363669364970493554606763225208391
            apm: [3.4508066615170332459282938400870401556668313178833636693649704935546067632252084 +/- 3.62e-80]
          sreal:  3.450807
          dreal:  3.45080666151703
          ereal:  3.4508066615170332457
          qreal:  3.45080666151703324592829384008704
          oreal:  3.4508066615170332459282938400870401556668313178833636693649704935546068
          mreal:  3.4508066615170332459282938400870401556668313178833636693649704935546067632252084




|newpage|

.. method:: dist_triangular.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a triangular distribution:

    .. math:: \text{isf}_X(q) = \text{qtf}_X(1-q).


    The following function from `D11_Triangular.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [-2, 1.5, 3], c = [2, 3, 6], b = [8, 11, 14], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular/dreal_dist_triangular_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; q = 0.8; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).isf(q)))
            fpm:  -0.17157287525381
            mpm:  -0.17157287525380990239662255158060384286065624924610385364664052401853504307578592
            dpm:  -0.1715728752538099023966225515806038428606562492461038536466405240185350430757859
            gpm:  -0.1715728752538099023966225515806038428606562492461038536466405240185350430757859247
            apm: [-0.1715728752538099023966225515806038428606562492461038536466405240185350430757859 +/- 3.52e-80]
          sreal:  -0.1715729
          dreal:  -0.17157287525381
          ereal:  -0.17157287525380990247
          qreal:  -0.171572875253809902396622551580604
          oreal:  -0.17157287525380990239662255158060384286065624924610385364664052401853505
          mreal:  -0.1715728752538099023966225515806038428606562492461038536466405240185350430757859







|newpage|

.. method:: dist_triangular.mode()

    Returns the mode of a random variable `X`, following an triangular distribution. 

    .. math:: \text{mode}_X = c

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).mode()))
            fpm:  2
            mpm:  2.0
            dpm:  2
            gpm:  2.0
            apm:  2.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  2
          dreal:  2
          ereal:  2
          qreal:  2
          oreal:  2
          mreal:  2



|cr|

.. method:: dist_triangular.median()

    Returns the median of a random variable `X`, following an triangular distribution:

    .. math::  

        \text{median}_X = \begin{cases}
            a + \sqrt{ \tfrac{1}{2} (b-a)(c-a)} & c \ge \tfrac{1}{2} (a+b)\\
            b - \sqrt{ \tfrac{1}{2} (b-a)(b-c)} & c < \tfrac{1}{2} (a+b)
        \end{cases}, 


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).median()))
            fpm:  1.47213595499958
            mpm:  1.4721359549995793928183473374625524708812367192230514485417944908210418512756098
            dpm:  1.4721359549995793928183473374625524708812367192230514485417944908210418512756098
            gpm:  1.472135954999579392818347337462552470881236719223051448541794490821041851275609795
            apm: [1.4721359549995793928183473374625524708812367192230514485417944908210418512756098 +/- 1.38e-80]
          sreal:  1.472136
          dreal:  1.47213595499958
          ereal:  1.4721359549995793928
          qreal:  1.47213595499957939281834733746255
          oreal:  1.4721359549995793928183473374625524708812367192230514485417944908210418
          mreal:  1.4721359549995793928183473374625524708812367192230514485417944908210418512756098



|cr|

.. method:: dist_triangular.mean()

    Returns the mean of a random variable `X`, following an triangular distribution:

    .. math:: \text{mean}_X = \frac{a + b + c}{3}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).mean()))
            fpm:  1.33333333333333
            mpm:  1.3333333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm:  1.3333333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm:  1.333333333333333333333333333333333333333333333333333333333333333333333333333333333
            apm: [1.3333333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 3.48e-80]
          sreal:  1.333333
          dreal:  1.33333333333333
          ereal:  1.3333333333333333334
          qreal:  1.33333333333333333333333333333333
          oreal:  1.3333333333333333333333333333333333333333333333333333333333333333333333
          mreal:  1.3333333333333333333333333333333333333333333333333333333333333333333333333333333



|cr|

.. method:: dist_triangular.variance()

    Returns the variance of a random variable `X`, following an triangular distribution:

    .. math:: \text{variance}_X = \frac{a^2 + b^2 + c^2 - ab - ac - bc}{18}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).variance()))
            fpm:  2.72222222222222
            mpm:  2.7222222222222222222222222222222222222222222222222222222222222222222222222222222
            dpm:  2.7222222222222222222222222222222222222222222222222222222222222222222222222222222
            gpm:  2.722222222222222222222222222222222222222222222222222222222222222222222222222222223
            apm: [2.7222222222222222222222222222222222222222222222222222222222222222222222222222222 +/- 4.23e-80]
          sreal:  2.722222
          dreal:  2.72222222222222
          ereal:  2.7222222222222222222
          qreal:  2.72222222222222222222222222222222
          oreal:  2.7222222222222222222222222222222222222222222222222222222222222222222222
          mreal:  2.7222222222222222222222222222222222222222222222222222222222222222222222222222222



|cr|

.. method:: dist_triangular.stdev()

    Returns the standard deviation of a random variable `X`, following an triangular distribution:

    .. math:: \text{stdev}_X = \sqrt{\text{variance}_X}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).stdev()))
            fpm:  1.64991582276861
            mpm:  1.6499158227686108902686368449113144249979505212731060853727930276558545582057915
            dpm:  1.6499158227686108902686368449113144249979505212731060853727930276558545582057915
            gpm:  1.649915822768610890268636844911314424997950521273106085372793027655854558205791546
            apm: [1.6499158227686108902686368449113144249979505212731060853727930276558545582057915 +/- 5.27e-80]
          sreal:  1.649916
          dreal:  1.64991582276861
          ereal:  1.6499158227686108902
          qreal:  1.64991582276861089026863684491131
          oreal:  1.6499158227686108902686368449113144249979505212731060853727930276558546
          mreal:  1.6499158227686108902686368449113144249979505212731060853727930276558545582057915



|cr|

.. method:: dist_triangular.skewness()

    Returns the skewness of a random variable `X`, following an triangular distribution:

    .. math:: \text{skewness}_X = \frac{\sqrt{2}(a+b-2c)(2a-b-c)(a-2b+c)}{5(a^2+ b^2 + c^2 - ab - ac - bc)^{3/2}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).skewness()))
            fpm:  -0.235839696115863
            mpm:  -0.23583969611586308102465479599065518977896568883837151541022181053373148037327266
            dpm:  -0.23583969611586308102465479599065518977896568883837151541022181053373148037327260
            gpm:  -0.2358396961158630810246547959906551897789656888383715154102218105337314803732726593
            apm: [-0.2358396961158630810246547959906551897789656888383715154102218105337314803732727 +/- 8.47e-80]
          sreal:  -0.2358397
          dreal:  -0.235839696115863
          ereal:  -0.23583969611586308095
          qreal:  -0.235839696115863081024654795990655
          oreal:  -0.23583969611586308102465479599065518977896568883837151541022181053373148
          mreal:  -0.23583969611586308102465479599065518977896568883837151541022181053373148037327266


|cr|

.. method:: dist_triangular.kurtosis()

    Returns the kurtosis of a random variable `X`, following an triangular distribution:

    .. math:: \text{kurtosis}_X = \frac{12}{5}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).kurtosis()))
            fpm:  2.4
            mpm:  2.4
            dpm:  2.3999999999999999999999999999999999999999999999999999999999999999999999999999999
            gpm:  2.399999999999999999999999999999999999999999999999999999999999999999999999999999999
            apm: [2.400000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.58e-79]
          sreal:  2.4
          dreal:  2.4
          ereal:  2.4000000000000000001
          qreal:  2.4
          oreal:  2.4
          mreal:  2.4


|cr|

.. method:: dist_triangular.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an triangular distribution:

    .. math:: \text{KurtosisExcess}_X =  -\frac{3}{5}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).kurtosis_excess()))
            fpm:  -0.6
            mpm:  -0.6
            dpm:  -0.60000000000000000000000000000000000000000000000000000000000000000000000000000011
            gpm:  -0.5999999999999999999999999999999999999999999999999999999999999999999999999999999998
            apm: [-0.600000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.57e-79]
          sreal:  -0.6
          dreal:  -0.6
          ereal:  -0.60000000000000000002
          qreal:  -0.6
          oreal:  -0.6
          mreal:  -0.6


|cr|

.. method:: dist_triangular.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an triangular distribution:

    .. math:: \text{SupportLowerEndpoint}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).support_lower_endpoint()))
            fpm:  -3
            mpm:  -3.0
            dpm:  -3
            gpm:  -3.0
            apm:  -3.00000000000000000000000000000000000000000000000000000000000
          sreal:  -3
          dreal:  -3
          ereal:  -3
          qreal:  -3
          oreal:  -3
          mreal:  -3


|cr|

.. method:: dist_triangular.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an triangular distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  b

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).support_upper_endpoint()))
            fpm:  5
            mpm:  5.0
            dpm:  5
            gpm:  5.0
            apm:  5.00000000000000000000000000000000000000000000000000000000000
          sreal:  5
          dreal:  5
          ereal:  5
          qreal:  5
          oreal:  5
          mreal:  5


|cr|

.. method:: dist_triangular.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an triangular distribution:

    .. math:: \text{RangeLowerEndpoint}_X =  \text{ctx.lowestvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).range_lower_endpoint()))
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

.. method:: dist_triangular.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an triangular distribution:

    .. math:: \text{RangeUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).range_upper_endpoint()))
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










|newpage|

.. method:: dist_triangular.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a triangular distribution:

    .. math:: C_X(t) = -2 \frac{(b-c) e^{iat} - (b-a)e^{ict} + (c-a)e^{ibt}}{(b-a)(c-a)(b-c)t^2}.


    The following function from `D11_Triangular.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [-3], c = [2.0], b = [5.0], tlim = [-6, 6])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular/fpm_dist_triangular_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; t = 0.9; gui.setdps(35)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_triangular(a, c, b).c_x(t)))
            fpm:  (0.0400942112275799, 0.287254553005196)
            mpm:  (0.04009421122757994920404519583445466, 0.287254553005196225779276126765713)
            dpm:  (0.040094211227579949204045195834454662, 0.28725455300519622577927612676571299)
            gpm:  (0.040094211227579949204045195834454660265, 0.28725455300519622577927612676571299796)
            apm: ([0.04009421122757994920404519583445466 +/- 2.62e-36], [0.28725455300519622577927612676571300 +/- 4.74e-36])





|newpage|

.. method:: dist_triangular.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a triangular distribution:

    .. math:: M_X(t) =  2 \frac{(b-c) e^{at} - (b-a)e^{ct} + (c-a)e^{bt}}{(b-a)(c-a)(b-c)t^2}


    The following function from `D11_Triangular.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [-2, 1.5, 3], c = [2, 3, 6], b = [8, 11, 14], tlim = [-2, 0.24])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular/fpm_dist_triangular_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; t = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).m_x(t)))
            fpm:  8.2693434840643
            mpm:  8.2693434840642952340763116709098333042977232830363835996000098350432207376520758
            dpm:  8.2693434840642952340763116709098333042977232830363835996000098350432207376520759
            gpm:  8.269343484064295234076311670909833304297723283036383599600009835043220737652075835
            apm: [8.269343484064295234076311670909833304297723283036383599600009835043220737652076 +/- 4.62e-79]




|newpage|

.. method:: dist_triangular.k_x(t, k = 0)

    Returns `K_X(t)`, the cumulant generating functionof a random variable `X`, following a triangular distribution:

    .. math:: K_X(t) =  \log \left[  2 \frac{(b-c) e^{at} - (b-a)e^{ct} + (c-a)e^{bt}}{(b-a)(c-a)(b-c)t^2} \right].


    The following function from `D11_Triangular.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [-2, 1.5, 3], c = [2, 3, 6], b = [8, 11, 14], tlim = [-2, 1.24])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D11_Triangular/fpm_dist_triangular_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -3; c = 2; b = 5; t = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_triangular(a, c, b).k_x(t)))
            fpm:  8.2693434840643
            mpm:  8.2693434840642952340763116709098333042977232830363835996000098350432207376520758
            dpm:  8.2693434840642952340763116709098333042977232830363835996000098350432207376520759
            gpm:  8.269343484064295234076311670909833304297723283036383599600009835043220737652075835
            apm: [8.269343484064295234076311670909833304297723283036383599600009835043220737652076 +/- 4.62e-79]







|newpage|

.. method:: dist_triangular.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following a triangular distribution: 

    .. math:: \mu'_{n+1} = \sum_{i=0}^{k} \binom{k}{i}(b-a)^i a^{k-1} \frac{2(1-\theta^{i+1})}{(i+1)(i+2)(1-\theta)}


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_triangular(a, c, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 1.3333333333333333
            mpm, mu[1]: 1.333333333333333333333333333333333333333333333333333333333333333333333
            dpm, mu[1]: 1.333333333333333333333333333333333333333333333333333333333333333333333
            gpm, mu[1]: 1.333333333333333333333333333333333333333333333333333333333333333333333339
            apm, mu[1]: [1.333333333333333333333333333333333333333333333333333333333333333333333 +/- 3.40e-70]

            fpm, mu[2]: 4.5
            mpm, mu[2]: 4.5
            dpm, mu[2]: 4.499999999999999999999999999999999999999999999999999999999999999999999
            gpm, mu[2]: 4.5
            apm, mu[2]: [4.500000000000000000000000000000000000000000000000000000000000000000000 +/- 2.07e-70]

            fpm, mu[3]: 12.200000000000001
            mpm, mu[3]: 12.2
            dpm, mu[3]: 12.2000
            gpm, mu[3]: 12.19999999999999999999999999999999999999999999999999999999999999999999997
            apm, mu[3]: [12.20000000000000000000000000000000000000000000000000000000000000000000 +/- 4.57e-70]

            fpm, mu[4]: 44.333333333333336
            mpm, mu[4]: 44.33333333333333333333333333333333333333333333333333333333333333333333
            dpm, mu[4]: 44.33333333333333333333333333333333333333333333333333333333333333333333
            gpm, mu[4]: 44.33333333333333333333333333333333333333333333333333333333333333333333372
            apm, mu[4]: [44.33333333333333333333333333333333333333333333333333333333333333333333 +/- 3.90e-69]




|newpage|

.. method:: dist_triangular.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following a triangular distribution. The cumulants are calculated from the moments. 


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_triangular(a, c, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 1.3333333333333333
            mpm, kappa[1]: 1.333333333333333333333333333333333333333333333333333333333333333333333
            dpm, kappa[1]: 1.333333333333333333333333333333333333333333333333333333333333333333333
            gpm, kappa[1]: 1.333333333333333333333333333333333333333333333333333333333333333333333339
            apm, kappa[1]: [1.333333333333333333333333333333333333333333333333333333333333333333333 +/- 3.40e-70]

            fpm, kappa[2]: 2.7222222222222223
            mpm, kappa[2]: 2.722222222222222222222222222222222222222222222222222222222222222222222
            dpm, kappa[2]: 2.722222222222222222222222222222222222222222222222222222222222222222222
            gpm, kappa[2]: 2.722222222222222222222222222222222222222222222222222222222222222222222214
            apm, kappa[2]: [2.722222222222222222222222222222222222222222222222222222222222222222222 +/- 4.15e-70]

            fpm, kappa[3]: -1.0592592592592585
            mpm, kappa[3]: -1.059259259259259259259259259259259259259259259259259259259259259259259
            dpm, kappa[3]: -1.05925925925925925925925925925925925925925925925925925925925925925925
            gpm, kappa[3]: -1.059259259259259259259259259259259259259259259259259259259259259259259315
            apm, kappa[3]: [-1.05925925925925925925925925925925925925925925925925925925925925925926 +/- 2.40e-69]

            fpm, kappa[4]: -4.446296296296296
            mpm, kappa[4]: -4.446296296296296296296296296296296296296296296296296296296296296296296
            dpm, kappa[4]: -4.44629629629629629629629629629629629629629629629629629629629629629633
            gpm, kappa[4]: -4.446296296296296296296296296296296296296296296296296296296296296296295648
            apm, kappa[4]: [-4.4462962962962962962962962962962962962962962962962962962962962962963 +/- 1.82e-68]







References:

Kotz Triangular (moments.)





