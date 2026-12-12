

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_uniform: 

Uniform distribution 
-------------------------------------------------------------------------------

The uniform distribution is a continuous probability distribution on the support interval `[a, b]` with finite `a < b`.

See also Wikipedia :cite:p:`WikipediaDis24`, MathWorld :cite:p:`WolframDis24`, BoostMath :cite:p:`BoostDis24`, :cite:t:`CharfunDis24`, R (Statistical System) :cite:p:`RDis24`, :cite:t:`Ehrhardt2018` (3.9.31).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform.cs>`__. 



|cr|

.. _Ctx_UniformPdf:

.. method:: math53.uniform_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the uniform distribution:

    .. math:: \text{pdf}(x) = \frac{1}{b-a} \quad \text{for } x \in [a, b], \text{ otherwise } \text{pdf}(x) = 0.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; x = 0.6
        >>> print('math53:', math53.uniform_pdf(a, b, x))
        >>> print(' dreal:', dreal.dist_uniform(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_uniform(a, b).pdf(x))
            math53: 0.09090909090909091
             dreal: 0.09090909090909091
               fpm: 0.09090909090909091


|cr|

.. _Ctx_UniformCdf:

.. method:: math53.uniform_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the uniform distribution:






    .. math:: \text{cdf}(x) = \frac{x-a}{b-a}\quad \text{for } x \in [a, b], \text{ otherwise } \text{cdf}(x) = 0 \text{ for } x < a, \text{cdf}(x) = 1 \text{ for } x > b.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; x = 0.6;
        >>> print('math53:', math53.uniform_cdf(a, b, x))
        >>> print(' dreal:', dreal.dist_uniform(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_uniform(a, b).cdf(x))
            math53: 0.509090909090909
             dreal: 0.509090909090909
               fpm: 0.509090909090909



|cr|

.. _Ctx_UniformQtf:

.. method:: math53.uniform_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the uniform distribution:

    .. math:: \text{qtf}(q) =  q(b-a) + a \quad \text{for } q \in [0, 1], \text{ otherwise } \text{qtf}(q) = a \text{ for } q < 0, \text{qtf}(q) = b \text{ for } q > 1.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; q = 0.9;
        >>> print('math53:', math53.uniform_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_uniform(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_uniform(a, b).qtf(q))
            math53: 4.9
             dreal: 4.9
               fpm: 4.9



|cr|

.. py:class:: ctx.dist_uniform(a, b)

    Returns an instance of the ``dist_uniform`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_uniform = mpm.dist_uniform(a=0, b=1) # create a uniform distribution on [0, 1]
        >>> dist_uniform.pdf(x=0.5) # evaluate the pdf at x=0.5
            mpf('1.0')



|newpage|


.. method:: dist_uniform.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a uniform distribution:


    The following function from `D12_Uniform.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [1, 1.5, 3], b = [1.9, 3.2, 4],  xlim = [0.9, 4.1])
            print('</H2>')


    .. math:: \text{pdf}(x) = \frac{1}{b-a} \quad \text{for } x \in [a, b], \text{ otherwise } \text{pdf}(x) = 0.


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform/dreal_dist_uniform_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).pdf(x)))
            fpm:  0.0909090909090909
            mpm:  0.090909090909090909090909090909090909090909090909090909090909090909090909090909091
            dpm:  0.090909090909090909090909090909090909090909090909090909090909090909090909090909091
            gpm:  0.09090909090909090909090909090909090909090909090909090909090909090909090909090909086
            apm: [0.090909090909090909090909090909090909090909090909090909090909090909090909090909091 +/- 2.71e-82]
          sreal:  0.09090909
          dreal:  0.0909090909090909
          ereal:  0.090909090909090909093
          qreal:  0.0909090909090909090909090909090909
          oreal:  0.090909090909090909090909090909090909090909090909090909090909090909090909
          mreal:  0.09090909090909090909090909090909090909090909090909090909090909090909090909090909



|newpage|


.. method:: dist_uniform.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a uniform distribution:


    .. math:: \text{cdf}(x) = \frac{x-a}{b-a}\quad \text{for } x \in [a, b], \text{ otherwise } \text{cdf}(x) = 0 \text{ for } x < a, \text{cdf}(x) = 1 \text{ for } x > b.


    The following function from `D12_Uniform.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [1, 1.5, 3], b = [1.9, 3.2, 4],  xlim = [0.9, 4.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform/dreal_dist_uniform_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = -5; b = 6; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).cdf(x)))
            fpm:  0.509090909090909
            mpm:  0.50909090909090909090909090909090909090909090909090909090909090909090909090909091
            dpm:  0.50909090909090909090909090909090909090909090909090909090909090909090909090909091
            gpm:  0.5090909090909090909090909090909090909090909090909090909090909090909090909090909084
            apm: [0.50909090909090909090909090909090909090909090909090909090909090909090909090909091 +/- 3.52e-81]
          sreal:  0.5090909
          dreal:  0.509090909090909
          ereal:  0.5090909090909090909
          qreal:  0.509090909090909090909090909090909
          oreal:  0.50909090909090909090909090909090909090909090909090909090909090909090909
          mreal:  0.5090909090909090909090909090909090909090909090909090909090909090909090909090909





