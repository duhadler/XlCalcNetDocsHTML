

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_moyal: 

Moyal Distribution
===============================================================================


The following functions return the pdf, cdf, qtf or boost class of the Moyal distribution with location `a \in \mathbb{R}`,  scale `b > 0`, and the support interval `(-\infty, +\infty)`.

See also MathWorld :cite:p:`WolframDis41`, :cite:t:`Walck2007`, :cite:t:`Ehrhardt2018` (3.9.21).

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal.cs>`__. 





|cr|

.. _Ctx_MoyalPdf:

.. method:: math53.moyal_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the Moyal distribution:

    .. math:: \text{pdf}(x) = \frac{1}{\sqrt{2\pi}b}   \exp\left( -\frac{x-a}{2b} -\frac{1}{2} e^{-\frac{x-a}{b}} \right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6
        >>> print('math53:', math53.moyal_pdf(a, b, x))
        >>> print(' dreal:', dreal.dist_moyal(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_moyal(a, b).pdf(x))
            math53: 0.10680503644713452
             dreal: 0.10680503644713457
               fpm: 0.106805036447135



|cr|

.. _Ctx_MoyalCdf:

.. method:: math53.moyal_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the Moyal distribution:

    .. math:: \text{cdf}(x) = 1 - P \left( \frac{1}{2}, \frac{e^{-x}}{2} \right) = \text{erfc}\left( \frac{e^{-\frac{x-a}{2b}}}{\sqrt{2}} \right).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6;
        >>> print('math53:', math53.moyal_cdf(a, b, x))
        >>> print(' dreal:', dreal.dist_moyal(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_moyal(a, b).cdf(x))
            math53: 0.5026537909515889
             dreal: 0.502653790951589
               fpm: 0.5026537909515884



|cr|

.. _Ctx_MoyalQtf:

.. method:: math53.moyal_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the Moyal distribution:

    .. math:: \text{qtf}(q) =  a - b \log\left( 2 (\text{erfc}^{-1}(q))^2 \right)

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; q = 0.9;
        >>> print('math53:', math53.moyal_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_moyal(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_moyal(a, b).qtf(q))
            math53: 7.2966588552661396
             dreal: 7.2966588552661396
               fpm: 7.29665885526614




|cr|


.. py:class:: ctx.dist_moyal(a, b)


    Returns an instance of the ``dist_moyal`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_moyal = mpm.dist_moyal(a=-1, b=2) # create a Moyal distribution with a=-1 and b=2
        >>> dist_moyal.pdf(x=0.6) # evaluate the pdf at x=0.6
            mpf('0.10680503644713453')






|newpage|

.. method:: dist_moyal.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an Moyal distribution:

    .. math:: \text{pdf}_X(x) = \frac{1}{\sqrt{2\pi}b}   \exp\left( -\frac{x-a}{2b} -\frac{1}{2} e^{-\frac{x-a}{b}} \right).

    The following function from `D03_Moyal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [-8.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal/dreal_dist_moyal_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).pdf(x)))
            fpm:  0.106805036447135
            mpm:  0.10680503644713451828571277199730117249768121726866411089958480787211418886082261
            dpm:  0.10680503644713451828571277199730117249768121726866411089958480787211418886082261
            gpm:  0.1068050364471345182857127719973011724976812172686641108995848078721141888608226111
            apm: [0.10680503644713451828571277199730117249768121726866411089958480787211418886082261 +/- 1.81e-81]
          sreal:  0.106805
          dreal:  0.106805036447135
          ereal:  0.10680503644713451828
          qreal:  0.106805036447134518285712771997301
          oreal:  0.10680503644713451828571277199730117249768121726866411089958480787211419
          mreal:  0.10680503644713451828571277199730117249768121726866411089958480787211418886082261





|newpage|


.. method:: dist_moyal.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an Moyal distribution:

    .. math:: \text{cdf}_X(x) = 1 - P \left( \frac{1}{2}, \frac{e^{-x}}{2} \right) = \text{erfc}\left( \frac{e^{-\frac{x-a}{2b}}}{\sqrt{2}} \right).


    The following function from `D03_Moyal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [-8.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal/dreal_dist_moyal_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).cdf(x)))
            fpm:  0.502653790951588
            mpm:  0.50265379095158902496305871632115320146633854955991141560383966040938186362985797
            dpm:  0.50265379095158902496305871632115320146633854955991141560383966040938186362985795
            gpm:  0.5026537909515890249630587163211532014663385495599114156038396604093818636298579697
            apm: [0.50265379095158902496305871632115320146633854955991141560383966040938186362985797 +/- 6.62e-81]
          sreal:  0.5026538
          dreal:  0.502653790951589
          ereal:  0.50265379095158902497
          qreal:  0.502653790951589024963058716321153
          oreal:  0.50265379095158902496305871632115320146633854955991141560383966040938186
          mreal:  0.50265379095158902496305871632115320146633854955991141560383966040938186362985797





