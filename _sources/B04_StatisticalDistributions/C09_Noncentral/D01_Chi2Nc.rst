

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}






.. _rst_dist_chi2_nc: 

.. _rst_mpm_chi2_nc_pdf: 

.. _rst_mpm_chi2_nc_cdf: 


Noncentral `\chi^2` distribution 
-------------------------------------------------------------------------------

The noncentral chi-square distribution is a continuous probability distribution with degrees of freedom `n>0`, 
noncentrality parameter `\lambda_1`, and support interval `(0, \infty)`.

See also Wikipedia :cite:p:`WikipediaDis01`, MathWorld :cite:p:`WolframDis01`, :cite:t:`Patnaik1949`, :cite:t:`Penev2000`, :cite:t:`Wang1993`, :cite:t:`Winterbottom1979`, BoostMath :cite:p:`BoostDis01`, :cite:t:`CharfunDis01`, :cite:t:`Kerns2018`, R (Statistical System) :cite:p:`RDis01`, :cite:t:`Yu2011`.

Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2NC.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2NC.cs>`__. 



|cr|

.. _Ctx_Chi2NcPdf:

.. method:: math53.chi2_nc_pdf(n, lambda1, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the noncentral chi-squared distribution:


    .. math:: \text{pdf}(x) = f_{\chi^2}\left(n, x; \lambda_1\right)  =\frac {1}{2}e^{-(x+\lambda )/2} \left(\frac {x}{\lambda } \right)^{k/4-1/2} I_{k/2-1}({\sqrt {\lambda x}})
       :label: chi2_nc_pdf_bessel

    where `I_{k}(y)` is a modified Bessel function of the first kind of order `k`. 


    Alternatively, the pdf can be written in a form which shows the relationship to the central distribution more clearly:

    .. math:: \text{pdf}(x) = f_{\chi^2}\left(n, x; \lambda_1\right) = f_{\chi^2}(x, n) \times e^{-\lambda_1/2}  \times  {}_0F_1 \left(-; \frac{n}{2}; \frac{x \lambda_1}{4}\right).
       :label: chi2_nc_pdf_hyper

    Here `f_{\chi^2}(\cdot)` is the PDF of the central chi-square distribution, and `{}_0F_1(\cdot)` is the  confluent hypergeometric limit function. 

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; x = 8.6
        >>> print('math53:', math53.chi2_pdf(nu, x))
        >>> print(' dreal:', dreal.dist_chi2_nc(nu, lambda1).pdf(x))
        >>> print('   fpm:', fpm.dist_chi2_nc(nu, lambda1).pdf(x))
            math53: 0.09664208983223242
             dreal: 0.09664208983223248
               fpm: 0.09664208983223241



|cr|

.. _Ctx_Chi2NcCdf:

.. method:: math53.chi2_nc_cdf(n, lambda1, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the noncentral chi-squared distribution:

    .. math:: \text{cdf}(x) = F_{\chi^2}\left(n, x; \lambda\right) =  \int_{0}^{x} f_{\chi^2}\left(n, x; \lambda_1\right)  \mathrm{d}t.


    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; x = 8.6
        >>> print('math53:', math53.arcsine_cdf(a,b,x))
        >>> print('math53:', math53.chi2_cdf(nu, x))
        >>> print(' dreal:', dreal.dist_chi2_nc(nu, lambda1).cdf(x))
            math53: 0.42956189260589595
             dreal: 0.42956189260589595
               fpm: 0.42956189260589606



|cr|

.. _Ctx_Chi2NcQtf:

.. method:: math53.chi2_nc_qtf(n, lambda1, q)

    where ``Ctx`` is ``Math53`` or ``CtxBoost``.

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the noncentral chi-squared distribution:

    There is no known closed exact form for `\text{qtf}(q)`. The default method is to call the function provided by Boost. 

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; q = 0.9;
        >>> print('math53:', math53.chi2_qtf(nu, q))
        >>> print(' dreal:', dreal.dist_chi2_nc(nu, lambda1).qtf(q))
        >>> print('   fpm:', fpm.dist_chi2_nc(nu, lambda1).qtf(q))
            math53: 15.987179172105265
             dreal: 15.987179172105261
               fpm: 15.987179172105261




|cr|



.. py:class:: ctx.dist_chi2_nc_nc(n, lambda1)

    Returns an instance of the ``dist_chi2_nc_nc`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_chi2_nc_nc = mpm.dist_chi2_nc_nc(n=10, lambda1=5) # create a non-central chi-squared distribution with 10 degrees of freedom and non-centrality parameter 5
        >>> dist_chi2_nc_nc.pdf(x=8.6) # evaluate the pdf at x=8.6
            mpf('0.096642089832232408')






