

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_normal: 

Normal (Johnson `S_N`) distribution 
===============================================================================


The normal distribution is a continuous probability distribution with mean `\mu \in \mathbb{R}`,  standard deviation `\sigma > 0`, and the support interval `(-\infty, +\infty)`.

See also Wikipedia :cite:p:`WikipediaDis20`, MathWorld :cite:p:`WolframDis20`, BoostMath :cite:p:`BoostDis20`, R (Statistical System) :cite:p:`RDis20`, Mpmath :cite:p:`MpmathFun07c`, Mpmath :cite:p:`MpmathFun07d`, :cite:t:`Ehrhardt2018` (3.9.24).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal.cs>`__. 




|cr|

.. _Ctx_NormalPdf:

.. method:: math53.normal_pdf(mu=0, sigma=1, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the normal distribution:

    .. math:: \text{pdf}(x) = \phi(x) = {\frac {1}{\sqrt{ 2 \pi \sigma^2 }}} e ^{- {\frac {(x-\mu)^2 }{2\sigma^2 }}}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; x = 0.6;
        >>> print('math53:', math53.normal_pdf(m, s, x))
        >>> print(' dreal:', dreal.dist_normal(m, s).pdf(x))
        >>> print('   fpm:', fpm.dist_normal(m, s).pdf(x))
            math53: 0.14484577638074136
             dreal: 0.1448457763807414
               fpm: 0.144845776380741



|cr|

.. _Ctx_NormalCdf:

.. method:: math53.normal_cdf(mu=0, sigma=1, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the normal distribution:

    .. math:: \text{cdf}(x) = \Phi(x) = \frac{1}{2} \text{erfc}\left(-\frac{x-\mu}{\sigma \sqrt{2}} \right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; s = 2; x = 0.6;
        >>> print('math53:', math53.normal_cdf(m, s, x))
        >>> print(' dreal:', dreal.dist_normal(m, s).cdf(x))
        >>> print('   fpm:', fpm.dist_normal(m, s).cdf(x))
            math53: 0.7881446014166035
             dreal: 0.7881446014166034
               fpm: 0.7881446014166041



|cr|

.. _Ctx_NormalQtf:

.. method:: math53.normal_qtf(mu=0, sigma=1, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the normal distribution:

    .. math:: \text{qtf}(q) =  \mu - \sigma \sqrt{2} \cdot \text{erfc}^{-1}(2q).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; s = 2; q = 0.9;
        >>> print('math53:', math53.normal_qtf(m, s, q))
        >>> print(' dreal:', dreal.dist_normal(m, s).qtf(q))
        >>> print('   fpm:', fpm.dist_normal(m, s).qtf(q))
            math53: 1.5631031310892012
             dreal: 1.5631031310892012
               fpm: 1.5631031310892




|cr|


.. py:class:: ctx.dist_normal(mu, sigma)

    Returns an instance of the ``dist_normal`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_normal = mpm.dist_normal(mu=1, sigma=2) # create a normal distribution with mu=1 and sigma=2
        >>> dist_normal.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.19552134698772794')




|newpage|

.. method:: dist_normal.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a normal distribution:

    .. math:: \text{pdf}_X(x) = \phi(x) = {\frac {1}{\sqrt{ 2 \pi \sigma^2 }}} e ^{- {\frac {(x-\mu)^2 }{2\sigma^2 }}}.

    The following function from `D04_Normal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', m = [-4, 1.5, 3], s = [2, 3, 4],  xlim = [-10.0, 15])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal/dreal_dist_normal_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).pdf(x)))
            fpm:  0.144845776380741
            mpm:  0.14484577638074136905649312572716923003758384909211010809339445977056957228036367
            dpm:  0.14484577638074136905649312572716923003758384909211010809339445977056957228036366
            gpm:  0.1448457763807413690564931257271692300375838490921101080933944597705695722803636663
            apm: [0.14484577638074136905649312572716923003758384909211010809339445977056957228036367 +/- 4.76e-81]
          sreal:  0.1448458
          dreal:  0.144845776380741
          ereal:  0.14484577638074136906
          qreal:  0.144845776380741369056493125727169
          oreal:  0.14484577638074136905649312572716923003758384909211010809339445977056957
          mreal:  0.14484577638074136905649312572716923003758384909211010809339445977056957228036367






|newpage|


.. method:: dist_normal.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a normal distribution:

    .. math:: \text{cdf}_X(x) = \Phi(x) = \frac{1}{2} \text{erfc}\left(-\frac{x-\mu}{\sigma \sqrt{2}} \right).

    Here `\text{erf}(\cdot)` and `\text{erf}^{-1}(\cdot)` are the error function and its functional inverse, respectively.


    The following function from `D04_Normal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', m = [-4, 1.5, 3], s = [2, 3, 4],  xlim = [-10.0, 15])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal/dreal_dist_normal_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).cdf(x)))
            fpm:  0.788144601416604
            mpm:  0.78814460141660331442446822822850417991214540633657296180760508766274480171650909
            dpm:  0.78814460141660331442446822822850417991214540633657296180760508766274480171650910
            gpm:  0.7881446014166033144244682282285041799121454063365729618076050876627448017165090999
            apm: [0.78814460141660331442446822822850417991214540633657296180760508766274480171650909 +/- 6.15e-81]
          sreal:  0.7881446
          dreal:  0.788144601416603
          ereal:  0.78814460141660331444
          qreal:  0.788144601416603314424468228228504
          oreal:  0.78814460141660331442446822822850417991214540633657296180760508766274481
          mreal:  0.78814460141660331442446822822850417991214540633657296180760508766274480171650909