|newpage|

.. method:: dist_moyal.sf(x)

    Returns `\text{sf}_X(x)`, the survival function function (sf) of a random variable `X`, following an Moyal distribution:

    .. math:: \text{sf}_X(x)  = P \left( \frac{1}{2}, \frac{e^{-x}}{2} \right) = \text{erf}\left( \frac{e^{-\frac{x-a}{2b}}}{\sqrt{2}} \right).


    The following function from `D03_Moyal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [-8.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal/dreal_dist_moyal_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).sf(x)))
            fpm:  0.497346209048412
            mpm:  0.49734620904841097503694128367884679853366145044008858439616033959061813637014203
            dpm:  0.49734620904841097503694128367884679853366145044008858439616033959061813637014205
            gpm:  0.4973462090484109750369412836788467985336614504400885843961603395906181363701420303
            apm: [0.49734620904841097503694128367884679853366145044008858439616033959061813637014203 +/- 5.55e-81]
          sreal:  0.4973462
          dreal:  0.497346209048411
          ereal:  0.49734620904841097503
          qreal:  0.497346209048410975036941283678847
          oreal:  0.49734620904841097503694128367884679853366145044008858439616033959061814
          mreal:  0.49734620904841097503694128367884679853366145044008858439616033959061813637014203



|newpage|

.. method:: dist_moyal.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an Moyal distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D03_Moyal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [-8.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal/dreal_dist_moyal_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).hf(x)))
            fpm:  0.2147498754469
            mpm:  0.21474987544690074721423403878313384589127991462308535764302609485228576199348997
            dpm:  0.21474987544690074721423403878313384589127991462308535764302609485228576199348996
            gpm:  0.2147498754469007472142340387831338458912799146230853576430260948522857619934899754
            apm: [0.21474987544690074721423403878313384589127991462308535764302609485228576199348997 +/- 7.15e-81]
          sreal:  0.2147499
          dreal:  0.214749875446901
          ereal:  0.21474987544690074721
          qreal:  0.214749875446900747214234038783134
          oreal:  0.21474987544690074721423403878313384589127991462308535764302609485228576
          mreal:  0.21474987544690074721423403878313384589127991462308535764302609485228576199348998




|newpage|

.. method:: dist_moyal.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an Moyal distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D03_Moyal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [1, 1.5, 3], b = [2, 3, 4],  xlim = [-8.0, 20])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal/dreal_dist_moyal_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; x = 0.6; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).chf(x)))
            fpm:  0.698468897714138
            mpm:  0.6984688977141393289602096805619395529224991259039496873352085110154740853276613
            dpm:  0.69846889771413932896020968056193955292249912590394968733520851101547408532766124
            gpm:  0.6984688977141393289602096805619395529224991259039496873352085110154740853276613031
            apm: [0.6984688977141393289602096805619395529224991259039496873352085110154740853276613 +/- 1.28e-80]
          sreal:  0.6984689
          dreal:  0.698468897714139
          ereal:  0.69846889771413932897
          qreal:  0.69846889771413932896020968056194
          oreal:  0.69846889771413932896020968056193955292249912590394968733520851101547408
          mreal:  0.69846889771413932896020968056193955292249912590394968733520851101547408532766129





|newpage|

.. method:: dist_moyal.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function function (qtf) of a random variable `X`, following an Moyal distribution:

    .. math:: \text{qtf}_X(q) =  a - b \log\left( 2 (\text{erfc}^{-1}(q))^2 \right)


    The following function from `D03_Moyal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [1, 1.5, 3], b = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal/dreal_dist_moyal_qtf  .*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).qtf(q)))
            fpm:  7.29665885526614
            mpm:  7.2966588552661381805819956590326085896465419488876736081108608658023402330007145
            dpm:  7.2966588552661381805819956590326085896465419488876736081108608658023402330007146
            gpm:  7.296658855266138180581995659032608589646541948887673608110860865802340233000714539
            apm: [7.2966588552661381805819956590326085896465419488876736081108608658023402330007145 +/- 7.91e-80]
          sreal:  7.296658
          dreal:  7.29665885526614
          ereal:  7.29665885526613818
          qreal:  7.29665885526613818058199565903261
          oreal:  7.2966588552661381805819956590326085896465419488876736081108608658023403
          mreal:  7.2966588552661381805819956590326085896465419488876736081108608658023402330007146