|newpage|

.. method:: dist_chi2_nc.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following a non-central chi-squared distribution:

    .. math:: \text{pdf}_X(x) = f_{\chi^2}\left(n, x; \lambda\right) = e^{-\lambda/2} f_{\chi^2}(n, x)  {}_0F_1 \left(-; \frac{n}{2}; \frac{x \lambda}{4}\right),

    Here `f_{\chi^2}(\cdot)` and `F_{\chi^2}(\cdot)` are the PDF and CDF, respectively, of the central chi-square distribution, and   `{}_0F_1(\cdot)` is the  confluent hypergeometric limit function.


    The following function from `D01_Chi2Nc.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc/dreal_dist_chi2_nc_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).pdf(x)))
            fpm:  0.00012501307474004
            mpm:  0.000125013074740039889898784950259881597180754895399832321274833573773866579160553617608675604
            dpm:  0.000125013074740039889898784950259881597180754895399832321274833573773866579160553617608675604
            gpm:  0.00012501307474003988989878495025988159718075489539983232127483357377386657916055361760867560421
            apm: [0.00012501307474003988989878495025988159718075489539983232127483357377386657916055361760867560 +/- 5.03e-93]
          sreal:  0.0001250131
          dreal:  0.00012501307474004
          ereal:  0.00012501307474003988993
          qreal:  0.000125013074740039889898784950259882
          oreal:  0.00012501307474003988989878495025988159718075489539983232127483357377386657
          mreal:  0.000125013074740039889898784950259881597180754895399832321274833573773866579160553617608675599



|newpage|


.. method:: dist_chi2_nc.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following a non-central chi-squared distribution:
	
    .. math:: \text{cdf}_X(x) = \int_{0}^{x} \text{pdf}_X(x) \mathrm{d} t = F_{\chi^2}\left(n, x; \lambda\right) =  e^{-\lambda/2} \sum_{j=0}^\infty {\frac{(\lambda /2)^j}{j!} F_{\chi^2}\left(n+2+j, x\right) },

    Here `f_{\chi^2}(\cdot)` and `F_{\chi^2}(\cdot)` are the PDF and CDF, respectively, of the central chi-square distribution, and   `{}_0F_1(\cdot)` is the  confluent hypergeometric limit function.


    The following function from `D01_Chi2Nc.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc/dreal_dist_chi2_nc_cdf.*
        :width: 80 %



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).cdf(x)))
            fpm:  1.578504054166E-05
            mpm:  0.000015785040541659962956264910086367795690452626541268332929397694923682680688629280885001904
            dpm:  0.000015785040541659962956264910086367795690452626541268332929397694923682680688629280885001904
            gpm:  1.5785040541659962956264910086367795690452626541268332929397694923682680688629280885001904e-05
            apm: [1.57850405416599629562649100863677956904526265412683329293976949236826806886292808850019040e-5 +/- 5.24e-95]
          sreal:  1.578504E-05
          dreal:  1.578504054166E-05
          ereal:  1.5785040541659962962e-05
          qreal:  1.57850405416599629562649100863678e-05
          oreal:  1.578504054165996295626491008636779569045262654126833292939769492368268e-05
          mreal:  1.57850405416599629562649100863677956904526265412683329293976949236826806886292808850019034E-05




|newpage|