|newpage|

.. method:: dist_normal.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a normal distribution:

    .. math:: \text{sf}_X(x)  = 1 - \Phi(x) =  \frac{1}{2} \text{erfc}\left( \frac{x-\mu}{\sigma \sqrt{2}} \right).


    The following function from `D04_Normal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', m = [-4, 1.5, 3], s = [2, 3, 4],  xlim = [-10.0, 15])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal/dreal_dist_normal_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).sf(x)))
            fpm:  0.211855398583396
            mpm:  0.21185539858339668557553177177149582008785459366342703819239491233725519828349091
            dpm:  0.21185539858339668557553177177149582008785459366342703819239491233725519828349091
            gpm:  0.2118553985833966855755317717714958200878545936634270381923949123372551982834909149
            apm: [0.21185539858339668557553177177149582008785459366342703819239491233725519828349091 +/- 4.83e-81]
          sreal:  0.2118554
          dreal:  0.211855398583397
          ereal:  0.21185539858339668556
          qreal:  0.211855398583396685575531771771496
          oreal:  0.2118553985833966855755317717714958200878545936634270381923949123372552
          mreal:  0.21185539858339668557553177177149582008785459366342703819239491233725519828349091




|newpage|

.. method:: dist_normal.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following a normal distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D04_Normal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', m = [-4, 1.5, 3], s = [2, 3, 4],  xlim = [-10.0, 15])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal/dreal_dist_normal_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).hf(x)))
            fpm:  0.683701134591213
            mpm:  0.68370113459121014802629938122608409137417680473414185442015902466503259052764586
            dpm:  0.68370113459121014802629938122608409137417680473414185442015902466503259052764584
            gpm:  0.6837011345912101480262993812260840913741768047341418544201590246650325905276458529
            apm: [0.6837011345912101480262993812260840913741768047341418544201590246650325905276459 +/- 5.37e-80]
          sreal:  0.6837012
          dreal:  0.68370113459121
          ereal:  0.68370113459121014809
          qreal:  0.683701134591210148026299381226084
          oreal:  0.68370113459121014802629938122608409137417680473414185442015902466503259
          mreal:  0.68370113459121014802629938122608409137417680473414185442015902466503259052764587




|newpage|

.. method:: dist_normal.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a normal distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D04_Normal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', m = [-4, 1.5, 3], s = [2, 3, 4],  xlim = [-10.0, 15])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal/dreal_dist_normal_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).chf(x)))
            fpm:  1.55185131918778
            mpm:  1.5518513191877766232561538184869489993709886029388957623393665728627911976993706
            dpm:  1.5518513191877766232561538184869489993709886029388957623393665728627911976993706
            gpm:  1.551851319187776623256153818486948999370988602938895762339366572862791197699370598
            apm: [1.5518513191877766232561538184869489993709886029388957623393665728627911976993706 +/- 1.53e-80]
          sreal:  1.551851
          dreal:  1.55185131918778
          ereal:  1.5518513191877766233
          qreal:  1.55185131918777662325615381848695
          oreal:  1.5518513191877766232561538184869489993709886029388957623393665728627912
          mreal:  1.5518513191877766232561538184869489993709886029388957623393665728627911976993706







|newpage|

.. method:: dist_normal.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a normal distribution:

    .. math:: \text{qtf}_X(q) =  \mu - \sigma \sqrt{2} \cdot \text{erfc}^{-1}(2q).

    Here `\text{erf}(\cdot)` and `\text{erf}^{-1}(\cdot)` are the error function and its functional inverse, respectively.


    The following function from `D04_Normal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', m = [-4, 1.5, 3], s = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal/dreal_dist_normal_qtf  .*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).qtf(q)))
            fpm:  1.5631031310892
            mpm:  1.5631031310892009339302066588974856372398156487051653194052964611314066496244909
            dpm:  1.5631031310892009339302066588974856372398156487051653194052964611314066496244908
            gpm:  1.563103131089200933930206658897485637239815648705165319405296461131406649624490858
            apm: [1.5631031310892009339302066588974856372398156487051653194052964611314066496244908 +/- 8.27e-80]
          sreal:  1.563103
          dreal:  1.5631031310892
          ereal:  1.5631031310892009333
          qreal:  1.56310313108920093393020665889749
          oreal:  1.5631031310892009339302066588974856372398156487051653194052964611314067
          mreal:  1.5631031310892009339302066588974856372398156487051653194052964611314066496244909