|newpage|

.. method:: dist_uniform.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a uniform distribution:


    .. math:: \text{sf}(x) = 1 - \text{cdf}(x) = \frac{b-x}{b-a}\quad \text{for } x \in [a, b], \text{ otherwise } \text{sf}(x) = 0 \text{ for } x > b, \text{sf}(x) = 1 \text{ for } x < a.


    The following function from `D12_Uniform.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [1, 1.5, 3], b = [1.9, 3.2, 4],  xlim = [0.9, 4.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform/dreal_dist_uniform_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).sf(x)))
            fpm:  0.490909090909091
            mpm:  0.49090909090909090909090909090909090909090909090909090909090909090909090909090909
            dpm:  0.49090909090909090909090909090909090909090909090909090909090909090909090909090909
            gpm:  0.4909090909090909090909090909090909090909090909090909090909090909090909090909090911
            apm: [0.49090909090909090909090909090909090909090909090909090909090909090909090909090909 +/- 1.41e-81]
          sreal:  0.4909091
          dreal:  0.490909090909091
          ereal:  0.4909090909090909091
          qreal:  0.490909090909090909090909090909091
          oreal:  0.49090909090909090909090909090909090909090909090909090909090909090909091
          mreal:  0.49090909090909090909090909090909090909090909090909090909090909090909090909090909






|newpage|

.. method:: dist_uniform.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an uniform distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D12_Uniform.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [1, 1.5, 3], b = [1.9, 3.2, 4],  xlim = [0.9, 4.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform/dreal_dist_uniform_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).hf(x)))
            fpm:  0.185185185185185
            mpm:  0.18518518518518518518518518518518518518518518518518518518518518518518518518518519
            dpm:  0.18518518518518518518518518518518518518518518518518518518518518518518518518518519
            gpm:  0.1851851851851851851851851851851851851851851851851851851851851851851851851851851851
            apm: [0.18518518518518518518518518518518518518518518518518518518518518518518518518518519 +/- 5.71e-81]
          sreal:  0.1851852
          dreal:  0.185185185185185
          ereal:  0.18518518518518518519
          qreal:  0.185185185185185185185185185185185
          oreal:  0.18518518518518518518518518518518518518518518518518518518518518518518519
          mreal:  0.18518518518518518518518518518518518518518518518518518518518518518518518518518518




|newpage|

.. method:: dist_uniform.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an uniform distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D12_Uniform.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [1, 1.5, 3], b = [1.9, 3.2, 4],  xlim = [0.9, 4.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform/dreal_dist_uniform_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).chf(x)))
            fpm:  0.711496319228142
            mpm:  0.71149631922814184447696720042373982540483653473768654192713259969226973196506758
            dpm:  0.71149631922814184447696720042373982540483653473768654192713259969226973196506756
            gpm:  0.711496319228141844476967200423739825404836534737686541927132599692269731965067576
            apm: [0.71149631922814184447696720042373982540483653473768654192713259969226973196506758 +/- 8.94e-81]
          sreal:  0.7114963
          dreal:  0.711496319228142
          ereal:  0.71149631922814184445
          qreal:  0.71149631922814184447696720042374
          oreal:  0.71149631922814184447696720042373982540483653473768654192713259969226972
          mreal:  0.71149631922814184447696720042373982540483653473768654192713259969226973196506758






|newpage|

.. method:: dist_uniform.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a uniform distribution:


    .. math:: \text{qtf}(q) =  q(b-a) + a \quad \text{for } q \in [0, 1], \text{ otherwise } \text{qtf}(q) = a \text{ for } q < 0, \text{qtf}(q) = b \text{ for } q > 1.


    The following function from `D12_Uniform.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [1, 1.5, 3], b = [1.9, 3.2, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform/dreal_dist_uniform_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).qtf(q)))
            fpm:  4.9
            mpm:  4.9
            dpm:  4.9
            gpm:  4.900000000000000000000000000000000000000000000000000000000000000000000000000000003
            apm: [4.9000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 4.20e-80]
          sreal:  4.9
          dreal:  4.9
          ereal:  4.8999999999999999997
          qreal:  4.9
          oreal:  4.9
          mreal:  4.9000000000000000000000000000000000000000000000000000000000000000000000000000001