.. method:: dist_chi2_nc.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following a non-central chi-squared distribution:

    .. math:: \text{sf}_X(x) = 1 - \text{cdf}_X(x) = \int_{x}^{\infty} \text{pdf}_X(x) \mathrm{d} t.


    The following function from `D01_Chi2Nc.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc/dreal_dist_chi2_nc_sf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).sf(x)))
            fpm:  0.999984214959458
            mpm:  0.999984214959458340037043735089913632204309547373458731667070602305076317319311370719114998
            dpm:  0.999984214959458340037043735089913632204309547373458731667070602305076317319311370719114998
            gpm:  0.99998421495945834003704373508991363220430954737345873166707060230507631731931137071911499798
            apm: [0.999984214959458340037043735089913632204309547373458731667070602305076317319311370719114998 +/- 1.44e-91]
          sreal:  0.9999842
          dreal:  0.999984214959458
          ereal:  0.99998421495945834025
          qreal:  0.999984214959458340037043735089913
          oreal:  0.9999842149594583400370437350899136322043095473734587316670706023050763
          mreal:  0.999984214959458340037043735089913632204309547373458731667070602305076317319311370719114999




|newpage|

.. method:: dist_chi2_nc.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following a non-central chi-squared distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D01_Chi2Nc.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc/dreal_dist_chi2_nc_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).hf(x)))
            fpm:  0.000125015048107643
            mpm:  0.000125015048107642586607647216794614166520044079379925361386092770426069804698713734060581366
            dpm:  0.000125015048107642586607647216794614166520044079379925361386092770426069804698713734060581366
            gpm:  0.00012501504810764258660764721679461416652004407937992536138609277042606980469871373406058136627
            apm: [0.00012501504810764258660764721679461416652004407937992536138609277042606980469871373406058137 +/- 4.14e-93]
          sreal:  0.0001250151
          dreal:  0.000125015048107643
          ereal:  0.00012501504810764258661
          qreal:  0.000125015048107642586607647216794614
          oreal:  0.0001250150481076425866076472167946141665200440793799253613860927704260698
          mreal:  0.000125015048107642586607647216794614166520044079379925361386092770426069804698713734060581361



|newpage|

.. method:: dist_chi2_nc.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following a non-central chi-squared distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D01_Chi2Nc.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', n = [3, 5, 7], xlim = [0.0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc/dreal_dist_chi2_nc_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; x = 0.6; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).chf(x)))
            fpm:  0.830329152675018
            mpm:  0.830329152675017855146128615132367527345735010448260194092772216705045730169336912617352744
            dpm:  0.830329152675017855146128615132367527345735010448260194092772216705045730169336912617352747
            gpm:  0.83032915267501785514612861513236752734573501044826019409277221670504573016933691261735274369
            apm: [0.83032915267501785514612861513236752734573501044826019409277221670504573016933691261735274 +/- 5.02e-90]
          sreal:  0.8303293
          dreal:  0.830329152675018
          ereal:  0.83032915267501785527
          qreal:  0.830329152675017855146128615132367
          oreal:  0.83032915267501785514612861513236752734573501044826019409277221670504571
          mreal:  0.830329152675017855146128615132367527345735010448260194092772216705045730169336912617352745







|newpage|

.. method:: dist_chi2_nc.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following a non-central chi-squared distribution:

    There is no known closed form for the quantile function `\text{cdf}^{-1}_X(q)`: It is computed with Newton iterations
    where the starting values are from a central chi-square approximation.


    The following function from `D01_Chi2Nc.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc.py>`__ produces a plot of the quantile function:

    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc/dreal_dist_chi2_nc_qtf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).qtf(q)))
            fpm:  15.9871791721053
            mpm:  15.9871791721052608750711644214519194170902956290429825111562007075827789544262884625822006
            dpm:  15.9871791721052608750711644214519194170902956290429825111562007075827789544262884625822006
            gpm:  15.9871791721052608750711644214519194170902956290429825111562007075827789544262884625822006
            apm: [15.9871791721052608750711644214519194170902956290429825111562007075827789544262884625822006 +/- 2.18e-90]
          sreal:  15.98718
          dreal:  15.9871791721053
          ereal:  15.987179172105260874
          qreal:  15.9871791721052608750711644214519
          oreal:  15.987179172105260875071164421451919417090295629042982511156200707582779
          mreal:  15.9871791721052608750711644214519194170902956290429825111562007075827789544262884625822006





|newpage|

.. method:: dist_chi2_nc.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following a non-central chi-squared distribution:

    .. math:: \text{isf}_X(q) = \text{qtf}_X(1-q) = \text{cdf}^{-1}_X(1-q).


    The following function from `D01_Chi2Nc.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', n = [3, 5, 7], xlim = [0.0, 1])
            print('</H2>')



    .. image:: ../../_static/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc/dreal_dist_chi2_nc_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; q = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).isf(q)))
            fpm:  4.86518205192533
            mpm:  4.86518205192532900277497737635182234915465637368650788583150634982011024994414444614301109
            dpm:  4.86518205192532900277497737635182234915465637368650788583150634982011024994414444614301110
            gpm:  4.8651820519253290027749773763518223491546563736865078858315063498201102499441444461430111003
            apm: [4.86518205192532900277497737635182234915465637368650788583150634982011024994414444614301110 +/- 1.68e-90]
          sreal:  4.865182
          dreal:  4.86518205192533
          ereal:  4.8651820519253290015
          qreal:  4.86518205192532900277497737635182
          oreal:  4.8651820519253290027749773763518223491546563736865078858315063498201104
          mreal:  4.8651820519253290027749773763518223491546563736865078858315063498201102499441444461430111