|newpage|

.. method:: dist_moyal.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function function (isf) of a random variable `X`, following an Moyal distribution:

    .. math:: \text{isf}_X(q) =  a - b \log\left( 2 (\text{erf}^{-1}(q))^2 \right)


    The following function from `D03_Moyal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [1, 1.5, 3], b = [2, 3, 4], xlim = [0.0, 1.0])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal/dreal_dist_moyal_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).isf(q)))
            fpm:  -2.99060559872687
            mpm:  -2.9906055987268660977250722181386403134051094725664374033838301160121932533297806
            dpm:  -2.9906055987268660977250722181386403134051094725664374033838301160121932533297805
            gpm:  -2.990605598726866097725072218138640313405109472566437403383830116012193253329780497
            apm: [-2.9906055987268660977250722181386403134051094725664374033838301160121932533297806 +/- 5.87e-80]
          sreal:  -2.990605
          dreal:  -2.99060559872687
          ereal:  -2.9906055987268660976
          qreal:  -2.99060559872686609772507221813864
          oreal:  -2.9906055987268660977250722181386403134051094725664374033838301160121933
          mreal:  -2.9906055987268660977250722181386403134051094725664374033838301160121932533297806





|newpage|

.. method:: dist_moyal.mode()

    Returns the mode of a random variable `X`, following an Moyal distribution. 

    .. math:: \text{mode}_X = a

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).mode()))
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

.. method:: dist_moyal.median()

    Returns the median of a random variable `X`, following an Moyal distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).median()))
            fpm:  0.575195198403564
            mpm:  0.57519519840356436579196391388072484370381553915017736276364153533980254447989233
            dpm:  0.5751951984035643657919639138807248437038155391501773627636415353398025444798924
            gpm:  0.5751951984035643657919639138807248437038155391501773627636415353398025444798923572
            apm: [0.57519519840356436579196391388072484370381553915017736276364153533980254447989233 +/- 9.04e-81]
          sreal:  0.5751951
          dreal:  0.575195198403564
          ereal:  0.57519519840356436626
          qreal:  0.575195198403564365791963913880725
          oreal:  0.5751951984035643657919639138807248437038155391501773627636415353398026
          mreal:  0.57519519840356436579196391388072484370381553915017736276364153533980254447989235



|cr|

.. method:: dist_moyal.mean()

    Returns the mean of a random variable `X`, following an Moyal distribution:

    .. math:: \text{mean}_X = a + b(\log(2) + \gamma),

    where `\gamma` is the Euler-Mascheroni constant.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).mean()))
            fpm:  1.54072569092296
            mpm:  1.5407256909229563400474884230811579982353189406003577058528944887565226974947188
            dpm:  1.5407256909229563400474884230811579982353189406003577058528944887565226974947188
            gpm:  1.540725690922956340047488423081157998235318940600357705852894488756522697494718772
            apm: [1.5407256909229563400474884230811579982353189406003577058528944887565226974947188 +/- 2.93e-80]
          sreal:  1.540726
          dreal:  1.54072569092296
          ereal:  1.54072569092295634
          qreal:  1.54072569092295634004748842308116
          oreal:  1.5407256909229563400474884230811579982353189406003577058528944887565227
          mreal:  1.5407256909229563400474884230811579982353189406003577058528944887565226974947188



|cr|

.. method:: dist_moyal.variance()

    Returns the variance of a random variable `X`, following an Moyal distribution:

    .. math:: \text{variance}_X = \frac{\pi^2}{2} b^2

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).variance()))
            fpm:  19.7392088021787
            mpm:  19.739208802178717237668981999752302270627398814481581252826698752440089644838411
            dpm:  19.739208802178717237668981999752302270627398814481581252826698752440089644838411
            gpm:  19.73920880217871723766898199975230227062739881448158125282669875244008964483841078
            apm: [19.739208802178717237668981999752302270627398814481581252826698752440089644838410 +/- 5.20e-79]
          sreal:  19.73921
          dreal:  19.7392088021787
          ereal:  19.739208802178717239
          qreal:  19.7392088021787172376689819997523
          oreal:  19.73920880217871723766898199975230227062739881448158125282669875244009
          mreal:  19.73920880217871723766898199975230227062739881448158125282669875244008964483841



|cr|

.. method:: dist_moyal.stdev()

    Returns the standard deviation of a random variable `X`, following an Moyal distribution:

    .. math:: \text{stdev}_X = \frac{\pi b}{\sqrt{2}}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).stdev()))
            fpm:  4.44288293815837
            mpm:  4.4428829381583662470158809900606936986146216893756902230853956069564347930994739
            dpm:  4.4428829381583662470158809900606936986146216893756902230853956069564347930994740
            gpm:  4.442882938158366247015880990060693698614621689375690223085395606956434793099473946
            apm: [4.4428829381583662470158809900606936986146216893756902230853956069564347930994739 +/- 1.69e-80]
          sreal:  4.442883
          dreal:  4.44288293815836
          ereal:  4.4428829381583662471
          qreal:  4.44288293815836624701588099006069
          oreal:  4.4428829381583662470158809900606936986146216893756902230853956069564348
          mreal:  4.4428829381583662470158809900606936986146216893756902230853956069564347930994739



|cr|

.. method:: dist_moyal.skewness()

    Returns the skewness of a random variable `X`, following an Moyal distribution:

    .. math:: \text{skewness}_X = \frac{28 \sqrt{2} \zeta(3)}{\pi^3}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).skewness()))
            fpm:  1.53514159072291
            mpm:  1.5351415907229059750697322156159345855461043252205929464687070715932212981449608
            dpm:  1.5351415907229059750697322156159345855461043252205929464687070715932212981449608
            gpm:  1.535141590722905975069732215615934585546104325220592946468707071593221298144960767
            apm: [1.5351415907229059750697322156159345855461043252205929464687070715932212981449608 +/- 3.13e-80]
          sreal:  1.535141
          dreal:  1.53514159072291
          ereal:  1.535141590722905975
          qreal:  1.53514159072290597506973221561593
          oreal:  1.5351415907229059750697322156159345855461043252205929464687070715932213
          mreal:  1.5351415907229059750697322156159345855461043252205929464687070715932212981449608


|cr|

.. method:: dist_moyal.kurtosis()

    Returns the kurtosis of a random variable `X`, following an Moyal distribution:

    .. math:: \text{kurtosis}_X = 7

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).kurtosis()))
            fpm:  7
            mpm:  7.0
            dpm:  6.9999999999999999999999999999999999999999999999999999999999999999999999999999996
            gpm:  6.999999999999999999999999999999999999999999999999999999999999999999999999999999713
            apm: [7.0000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.89e-80]
          sreal:  7
          dreal:  7
          ereal:  7
          qreal:  7
          oreal:  7
          mreal:  7


|cr|

.. method:: dist_moyal.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an Moyal distribution:

    .. math:: \text{KurtosisExcess}_X =  4

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).kurtosis_excess()))
            fpm:  4
            mpm:  4.0
            dpm:  3.9999999999999999999999999999999999999999999999999999999999999999999999999999996
            gpm:  3.999999999999999999999999999999999999999999999999999999999999999999999999999999713
            apm: [4.0000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.89e-80]
          sreal:  4
          dreal:  4
          ereal:  4
          qreal:  4
          oreal:  4
          mreal:  4


|cr|

.. method:: dist_moyal.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an Moyal distribution:

    .. math:: \text{SupportLowerEndpoint}_X = \text{ctx.lowestvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).support_lower_endpoint()))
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

.. method:: dist_moyal.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an Moyal distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).support_upper_endpoint()))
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

.. method:: dist_moyal.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an Moyal distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).range_lower_endpoint()))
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

.. method:: dist_moyal.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an Moyal distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).range_upper_endpoint()))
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

.. method:: dist_moyal.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an Moyal distribution:

    .. math::  C_X(t) = e^{i a t} \frac{2^{-i b t}}{\sqrt{\pi}} \Gamma\left( \tfrac{1}{2} - i b t \right).


    The following function from `D03_Moyal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [12.0], b = [2.0], tlim = [-1.5, 1.5])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal/fpm_dist_moyal_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_moyal(a, b).c_x(t)))
            fpm:  (0.0117994188309059, -0.0828345744682636)
            mpm:  (0.011799418830905945947854083418, -0.0828345744682635732404955961328)
            dpm:  (0.0117994188309059459478540834181, -0.0828345744682635732404955961329)
            gpm:  (0.0117994188309059459478540834180708, -0.0828345744682635732404955961327315)
            apm: ([0.011799418830905945947854083418 +/- 2.11e-31], [-0.082834574468263573240495596133 +/- 4.33e-31])