|newpage|

.. method:: dist_uniform.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a uniform distribution:

    .. math:: \text{isf}_X(q) = (1-q)(b-a) + a \quad \text{for } q \in [0, 1], \text{ otherwise } \text{isf}(q) = b \text{ for } q < 0, \text{isf}(q) = a \text{ for } q > 1.


    The following function from `D12_Uniform.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [1, 1.5, 3], b = [1.9, 3.2, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform/dreal_dist_uniform_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).isf(q)))
            fpm:  -3.9
            mpm:  -3.9
            dpm:  -3.9
            gpm:  -3.900000000000000000000000000000000000000000000000000000000000000000000000000000003
            apm: [-3.9000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.09e-80]
          sreal:  -3.9
          dreal:  -3.9
          ereal:  -3.8999999999999999997
          qreal:  -3.9
          oreal:  -3.9
          mreal:  -3.9000000000000000000000000000000000000000000000000000000000000000000000000000001





|newpage|

.. method:: dist_uniform.mode()

    Returns the mode of a random variable `X`, following an uniform distribution. 

    .. math:: \text{mode}_X = \text{any value in } [a, b], a \text{ is returned by default}.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).mode()))
            fpm:  -5
            mpm:  -5.0
            dpm:  -5
            gpm:  -5.0
            apm:  -5.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  -5
          dreal:  -5
          ereal:  -5
          qreal:  -5
          oreal:  -5
          mreal:  -5



|cr|

.. method:: dist_uniform.median()

    Returns the median of a random variable `X`, following an uniform distribution:

    .. math:: \text{median}_X = \frac{a + b}{2}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).median()))
            fpm:  0.5
            mpm:  0.5
            dpm:  0.5
            gpm:  0.5
            apm:  0.50000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  0.5
          dreal:  0.5
          ereal:  0.5
          qreal:  0.5
          oreal:  0.5
          mreal:  0.5



|cr|

.. method:: dist_uniform.mean()

    Returns the mean of a random variable `X`, following an uniform distribution:

    .. math:: \text{mean}_X =  \frac{a + b}{2}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).mean()))
            fpm:  0.5
            mpm:  0.5
            dpm:  0.5
            gpm:  0.5
            apm:  0.50000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  0.5
          dreal:  0.5
          ereal:  0.5
          qreal:  0.5
          oreal:  0.5
          mreal:  0.5



|cr|

.. method:: dist_uniform.variance()

    Returns the variance of a random variable `X`, following an uniform distribution:

    .. math:: \text{variance}_X = \frac{(b-a)^2}{12}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).variance()))
            fpm:  10.0833333333333
            mpm:  10.083333333333333333333333333333333333333333333333333333333333333333333333333333
            dpm:  10.083333333333333333333333333333333333333333333333333333333333333333333333333333
            gpm:  10.08333333333333333333333333333333333333333333333333333333333333333333333333333334
            apm: [10.083333333333333333333333333333333333333333333333333333333333333333333333333333 +/- 3.39e-79]
          sreal:  10.08333
          dreal:  10.0833333333333
          ereal:  10.083333333333333333
          qreal:  10.0833333333333333333333333333333
          oreal:  10.083333333333333333333333333333333333333333333333333333333333333333333
          mreal:  10.083333333333333333333333333333333333333333333333333333333333333333333333333333



|cr|

.. method:: dist_uniform.stdev()

    Returns the standard deviation of a random variable `X`, following an uniform distribution:

    .. math:: \text{stdev}_X = \sqrt{\frac{(b-a)^2}{12}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).stdev()))
            fpm:  3.17542648054294
            mpm:  3.1754264805429417048003182927607660060618096319856978181023127956618771976661334
            dpm:  3.1754264805429417048003182927607660060618096319856978181023127956618771976661333
            gpm:  3.175426480542941704800318292760766006061809631985697818102312795661877197666133404
            apm: [3.1754264805429417048003182927607660060618096319856978181023127956618771976661334 +/- 1.13e-80]
          sreal:  3.175426
          dreal:  3.17542648054294
          ereal:  3.1754264805429417047
          qreal:  3.17542648054294170480031829276077
          oreal:  3.1754264805429417048003182927607660060618096319856978181023127956618772
          mreal:  3.1754264805429417048003182927607660060618096319856978181023127956618771976661334



|cr|

.. method:: dist_uniform.skewness()

    Returns the skewness of a random variable `X`, following an uniform distribution:

    .. math:: \text{skewness}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).skewness()))
            fpm:  0
            mpm:  0.0
            dpm:  0
            gpm:  0.0
            apm: [+/- 1.32e-81]
          sreal:  0
          dreal:  0
          ereal:  0
          qreal:  0
          oreal:  0
          mreal:  0


|cr|

.. method:: dist_uniform.kurtosis()

    Returns the kurtosis of a random variable `X`, following an uniform distribution:

    .. math:: \text{kurtosis}_X = \frac{9}{5}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).kurtosis()))
            fpm:  1.8
            mpm:  1.8
            dpm:  1.8000000000000000000000000000000000000000000000000000000000000000000000000000001
            gpm:  1.799999999999999999999999999999999999999999999999999999999999999999999999999999998
            apm: [1.8000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 3.62e-80]
          sreal:  1.8
          dreal:  1.8
          ereal:  1.8
          qreal:  1.8
          oreal:  1.8
          mreal:  1.8


|cr|

.. method:: dist_uniform.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an uniform distribution:

    .. math:: \text{KurtosisExcess}_X =  -\frac{6}{5}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).kurtosis_excess()))
            fpm:  -1.2
            mpm:  -1.2
            dpm:  -1.1999999999999999999999999999999999999999999999999999999999999999999999999999999
            gpm:  -1.200000000000000000000000000000000000000000000000000000000000000000000000000000002
            apm: [-1.2000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 3.62e-80]
          sreal:  -1.2
          dreal:  -1.2
          ereal:  -1.2
          qreal:  -1.2
          oreal:  -1.2
          mreal:  -1.2


|cr|

.. method:: dist_uniform.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an uniform distribution:

    .. math:: \text{SupportLowerEndpoint}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).support_lower_endpoint()))
            fpm:  -5
            mpm:  -5.0
            dpm:  -5
            gpm:  -5.0
            apm:  -5.00000000000000000000000000000000000000000000000000000000000
          sreal:  -5
          dreal:  -5
          ereal:  -5
          qreal:  -5
          oreal:  -5
          mreal:  -5


|cr|

.. method:: dist_uniform.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an uniform distribution:

    .. math:: \text{SupportUpperEndpoint}_X = b

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).support_upper_endpoint()))
            fpm:  6
            mpm:  6.0
            dpm:  6
            gpm:  6.0
            apm:  6.00000000000000000000000000000000000000000000000000000000000
          sreal:  6
          dreal:  6
          ereal:  6
          qreal:  6
          oreal:  6
          mreal:  6


|cr|

.. method:: dist_uniform.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an uniform distribution:

    .. math:: \text{RangeLowerEndpoint}_X =  \text{ctx.lowestvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).range_lower_endpoint()))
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

.. method:: dist_uniform.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an uniform distribution:

    .. math:: \text{RangeUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).range_upper_endpoint()))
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

.. method:: dist_uniform.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a uniform distribution:

    .. math:: C_X(t) =  \frac{e^{itb} - e^{ita}}{it(b-a)}, \quad \text{for } t\ne 0, 1  \text{ otherwise}.


    The following function from `D12_Uniform.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [-3], b = [2.0], tlim = [-5.5, 5.5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform/fpm_dist_uniform_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; t = 0.9; gui.setdps(35)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_uniform(a, b).c_x(t)))
            fpm:  (-0.176797434870817, -0.0854028965023651)
            mpm:  (-0.17679743487081660785329341386190526, -0.085402896502365057412851885229754681)
            dpm:  (-0.17679743487081660785329341386190526, -0.085402896502365057412851885229754680)
            gpm:  (-0.17679743487081660785329341386190526116, -0.085402896502365057412851885229754680725)
            apm: ([-0.17679743487081660785329341386190526 +/- 2.59e-36], [-0.08540289650236505741285188522975468 +/- 3.36e-36])