|newpage|

.. method:: dist_normal.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a normal distribution:

    .. math:: \text{isf}_X(q) =  \mu + \sigma \sqrt{2} \cdot \text{erfc}^{-1}(2q).


    The following function from `D04_Normal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', m = [-4, 1.5, 3], s = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal/dreal_dist_normal_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).isf(q)))
            fpm:  -3.5631031310892
            mpm:  -3.5631031310892009339302066588974856372398156487051653194052964611314066496244909
            dpm:  -3.5631031310892009339302066588974856372398156487051653194052964611314066496244908
            gpm:  -3.563103131089200933930206658897485637239815648705165319405296461131406649624490858
            apm: [-3.5631031310892009339302066588974856372398156487051653194052964611314066496244908 +/- 8.27e-80]
          sreal:  -3.563103
          dreal:  -3.5631031310892
          ereal:  -3.5631031310892009333
          qreal:  -3.56310313108920093393020665889749
          oreal:  -3.5631031310892009339302066588974856372398156487051653194052964611314067
          mreal:  -3.5631031310892009339302066588974856372398156487051653194052964611314066496244909






|newpage|

.. method:: dist_normal.mode()

    Returns the mode of a random variable `X`, following a normal distribution. 

    .. math:: \text{mode}_X = \mu

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).mode()))
            fpm:  -1
            mpm:  -1.0
            dpm:  -1
            gpm:  -1.0
            apm:  -1.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  -1
          dreal:  -1
          ereal:  -1
          qreal:  -1
          oreal:  -1
          mreal:  -1



|cr|

.. method:: dist_normal.median()

    Returns the median of a random variable `X`, following a normal distribution:

    .. math:: \text{median}_X = \mu

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).median()))
            fpm:  -1
            mpm:  -1.0
            dpm:  -1.0000000000000000000000000000000000000000000000000000000000000000000000000000000
            gpm:  -1.0
            apm:  -1.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  -1
          dreal:  -1
          ereal:  -1
          qreal:  -1
          oreal:  -1
          mreal:  -1



|cr|

.. method:: dist_normal.mean()

    Returns the mean of a random variable `X`, following a normal distribution:

    .. math:: \text{mean}_X = \mu

    where `\gamma` is the Euler-Mascheroni constant.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).mean()))
            fpm:  -1
            mpm:  -1.0
            dpm:  -1
            gpm:  -1.0
            apm:  -1.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  -1
          dreal:  -1
          ereal:  -1
          qreal:  -1
          oreal:  -1
          mreal:  -1



|cr|

.. method:: dist_normal.variance()

    Returns the variance of a random variable `X`, following a normal distribution:

    .. math:: \text{variance}_X = \sigma^2

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).variance()))
            fpm:  4
            mpm:  4.0
            dpm:  4
            gpm:  4.0
            apm:  4.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  4
          dreal:  4
          ereal:  4
          qreal:  4
          oreal:  4
          mreal:  4



|cr|

.. method:: dist_normal.stdev()

    Returns the standard deviation of a random variable `X`, following a normal distribution:

    .. math:: \text{stdev}_X = \sigma

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).stdev()))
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

.. method:: dist_normal.skewness()

    Returns the skewness of a random variable `X`, following a normal distribution:

    .. math:: \text{skewness}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).skewness()))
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

.. method:: dist_normal.kurtosis()

    Returns the kurtosis of a random variable `X`, following a normal distribution:

    .. math:: \text{kurtosis}_X = 3

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).kurtosis()))
            fpm:  3
            mpm:  3.0
            dpm:  3
            gpm:  3.0
            apm:  3.0000000000000000000000000000000000000000000000000000000000000000000000000000000
          sreal:  3
          dreal:  3
          ereal:  3
          qreal:  3
          oreal:  3
          mreal:  3


|cr|

.. method:: dist_normal.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following a normal distribution:

    .. math:: \text{KurtosisExcess}_X =  0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).kurtosis_excess()))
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

.. method:: dist_normal.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following a normal distribution:

    .. math:: \text{SupportLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).support_lower_endpoint()))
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

.. method:: dist_normal.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following a normal distribution:

    .. math:: \text{SupportUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).support_upper_endpoint()))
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

.. method:: dist_normal.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following a normal distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).range_lower_endpoint()))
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

.. method:: dist_normal.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following a normal distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).range_upper_endpoint()))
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

.. method:: dist_normal.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a normal distribution:

    .. math:: C_X(t) = \exp \left( i \mu t - \tfrac{1}{2} \sigma^2 t^2 \right).


    The following function from `D04_Normal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', m = [12.0], s = [2.0], tlim = [-1.5, 1.5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal/fpm_dist_normal_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; t = 0.9; gui.setdps(35)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_normal(m, s).c_x(t)))
            fpm:  (0.123015804058171, -0.155019376372467)
            mpm:  (0.12301580405817149431366306054006963, -0.15501937637246716601382139062999565)
            dpm:  (0.12301580405817149431366306054006963, -0.15501937637246716601382139062999565)
            gpm:  (0.12301580405817149431366306054006962535, -0.15501937637246716601382139062999564628)
            apm: ([0.12301580405817149431366306054006963 +/- 5.67e-36], [-0.15501937637246716601382139062999565 +/- 4.97e-36])