|newpage|

.. method:: dist_moyal.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following an Moyal distribution:

    .. math:: M_X(t) = e^{a t} \frac{2^{-b t}}{\sqrt{\pi}} \Gamma\left( \tfrac{1}{2} - bt \right), \quad t < \frac{1}{2b}.


    The following function from `D03_Moyal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', a = [1, 1.5, 3], b = [2, 3, 4], tlim = [-1.5, 0.12], ylim = [-0.1, 40])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal/fpm_dist_moyal_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; t = 0.1; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).m_x(t)))
            fpm:  1.32950090948527
            mpm:  1.32950090948526792157423499988662116274203142446891687862001929775705
            dpm:  1.329500909485267921574234999886621162742031424468916878620019297757051
            gpm:  1.329500909485267921574234999886621162742031424468916878620019297757050592
            apm: [1.329500909485267921574234999886621162742031424468916878620019297757050 +/- 5.92e-70]







|newpage|

.. method:: dist_moyal.k_x(t)

    Returns `K_X(t)`, the cumulant generating function of a random variable `X`, following an Moyal distribution:

    .. math:: K_X(t) = \log\left(M_X(t) \right), \quad t < \frac{1}{2b}.


    The following function from `D03_Moyal.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal  .py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', a = [1, 1.5, 3], b = [2, 3, 4], tlim = [-1.5, 0.12])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C06_ErrorFunction/D03_Moyal/fpm_dist_moyal_k_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; t = 0.1; gui.setdps(70)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_moyal(a, b).k_x(t)))
            fpm:  0.284803615781386
            mpm:  0.2848036157813863727220080424019426090064010174344965700576761055635072
            dpm:  0.2848036157813863727220080424019426090064010174344965700576761055635076
            gpm:  0.2848036157813863727220080424019426090064010174344965700576761055635073107
            apm: [0.284803615781386372722008042401942609006401017434496570057676105563507 +/- 3.11e-70]