|newpage|

.. method:: dist_uniform.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a uniform distribution:

    .. math:: M_X(t) =  \frac{e^{tb} - e^{ta}}{t(b-a)}, \quad \text{for } t\ne 0, 1  \text{ otherwise}.


    The following function from `D12_Uniform.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [0.5, 1.5, 3], b = [2, 3, 4], tlim = [-1, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform/fpm_dist_uniform_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; t = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).m_x(t)))
            fpm:  22.363162344207
            mpm:  22.363162344206954011979650199999199991900516114145654321550827460756055540739116
            dpm:  22.363162344206954011979650199999199991900516114145654321550827460756055540739116
            gpm:  22.36316234420695401197965019999919999190051611414565432155082746075605554073911626
            apm: [22.363162344206954011979650199999199991900516114145654321550827460756055540739116 +/- 3.89e-79]





|newpage|

.. method:: dist_uniform.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following a uniform distribution:

    .. math:: K_X(t) = \log(M_X(t)).


    The following function from `D12_Uniform.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform.py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [0.5, 1.5, 3], b = [2, 3, 4], tlim = [-1, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C05_ElementaryContinuous/D12_Uniform/fpm_dist_uniform_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_uniform(a, b).k_x(t)))
            fpm:  3.10741506691861
            mpm:  3.10741506691860811566044321008381275554561708713314199917973938068906606937981165561441016
            dpm:  3.10741506691860811566044321008381275554561708713314199917973938068906606937981165561441016
            gpm:  3.1074150669186081156604432100838127555456170871331419991797393806890660693798116556144101604
            apm: [3.10741506691860811566044321008381275554561708713314199917973938068906606937981165561441016 +/- 5.02e-90]