|newpage|

.. method:: dist_chi2_nc.mode()

    Returns the mode of a random variable `X`, following a chi-squared distribution. Since the chi-squared distribution is skewed, the mode is unique:

    .. math:: \text{mode}_X = n - 2 \quad \text{for } n > 2


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).mode()))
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

.. method:: dist_chi2_nc.median()

    Returns the median of a random variable `X`, following a chi-squared distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).median()))
            fpm:  9.34181776559197
            mpm:  9.34181776559196744062535011615030294243997103270835353383915664508178891561410469993382009
            dpm:  9.34181776559196744062535011615030294243997103270835353383915664508178891561410469993382010
            gpm:  9.3418177655919674406253501161503029424399710327083535338391566450817889156141046999338201009
            apm: [9.34181776559196744062535011615030294243997103270835353383915664508178891561410469993382010 +/- 3.00e-90]
          sreal:  9.341818
          dreal:  9.34181776559197
          ereal:  9.3418177655919674403
          qreal:  9.3418177655919674406253501161503
          oreal:  9.341817765591967440625350116150302942439971032708353533839156645081789
          mreal:  9.34181776559196744062535011615030294243997103270835353383915664508178891561410469993382009



|cr|

.. method:: dist_chi2_nc.mean()

    Returns the mean of a random variable `X`, following a chi-squared distribution:

    .. math:: \text{mean}_X = n


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(90)
        >>> ffor ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).mean()))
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

.. method:: dist_chi2_nc.variance()

    Returns the variance of a random variable `X`, following a chi-squared distribution:

    .. math:: \text{variance}_X = 2n


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).variance()))
        fpm:  20
        mpm:  20.0
        dpm:  20
        gpm:  20.0
        apm:  20.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
      sreal:  20
      dreal:  20
      ereal:  20
      qreal:  20
      oreal:  20
      mreal:  20



|cr|

.. method:: dist_chi2_nc.stdev()

    Returns the standard deviation of a random variable `X`, following a chi-squared distribution:

    .. math:: \text{stdev}_X = \sqrt{2n}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).stdev()))
            fpm:  4.47213595499958
            mpm:  4.47213595499957939281834733746255247088123671922305144854179449082104185127560979882882882
            dpm:  4.47213595499957939281834733746255247088123671922305144854179449082104185127560979882882882
            gpm:  4.4721359549995793928183473374625524708812367192230514485417944908210418512756097988288288165
            apm: [4.47213595499957939281834733746255247088123671922305144854179449082104185127560979882882882 +/- 4.53e-90]
          sreal:  4.472136
          dreal:  4.47213595499958
          ereal:  4.4721359549995793928
          qreal:  4.47213595499957939281834733746255
          oreal:  4.4721359549995793928183473374625524708812367192230514485417944908210418
          mreal:  4.47213595499957939281834733746255247088123671922305144854179449082104185127560979882882881



|cr|