|newpage|

.. method:: dist_moyal.moments(k)

    Returns the first `j` central moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an Moyal distribution. The moments are calculated from the cumulants.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_moyal(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 1.540725690922956349933318727942448198645278222822073008241360018986787
            mpm, mu[1]: 1.540725690922956340047488423081157998235318940600357705852894488756523
            dpm, mu[1]: 1.540725690922956340047488423081157998235318940600357705852894488756522
            gpm, mu[1]: 1.540725690922956340047488423081157998235318940600357705852894488756522691
            apm, mu[1]: [1.540725690922956340047488423081157998235318940600357705852894488756523 +/- 3.39e-70]

            fpm, mu[2]: 22.11304445684873720364351657789029089860477481996367947089054516227942
            mpm, mu[2]: 22.11304445684873842623991287222361551860862929708741945002575243304269
            dpm, mu[2]: 22.11304445684873842623991287222361551860862929708741945002575243304268
            gpm, mu[2]: 22.11304445684873842623991287222361551860862929708741945002575243304268078
            apm, mu[2]: [22.11304445684873842623991287222361551860862929708741945002575243304269 +/- 4.49e-69]

            fpm, mu[3]: 229.5259210930814862986702485809217720268097434200338228065239164866392
            mpm, mu[3]: 229.5259210930814933429981372564080501706196636042364846099120189163343
            dpm, mu[3]: 229.5259210930814933429981372564080501706196636042364846099120189163343
            gpm, mu[3]: 229.5259210930814933429981372564080501706196636042364846099120189163342884
            apm, mu[3]: [229.5259210930814933429981372564080501706196636042364846099120189163343 +/- 4.55e-68]

            fpm, mu[4]: 3843.949369351854812722526444186108246577354241753172054815700281809621
            mpm, mu[4]: 3843.949369351855106882581535847961756855580224902471116036015618611867
            dpm, mu[4]: 3843.949369351855106882581535847961756855580224902471116036015618611865
            gpm, mu[4]: 3843.949369351855106882581535847961756855580224902471116036015618611866258
            apm, mu[4]: [3843.949369351855106882581535847961756855580224902471116036015618611867 +/- 6.70e-67]




|newpage|

.. method:: dist_moyal.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, 
    following an Moyal distribution. The cumulants are given by the following formulas:

    .. math::  \kappa_{X}(1) = a + b(\log(2) + \gamma), \qquad \kappa_{X}(n) = b^n (n-1)! (2^n -1) \zeta(n), \quad n \ge 2,

    where `\gamma` is the Euler-Mascheroni constant and `\zeta(n)` is the Riemann zeta function.



    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = -1; b = 2; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_moyal(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 1.540725690922956349933318727942448198645278222822073008241360018986787
            mpm, kappa[1]: 1.540725690922956340047488423081157998235318940600357705852894488756523
            dpm, kappa[1]: 1.540725690922956340047488423081157998235318940600357705852894488756522
            gpm, kappa[1]: 1.540725690922956340047488423081157998235318940600357705852894488756522691
            apm, kappa[1]: [1.540725690922956340047488423081157998235318940600357705852894488756523 +/- 3.39e-70]

            fpm, kappa[2]: 19.739208802178716
            mpm, kappa[2]: 19.73920880217871723766898199975230227062739881448158125282669875244009
            dpm, kappa[2]: 19.73920880217871723766898199975230227062739881448158125282669875244008
            gpm, kappa[2]: 19.73920880217871723766898199975230227062739881448158125282669875244008401
            apm, kappa[2]: [19.73920880217871723766898199975230227062739881448158125282669875244009 +/- 8.39e-70]

            fpm, kappa[3]: 134.63037315387456
            mpm, kappa[3]: 134.6303731538745599647706740892823989656784647421358747607344141982859
            dpm, kappa[3]: 134.6303731538745599647706740892823989656784647421358747607344141982859
            gpm, kappa[3]: 134.6303731538745599647706740892823989656784647421358747607344141982858561
            apm, kappa[3]: [134.6303731538745599647706740892823989656784647421358747607344141982859 +/- 2.74e-68]

            fpm, kappa[4]: 1558.5454565440389
            mpm, kappa[4]: 1558.545456544038995783045323019281779995641370762966747063485750239534
            dpm, kappa[4]: 1558.545456544038995783045323019281779995641370762966747063485750239534
            gpm, kappa[4]: 1558.545456544038995783045323019281779995641370762966747063485750239534244
            apm, kappa[4]: [1558.545456544038995783045323019281779995641370762966747063485750239534 +/- 3.54e-67]