|newpage|

.. method:: dist_normal.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a normal distribution:

    .. math:: M_X(t) =  \exp \left( \mu t + \tfrac{1}{2} \sigma^2 t^2 \right).


    The following function from `D04_Normal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', m = [-4, 1.5, 3], s = [2, 3, 4], tlim = [-0.8, 0.8], ylim = [0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal/fpm_dist_normal_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; t = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).m_x(t)))
            fpm:  2.05443321064389
            mpm:  2.0544332106438877429504601670085541299575113492330155816195753396275670479879671
            dpm:  2.0544332106438877429504601670085541299575113492330155816195753396275670479879671
            gpm:  2.054433210643887742950460167008554129957511349233015581619575339627567047987967135
            apm: [2.0544332106438877429504601670085541299575113492330155816195753396275670479879671 +/- 4.48e-80]





|newpage|

.. method:: dist_normal.k_x(t)

    Returns `K_X(t)`, the cumulant generating function, and its `j^{\text{th}}` derivatives, `K_X^{(j)}(t), j = 1 \ldots k`, of a random variable `X`, following a normal distribution:

    .. math:: K_X(t) = \mu t + \tfrac{1}{2} \sigma^2 t^2 ,

    .. math:: K_X^{(1)}(t) = \mu + \sigma^2 t, \quad  K_X^{(2)}(t) =  \sigma^2, \quad     K_X^{(j)}(t) = 0, \quad j > 2.


    The following function from `D04_Normal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal  .py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', m = [-4, 1.5, 3], s = [2, 3, 4], tlim = [-2, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D04_Normal/fpm_dist_normal_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> m = -1; s = 2; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_normal(m, s).k_x(t)))
            fpm:  0.72
            mpm:  0.72
            dpm:  0.720000000000000000000000000000000000000000000000000000000000000000000000000000000000000001
            gpm:  0.72000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001
            apm: [0.72000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.65e-90]






|newpage|

.. method:: dist_normal.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following a normal distribution: 
    the moments are calculated from the cumulants.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; s = 2; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_normal(m, s).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: -1.0
            mpm, mu[1]: -1.0
            dpm, mu[1]: -1
            gpm, mu[1]: -1.0
            apm, mu[1]: -1.000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[2]: 5.0
            mpm, mu[2]: 5.0
            dpm, mu[2]: 5.0
            gpm, mu[2]: 5.0
            apm, mu[2]: 5.000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[3]: -13.0
            mpm, mu[3]: -13.0
            dpm, mu[3]: -13.00
            gpm, mu[3]: -13.0
            apm, mu[3]: -13.00000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[4]: 73.0
            mpm, mu[4]: 73.0
            dpm, mu[4]: 73.000
            gpm, mu[4]: 73.0
            apm, mu[4]: 73.00000000000000000000000000000000000000000000000000000000000000000000



|newpage|

.. method:: dist_normal.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following a normal distribution:

    .. math:: \kappa_{1} = \mu,  \quad \kappa_{2} = \sigma^2, \quad \kappa_{j} = 0,  \quad j > 2.




    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; s = 2; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_normal(m, s).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: -1.0
            mpm, kappa[1]: -1.0
            dpm, kappa[1]: -1
            gpm, kappa[1]: -1.0
            apm, kappa[1]: -1.000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[2]: 4.0
            mpm, kappa[2]: 4.0
            dpm, kappa[2]: 4
            gpm, kappa[2]: 4.0
            apm, kappa[2]: 4.000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[3]: 0.0
            mpm, kappa[3]: 0.0
            dpm, kappa[3]: 0
            gpm, kappa[3]: 0.0
            apm, kappa[3]: 0

            fpm, kappa[4]: 0.0
            mpm, kappa[4]: 0.0
            dpm, kappa[4]: 0
            gpm, kappa[4]: 0.0
            apm, kappa[4]: 0