.. method:: dist_chi2_nc.skewness()

    Returns the skewness of a random variable `X`, following a chi-squared distribution:

    .. math:: \text{skewness}_X = \sqrt{\frac{8}{n}}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).skewness()))
            fpm:  0.894427190999916
            mpm:  0.894427190999915878563669467492510494176247343844610289708358898164208370255121959765765763
            dpm:  0.894427190999915878563669467492510494176247343844610289708358898164208370255121959765765763
            gpm:  0.89442719099991587856366946749251049417624734384461028970835889816420837025512195976576576332
            apm: [0.894427190999915878563669467492510494176247343844610289708358898164208370255121959765765763 +/- 5.07e-91]
          sreal:  0.8944272
          dreal:  0.894427190999916
          ereal:  0.89442719099991587855
          qreal:  0.894427190999915878563669467492511
          oreal:  0.89442719099991587856366946749251049417624734384461028970835889816420837
          mreal:  0.894427190999915878563669467492510494176247343844610289708358898164208370255121959765765764


|cr|

.. method:: dist_chi2_nc.kurtosis()

    Returns the kurtosis of a random variable `X`, following a chi-squared distribution:

    .. math:: \text{kurtosis}_X = 3 + \frac{12}{n}



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).kurtosis()))
            fpm:  4.2
            mpm:  4.2
            dpm:  4.2
            gpm:  4.2000000000000000000000000000000000000000000000000000000000000000000000000000000000000000004
            apm: [4.20000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.82e-90]
          sreal:  4.2
          dreal:  4.2
          ereal:  4.1999999999999999998
          qreal:  4.2
          oreal:  4.2
          mreal:  4.2


|cr|

.. method:: dist_chi2_nc.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following a chi-squared distribution:

    .. math:: \text{KurtosisExcess}_X =  \frac{12}{n}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).kurtosis_excess()))
            fpm:  1.2
            mpm:  1.2
            dpm:  1.2
            gpm:  1.1999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
            apm: [1.20000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 3.44e-91]
          sreal:  1.2
          dreal:  1.2
          ereal:  1.2
          qreal:  1.2
          oreal:  1.2
          mreal:  1.2


|cr|

.. method:: dist_chi2_nc.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following a chi-squared distribution:

    .. math:: \text{SupportLowerEndpoint}_X = 0



    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(90)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).support_lower_endpoint()))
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

.. method:: dist_chi2_nc.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following a chi-squared distribution:

    .. math:: \text{SupportUpperEndpoint}_X = \text{ctx.maxvalue()}


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).support_upper_endpoint()))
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

.. method:: dist_chi2_nc.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following a chi-squared distribution:

    .. math:: \text{RangeLowerEndpoint}_X = 0


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).range_lower_endpoint()))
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

.. method:: dist_chi2_nc.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following a chi-squared distribution:

    .. math:: \text{RangeUpperEndpoint}_X =  +\infty


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).range_upper_endpoint()))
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