|newpage|

.. method:: dist_uniform.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following a uniform distribution. 

    .. math:: \mu'_{X}(n) = \frac{b^{n+1} - a^{n+1}}{(n+1)(b-a)}.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_uniform(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 0.5
            mpm, mu[1]: 0.5
            dpm, mu[1]: 0.5
            gpm, mu[1]: 0.5
            apm, mu[1]: 0.5000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[2]: 10.333333333333334
            mpm, mu[2]: 10.33333333333333333333333333333333333333333333333333333333333333333333
            dpm, mu[2]: 10.33333333333333333333333333333333333333333333333333333333333333333333
            gpm, mu[2]: 10.33333333333333333333333333333333333333333333333333333333333333333333329
            apm, mu[2]: [10.33333333333333333333333333333333333333333333333333333333333333333333 +/- 3.43e-69]

            fpm, mu[3]: 15.25
            mpm, mu[3]: 15.25
            dpm, mu[3]: 15.25
            gpm, mu[3]: 15.25
            apm, mu[3]: 15.25000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[4]: 198.2
            mpm, mu[4]: 198.2
            dpm, mu[4]: 198.2
            gpm, mu[4]: 198.1999999999999999999999999999999999999999999999999999999999999999999995
            apm, mu[4]: [198.2000000000000000000000000000000000000000000000000000000000000000000 +/- 2.79e-69]




|newpage|

.. method:: dist_uniform.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following a uniform distribution. The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -5; b = 6; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_uniform(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 0.5
            mpm, kappa[1]: 0.5
            dpm, kappa[1]: 0.5
            gpm, kappa[1]: 0.5
            apm, kappa[1]: 0.5000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[2]: 10.083333333333334
            mpm, kappa[2]: 10.08333333333333333333333333333333333333333333333333333333333333333333
            dpm, kappa[2]: 10.08333333333333333333333333333333333333333333333333333333333333333333
            gpm, kappa[2]: 10.08333333333333333333333333333333333333333333333333333333333333333333329
            apm, kappa[2]: [10.08333333333333333333333333333333333333333333333333333333333333333333 +/- 3.43e-69]

            fpm, kappa[3]: 0.0
            mpm, kappa[3]: 0.0
            dpm, kappa[3]: 0E-68
            gpm, kappa[3]: 0.0
            apm, kappa[3]: [+/- 5.08e-70]

            fpm, kappa[4]: -122.00833333333338
            mpm, kappa[4]: -122.0083333333333333333333333333333333333333333333333333333333333333333
            dpm, kappa[4]: -122.0083333333333333333333333333333333333333333333333333333333333333331
            gpm, kappa[4]: -122.0083333333333333333333333333333333333333333333333333333333333333333307
            apm, kappa[4]: [-122.0083333333333333333333333333333333333333333333333333333333333333333 +/- 5.01e-68]