.. method:: dist_chi2_nc.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following a non-central chi-squared distribution:

    .. math:: C_X(t) = \exp \left(\frac{i \lambda t}{1-2it}\right)  (1-2it)^{-n/2}.


    The following function from `D01_Chi2Nc.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', n = [120], tlim = [-0.25, 0.25])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc/fpm_dist_chi2_nc_c_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; t = 0.9; gui.setdps(40)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_chi2_nc(nu, lambda1).c_x(t)))
            fpm:  (0.0153888479974604, -0.0222019743885666)
            mpm:  (0.01538884799746036478685818835450720651358, -0.02220197438856664100873033559928872786776)
            dpm:  (0.01538884799746036478685818835450720651364, -0.02220197438856664100873033559928872786774)
            gpm:  (0.0153888479974603647868581883545072065135815, -0.0222019743885666410087303355992887278677588)
            apm: ([0.01538884799746036478685818835450720651358 +/- 4.56e-42], [-0.02220197438856664100873033559928872786776 +/- 4.41e-42])




|newpage|

.. method:: dist_chi2_nc.m_x(t)

    Returns `M_X(t)`, the moment generating function of a random variable `X`, following a non-central chi-squared distribution:

    .. math:: M_X(t) = \exp \left(\frac{\lambda t}{1-2t}\right)  (1-2t)^{-n/2}, \quad t \in \left(-\infty, \tfrac{1}{2}\right),


    The following function from `D01_Chi2Nc.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc.py>`__ produces a plot of the moment generating function:

    .. code-block:: python

        def demo_manual_plot_m_x():
            print('<H2 Title="demo_manual_plot_m_x()">')
            gui_plot(ctx = fpm, target = 'm_x', n = [3, 5, 7], tlim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc/fpm_dist_chi2_nc_m_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 0; b = 1; t = 0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(a, b).m_x(t)))
        fpm:  -3.0517578125
        mpm:  -3.0517578125
        dpm:  -3.0517578125
        gpm:  -3.051757812499999999999999999999999999999999999999999999999999999999999999999999999999999998
        apm: [-3.05175781250000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 7.74e-90]




|newpage|

.. method:: dist_chi2_nc.k_x(t, k = 0)

    Returns `K_X(t)`, the cumulant generating function, and its `j^{\text{th}}` derivatives, `K_X^{(j)}(t), j = 1 \ldots k`, 
    of a random variable `X`, following a non-central chi-squared distribution:

    .. math:: K_X(t) = -\frac{n}{2} \log(1-2t) + \frac{\lambda t}{1-2t}, \quad t \in \left(-\infty, \tfrac{1}{2}\right),

    .. math:: K_X^{(j)}(t) = \frac{2^{j-1}(j-1)!}{(1-2t)^j} \left[n + \frac{\lambda j}{1-2t}   \right].  


    The following function from `D01_Chi2Nc.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc  .py>`__ produces a plot of the cumulant generating function:

    .. code-block:: python

        def demo_manual_plot_k_x():
            print('<H2 Title="demo_manual_plot_k_x()">')
            gui_plot(ctx = fpm, target = 'k_x', n = [3, 5, 7], klim = [-2, 0.1])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C09_Noncentral/D01_Chi2Nc/fpm_dist_chi2_nc_k_x.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; t = -0.9; gui.setdps(90)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_chi2_nc(nu, lambda1).k_x(t)))
            fpm:  -5.14809708590579
            mpm:  -5.14809708590579119960912765837584329093491754836799360333711133978397248507053109381693974
            dpm:  -5.14809708590579119960912765837584329093491754836799360333711133978397248507053109381693975
            gpm:  -5.1480970859057911996091276583758432909349175483679936033371113397839724850705310938169397373
            apm: [-5.14809708590579119960912765837584329093491754836799360333711133978397248507053109381693974 +/- 6.21e-90]





|newpage|

.. method:: dist_chi2_nc.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following a non-central chi-squared distribution: the moments are calculated from the cumulants.


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_chi2_nc(nu, lambda1).moments(k)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 10.0
            mpm, mu[1]: 10.0
            dpm, mu[1]: 10
            gpm, mu[1]: 10.0
            apm, mu[1]: 10.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[2]: 120.0
            mpm, mu[2]: 120.0
            dpm, mu[2]: 120
            gpm, mu[2]: 120.0
            apm, mu[2]: 120.000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[3]: 1680.0
            mpm, mu[3]: 1680.0
            dpm, mu[3]: 1680
            gpm, mu[3]: 1680.0
            apm, mu[3]: 1680.00000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, mu[4]: 26880.0
            mpm, mu[4]: 26880.0
            dpm, mu[4]: 26880
            gpm, mu[4]: 26880.0
            apm, mu[4]: 26880.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000



|newpage|

.. method:: dist_chi2_nc.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following a non-central chi-squared distribution:

    .. math:: \kappa_{r} = 2^{r-1} (r-1)! (n+r\lambda)


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> nu = 10; k=4; gui.setdps(90)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_chi2_nc(nu, lambda1).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 10.0
            mpm, kappa[1]: 10.0
            dpm, kappa[1]: 10
            gpm, kappa[1]: 10.0
            apm, kappa[1]: 10.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[2]: 20.0
            mpm, kappa[2]: 20.0
            dpm, kappa[2]: 20.0
            gpm, kappa[2]: 20.0
            apm, kappa[2]: 20.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[3]: 80.0
            mpm, kappa[3]: 80.0
            dpm, kappa[3]: 80.0
            gpm, kappa[3]: 80.0
            apm, kappa[3]: 80.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

            fpm, kappa[4]: 480.0
            mpm, kappa[4]: 480.0
            dpm, kappa[4]: 480.0
            gpm, kappa[4]: 480.0
            apm, kappa[4]: 480.000000000000000000000000000000000000000000000000000000000000000000000000000000000000000





|newpage|

Additional information
..........................



The following recurrence relations hold for the pdf and CDF (see :cite:t:`Cohen1988`):

.. math:: f_{\chi^2}\left(n+4,x;\lambda\right)  = \frac{x \cdot f_{\chi^2}\left(n,x;\lambda\right) - n \cdot f_{\chi^2}\left(n+2,x;\lambda\right) }{\lambda} 

.. math:: F_{\chi^2}\left(n,x;\lambda\right)  - F_{\chi^2}\left(n+2,x;\lambda\right) = 2f_{\chi^2}\left(n+2,x;\lambda\right)

.. math:: F_{\chi^2}\left(n,x;\lambda\right)  - F_{\chi^2}\left(n-2,x;\lambda\right) = 2 \frac{\partial}{\partial \lambda} F_{\chi^2}\left(n-2,x;\lambda\right)








**Approximations**


.. method:: ctx.chi_squared_nc_gp(x, n, lambda, results='cdf')

    where ``ctx`` is ``fpm``, ``mpm``, ``ipm``, ``dec``, ``gmp`` or ``apm``.


    Calculates the pdf, cdf and sf from the characteristic function using the procedure of Gil-Pelaez (see  :ref:`gil_pelaez_pdf() <rst_gil_pelaez_pdf>` and  :ref:`gil_pelaez_cdf() <rst_gil_pelaez_cdf>`).




.. method:: ctx.chi_squared_nc_ecf(x, f, lambda1, results='cdf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Edgeworth approximation to the pdf, cdf and sf.




.. method:: ctx.chi_squared_nc_ecf_inv(q, f, lambda1, results='qtf')

    where ``ctx`` is ``ipm``, ``dec``, ``mpm``, or ``gmp``.

    Calculates the Cornish-Fisher approximation to the qtf and isf.





.. method:: ctx.chi_squared_nc_spa(x, n, lambda, results='cdf')

    where ``ctx`` is ``fpm``, ``mpm``, ``ipm``, ``dec``, ``gmp`` or ``apm``.

    Calculates the Luggannini-Rice saddlepoint approximation of the pdf.


    The solution `\hat{s}(x)` of the saddlepoint equation `K_X^{(1)}(\hat{s}(x))=x`, of a random variable `X`, following a non-central chi-squared distribution is given by:

    .. math:: \hat{s}(x) = -\frac{1}{4x} \left[n-2x+\sqrt{n^2+4x\lambda} \right], \quad x>0



    .. code-block:: python
        
        def NonCentralChi2_SPA2(self, n0, x0, lambda0_):
            n = iv.mpf(n0)
            x = iv.mpf(x0)
            lambda_ = iv.mpf(lambda0_)
            s = -(1 / (4 * x)) * (n - 2 * x + iv.sqrt(n * n + 4 * x * lambda_))
            Order = 18
            kderiv = iv.matrix(Order+2, 1)
            for j in range(0, Order+1):     
                kderiv[j] = self.NonCentralChi2_CGF_Derivative(s, n, lambda_, j)

            LeftTail, RightTail = self.LugannaniRice(Order, kderiv, s)
            return LeftTail, RightTail
        
    The following code tests the procedure

    
    .. code-block:: python

        def LugannaniRiceDemo(self):
            nu = 40.0
            x = 61.0
            nc = 70.0
            LeftTail, RightTail = self.NonCentralChi2_SPA2(nu, x, nc)
            print("LeftTail:  ", LeftTail)
            print("RightTail: ", RightTail)





.. method:: ctx.chi_squared_nc_spa_inv(x, n, lambda, results='qtf')

    where ``ctx`` is ``fpm``, ``mpm``, ``ipm``, ``dec``, ``gmp`` or ``apm``.

    Calculates the inverse Jensen saddlepoint approximation of the qtf and isf.


