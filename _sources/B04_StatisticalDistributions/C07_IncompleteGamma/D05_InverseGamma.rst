

.. |newpage| raw:: latex

   \newpage


.. |cr| raw:: latex

   \hspace{0.0mm}




|newpage|

.. _rst_dist_inverse_gamma: 

Inverse Gamma (Pearson Type V) distribution 
===============================================================================

The inverse gamma distribution is a continuous probability distribution with shape `a > 0`, scale `b > 0`, and the support interval `(0,+\infty)`. In some sources (including Wikipedia) `a` is called `\alpha`, and `b` is called `\beta`.

See also Wikipedia :cite:p:`WikipediaDis15`, MathWorld :cite:p:`WolframDis15`, BoostMath :cite:p:`BoostDis15`, :cite:t:`CharfunDis15`, :cite:t:`Witkovsky2001a`.


Examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local folder for `Python <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma.py>`__, and `C\# <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma.cs>`__. 




|cr|

.. _Ctx_InvgammaPdf:

.. method:: math53.inverse_gamma_pdf(a, b, x)

    Returns `\text{pdf}(x)`, the value of the probability density function (:ref:`Pdf <Dist_Pdf>`) of the inverse gamma distribution:

    .. math:: \text{pdf}(x) = \left(\frac{b}{x}\right)^a \frac{e^{-\frac{b}{x}}}{x\Gamma(a)}.

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; x = 0.6;
        >>> print('math53:', math53.inverse_gamma_pdf(a, b, x))
        >>> print(' dreal:', dreal.dist_inverse_gamma(a, b).pdf(x))
        >>> print('   fpm:', fpm.dist_inverse_gamma(a, b).pdf(x))
            math53: 1.3462694319778177
             dreal: 1.3462694319778161
               fpm: 1.34626943197782



|cr|

.. _Ctx_InvgammaCdf:

.. method:: math53.inverse_gamma_cdf(a, b, x)

    Returns `\text{cdf}(x)`, the value of the cumulative distribution function (:ref:`Cdf <Dist_Cdf>`) of the inverse gamma distribution:

    .. math:: \text{cdf}(x) = Q \left(a, -\frac{b}{x} \right).

    Here `Q(\cdot)` denotes the upper regularized incomplete gamma function (:ref:`RealGammaQ <rst_mpm_gamma_q>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; x = 0.6;;
        >>> print('math53:', math53.inverse_gamma_cdf(a, b, x))
        >>> print(' dreal:', dreal.dist_inverse_gamma(a, b).cdf(x))
        >>> print('   fpm:', fpm.dist_inverse_gamma(a, b).cdf(x))
            math53: 0.3989985687824245
             dreal: 0.3989985687824241
               fpm: 0.3989985687824244



|cr|

.. _Ctx_InvgammaQtf:

.. method:: math53.inverse_gamma_qtf(a, b, q)

    Returns `\text{qtf}(q)`, the value of the quantile function (:ref:`Qtf <Dist_Qtf>`) of the inverse gamma distribution:

    .. math:: \text{qtf}(q) =   \frac{b}{Q^{-1}(a, q)}.

    Here `Q^{-1}(\cdot)` denotes the inverse of the upper regularized incomplete gamma function (:ref:`RealGammaQInv <rst_mpm_real_gamma_q_inv>`).

    The following example shows the ``math53`` form of the syntax and the corresponding class-based form:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; q = 0.9;
        >>> print('math53:', math53.inverse_gamma_qtf(a, b, q))
        >>> print(' dreal:', dreal.dist_inverse_gamma(a, b).qtf(q))
        >>> print('   fpm:', fpm.dist_inverse_gamma(a, b).qtf(q))
            math53: 1.386636111050873
             dreal: 1.3866361110508736
               fpm: 1.3866361110508725




|cr|


.. py:class:: ctx.dist_inverse_gamma(a, b)

    Returns an instance of the ``dist_inverse_gamma`` class. An example:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> dist_inverse_gamma = mpm.dist_inverse_gamma(a=1.3, b=2.7) # create an inverse gamma distribution with shape parameter 1.3 and scale parameter 2.7
        >>> dist_inverse_gamma.pdf(x=4.6) # evaluate the pdf at x=4.6
            mpf('0.067374821078949113')




|newpage|

.. method:: dist_inverse_gamma.pdf(x)

    Returns `\text{pdf}_X(x)`, the probability density function (pdf) of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{pdf}_X(x) = \left(\frac{b}{x}\right)^a \frac{e^{-\frac{b}{x}}}{x\Gamma(a)}  .

    The following function from `D05_InverseGamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma.py>`__ produces a plot of the probability density function:

    .. code-block:: python

        def demo_manual_plot_pdf():
            print('<H2 Title="demo_manual_plot_pdf()">')
            gui_plot(ctx = dreal, target = 'pdf', a = [1, 2, 3], b = [1, 1.5, 2],  xlim = [0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma/dreal_dist_inverse_gamma_pdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; x = 0.6;; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).pdf(x)))
            fpm:  1.34626943197782
            mpm:  1.3462694319778168138915447918688861779770191955191806310897499621872151280727997
            dpm:  1.3462694319778168138915447918688861779770191955191806310897499621872151280727996
            gpm:  1.346269431977816813891544791868886177977019195519180631089749962187215128072799688
            apm: [1.346269431977816813891544791868886177977019195519180631089749962187215128072800 +/- 4.63e-79]
          sreal:  1.346269
          dreal:  1.34626943197782
          ereal:  1.3462694319778168142
          qreal:  1.34626943197781681389154479186889
          oreal:  1.3462694319778168138915447918688861779770191955191806310897499621872152
          mreal:  1.346269431977816813891544791868886177977019195519180631089749962187215128072802




|newpage|


.. method:: dist_inverse_gamma.cdf(x)

    Returns `\text{cdf}_X(x)`, the cumulative distribution function (cdf) of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{cdf}_X(x) = Q \left(a, -\frac{b}{x} \right).

    where  `Q(\cdot)` and  `Q^{-1}(\cdot)` denote the regularized gamma function and its functional inverse.


    The following function from `D05_InverseGamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma.py>`__ produces a plot of the cumulative distribution function:

    .. code-block:: python

        def demo_manual_plot_cdf():
            print('<H2 Title="demo_manual_plot_cdf()">')
            gui_plot(ctx = dreal, target = 'cdf', a = [1, 2, 3], b = [1, 1.5, 2],  xlim = [0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma/dreal_dist_inverse_gamma_cdf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python


        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; x = 0.6;; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).cdf(x)))
            fpm:  0.398998568782424
            mpm:  0.39899856878242439010894555102746390580286968091113484404224623370790978921753538
            dpm:  0.39899856878242439010894555102746390580286968091113484404224623370790978921753538
            gpm:  0.3989985687824243901089455510274639058028696809111348440422462337079097892175353801
            apm: [0.398998568782424390108945551027463905802869680911134844042246233707909789217535 +/- 8.04e-79]
          sreal:  0.3989986
          dreal:  0.398998568782424
          ereal:  0.39899856878242439016
          qreal:  0.398998568782424390108945551027464
          oreal:  0.39899856878242439010894555102746390580286968091113484404224623370790984
          mreal:  0.39899856878242439010894555102746390580286968091113484404224623370790978921753602





|newpage|

.. method:: dist_inverse_gamma.sf(x)

    Returns `\text{sf}_X(x)`, the survival function (sf) of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{sf}_X(x)  = P \left(a, -\frac{b}{x} \right).


    The following function from `D05_InverseGamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma.py>`__ produces a plot of the survival function:

    .. code-block:: python

        def demo_manual_plot_sf():
            print('<H2 Title="demo_manual_plot_sf()">')
            gui_plot(ctx = dreal, target = 'sf', a = [1, 2, 3], b = [1, 1.5, 2],  xlim = [0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma/dreal_dist_inverse_gamma_sf.*
        :width: 80 %


    An example with all supported contexts:

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; x = 0.6;; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).sf(x)))
            fpm:  0.601001431217576
            mpm:  0.60100143121757560989105444897253609419713031908886515595775376629209021078246462
            dpm:  0.60100143121757560989105444897253609419713031908886515595775376629209021078246462
            gpm:  0.6010014312175756098910544489725360941971303190888651559577537662920902107824646199
            apm: [0.601001431217575609891054448972536094197130319088865155957753766292090210782465 +/- 9.52e-79]
          sreal:  0.6010014
          dreal:  0.601001431217576
          ereal:  0.60100143121757560984
          qreal:  0.601001431217575609891054448972536
          oreal:  0.60100143121757560989105444897253609419713031908886515595775376629209016
          mreal:  0.60100143121757560989105444897253609419713031908886515595775376629209021078246398




|newpage|

.. method:: dist_inverse_gamma.hf(x)

    Returns `\text{hf}_X(x)`, the hazard function (hf) of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{hf}_X(x) = \frac{\text{pdf}_X(x)}{\text{sf}_X(x)} 


    The following function from `D05_InverseGamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma.py>`__ produces a plot of the hazard function:

    .. code-block:: python

        def demo_manual_plot_hf():
            print('<H2 Title="demo_manual_plot_hf()">')
            gui_plot(ctx = dreal, target = 'hf', a = [1, 2, 3], b = [1, 1.5, 2],  xlim = [0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma/dreal_dist_inverse_gamma_hf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; x = 0.6;; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).hf(x)))
            fpm:  2.24004363725124
            mpm:  2.2400436372512363507733995861003036586305914076856379492428374103959199742613197
            dpm:  2.2400436372512363507733995861003036586305914076856379492428374103959199742613196
            gpm:  2.240043637251236350773399586100303658630591407685637949242837410395919974261319728
            apm: [2.24004363725123635077339958610030365863059140768563794924283741039591997426132 +/- 2.59e-78]
          sreal:  2.240044
          dreal:  2.24004363725123
          ereal:  2.2400436372512363514
          qreal:  2.2400436372512363507733995861003
          oreal:  2.2400436372512363507733995861003036586305914076856379492428374103959203
          mreal:  2.240043637251236350773399586100303658630591407685637949242837410395919974261326




|newpage|

.. method:: dist_inverse_gamma.chf(x)

    Returns `\text{chf}_X(x)`, the cumulative hazard function (chf) of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{chf}_X(x) = -\log \left( \text{sf}_X(x) \right)


    The following function from `D05_InverseGamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma.py>`__ produces a plot of the cumulative hazard function:

    .. code-block:: python

        def demo_manual_plot_chf():
            print('<H2 Title="demo_manual_plot_chf()">')
            gui_plot(ctx = dreal, target = 'chf', a = [1, 2, 3], b = [1, 1.5, 2],  xlim = [0, 2])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma/dreal_dist_inverse_gamma_chf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: pycon

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; x = 0.6;; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).chf(x)))
            fpm:  0.509157963056128
            mpm:  0.5091579630561283639906187267830556065975241111154710319974413949220461716589733
            dpm:  0.50915796305612836399061872678305560659752411111547103199744139492204617165897329
            gpm:  0.5091579630561283639906187267830556065975241111154710319974413949220461716589733042
            apm: [0.50915796305612836399061872678305560659752411111547103199744139492204617165897 +/- 4.26e-78]
          sreal:  0.5091581
          dreal:  0.509157963056128
          ereal:  0.50915796305612836409
          qreal:  0.509157963056128363990618726783055
          oreal:  0.50915796305612836399061872678305560659752411111547103199744139492204625
          mreal:  0.50915796305612836399061872678305560659752411111547103199744139492204617165897438







|newpage|

.. method:: dist_inverse_gamma.qtf(q)

    Returns `\text{qtf}_X(x)`, the quantile function (qtf) of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{qtf}_X(q) =   \frac{b}{Q^{-1}(a, q)}.

    where  `Q(\cdot)` and  `Q^{-1}(\cdot)` denote the regularized gamma function and its functional inverse.


    The following function from `D05_InverseGamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma.py>`__ produces a plot of the quantile function:


    .. code-block:: python

        def demo_manual_plot_qtf():
            print('<H2 Title="demo_manual_plot_qtf()">')
            gui_plot(ctx = dreal, target = 'qtf', a = [1, 2, 3], b = [1, 1.5, 2],  xlim = [0, 1],  ylim = [0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma/dreal_dist_inverse_gamma_qtf.*
        :width: 80 %


    An example with all supported contexts:


    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).qtf(q)))
            fpm:  1.38663611105087
            mpm:  1.3866361110508722621441076744723127813385994880480832262410223849551745432005376
            dpm:  1.3866361110508722621441076744723127813385994880480832262410223849551745432005376
            gpm:  1.386636111050872262144107674472312781338599488048083226241022384955174543200537559
            apm: [1.3866361110508722621441076744723127813385994880480832262410223849551745432005376 +/- 4.92e-80]
          sreal:  1.386636
          dreal:  1.38663611105087
          ereal:  1.3866361110508722624
          qreal:  1.38663611105087226214410767447231
          oreal:  1.3866361110508722621441076744723127813385994880480832262410223849551746
          mreal:  1.3866361110508722621441076744723127813385994880480832262410223849551745432005388






|newpage|

.. method:: dist_inverse_gamma.isf(q)

    Returns `\text{isf}_X(q)`, the inverse survival function (isf) of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{isf}_X(q) =   \frac{b}{P^{-1}(a, q)}.


    The following function from `D05_InverseGamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma.py>`__ produces a plot of the inverse survival function:

    .. code-block:: python

        def demo_manual_plot_isf():
            print('<H2 Title="demo_manual_plot_isf()">')
            gui_plot(ctx = dreal, target = 'isf', a = [1, 2, 3], b = [1, 1.5, 2],  xlim = [0, 1],  ylim = [0, 10])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma/dreal_dist_inverse_gamma_isf.*
        :width: 80 %


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; q = 0.9; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).isf(q)))
            fpm:  0.381430320980106
            mpm:  0.38143032098010550526262091740104531507617337193755972878665645042887439536842632
            dpm:  0.38143032098010550526262091740104531507617337193755972878665645042887439536842632
            gpm:  0.3814303209801055052626209174010453150761733719375597287866564504288743953684263153
            apm: [0.38143032098010550526262091740104531507617337193755972878665645042887439536842631 +/- 6.39e-81]
          sreal:  0.3814303
          dreal:  0.381430320980106
          ereal:  0.38143032098010550528
          qreal:  0.381430320980105505262620917401045
          oreal:  0.38143032098010550526262091740104531507617337193755972878665645042887439
          mreal:  0.38143032098010550526262091740104531507617337193755972878665645042887439536842621





|newpage|

.. method:: dist_inverse_gamma.mode()

    Returns the mode of a random variable `X`, following an inverse gamma distribution. 

    .. math:: \text{mode}_X = \frac{b}{a + 1}.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).mode()))
            fpm:  0.509433962264151
            mpm:  0.50943396226415094339622641509433962264150943396226415094339622641509433962264151
            dpm:  0.50943396226415094339622641509433962264150943396226415094339622641509433962264151
            gpm:  0.5094339622641509433962264150943396226415094339622641509433962264150943396226415096
            apm: [0.50943396226415094339622641509433962264150943396226415094339622641509433962264151 +/- 4.11e-81]
          sreal:  0.5094339
          dreal:  0.509433962264151
          ereal:  0.50943396226415094336
          qreal:  0.50943396226415094339622641509434
          oreal:  0.50943396226415094339622641509433962264150943396226415094339622641509434
          mreal:  0.50943396226415094339622641509433962264150943396226415094339622641509433962264151



|cr|

.. method:: dist_inverse_gamma.median()

    Returns the median of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{median}_X = \text{qtf}_X(0.5)

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).median()))
            fpm:  0.679817386640181
            mpm:  0.67981738664018134864766923015754005068234919306298995740884651115153982991117466
            dpm:  0.67981738664018134864766923015754005068234919306298995740884651115153982991117465
            gpm:  0.6798173866401813486476692301575400506823491930629899574088465111515398299111746553
            apm: [0.67981738664018134864766923015754005068234919306298995740884651115153982991117465 +/- 7.11e-81]
          sreal:  0.6798174
          dreal:  0.679817386640181
          ereal:  0.67981738664018134859
          qreal:  0.67981738664018134864766923015754
          oreal:  0.67981738664018134864766923015754005068234919306298995740884651115153982
          mreal:  0.67981738664018134864766923015754005068234919306298995740884651115153982991117545



|cr|

.. method:: dist_inverse_gamma.mean()

    Returns the mean of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{mean}_X = \frac{b}{a - 1} \text{ for } a > 1, \text{ undefined otherwise}.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).mean()))
            fpm:  0.818181818181818
            mpm:  0.81818181818181818181818181818181818181818181818181818181818181818181818181818182
            dpm:  0.81818181818181818181818181818181818181818181818181818181818181818181818181818180
            gpm:  0.8181818181818181818181818181818181818181818181818181818181818181818181818181818204
            apm: [0.8181818181818181818181818181818181818181818181818181818181818181818181818181818 +/- 4.18e-80]
          sreal:  0.8181818
          dreal:  0.818181818181818
          ereal:  0.81818181818181818181
          qreal:  0.818181818181818181818181818181818
          oreal:  0.81818181818181818181818181818181818181818181818181818181818181818181819
          mreal:  0.81818181818181818181818181818181818181818181818181818181818181818181818181818182



|cr|

.. method:: dist_inverse_gamma.variance()

    Returns the variance of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{variance}_X = \frac{b^2}{(a - 1)^2 (a - 2)} \text{ for } a > 2, \text{ undefined otherwise}.

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).variance()))
            fpm:  0.291052820697089
            mpm:  0.29105282069708947179302910528206970894717930291052820697089471793029105282069709
            dpm:  0.29105282069708947179302910528206970894717930291052820697089471793029105282069712
            gpm:  0.2910528206970894717930291052820697089471793029105282069708947179302910528206970905
            apm: [0.2910528206970894717930291052820697089471793029105282069708947179302910528206971 +/- 8.37e-80]
          sreal:  0.2910528
          dreal:  0.29105282069709
          ereal:  0.29105282069708947174
          qreal:  0.29105282069708947179302910528207
          oreal:  0.29105282069708947179302910528206970894717930291052820697089471793029106
          mreal:  0.2910528206970894717930291052820697089471793029105282069708947179302910528206971



|cr|

.. method:: dist_inverse_gamma.stdev()

    Returns the standard deviation of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{stdev}_X = \sqrt{\frac{b^2}{(a - 1)^2 (a - 2)}} \text{ for } a > 2, \text{ undefined otherwise}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).stdev()))
            fpm:  0.539493114596553
            mpm:  0.53949311459655300386016939862876398411815635775223051603980940838047510261999071
            dpm:  0.53949311459655300386016939862876398411815635775223051603980940838047510261999074
            gpm:  0.5394931145965530038601693986287639841181563577522305160398094083804751026199907103
            apm: [0.5394931145965530038601693986287639841181563577522305160398094083804751026199907 +/- 7.71e-80]
          sreal:  0.5394931
          dreal:  0.539493114596553
          ereal:  0.53949311459655300383
          qreal:  0.539493114596553003860169398628764
          oreal:  0.53949311459655300386016939862876398411815635775223051603980940838047511
          mreal:  0.53949311459655300386016939862876398411815635775223051603980940838047510261999072



|cr|

.. method:: dist_inverse_gamma.skewness()

    Returns the skewness of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{skewness}_X = \frac{4 \sqrt{2(a - 2)}}{a - 3} \text{ for } a > 3, \text{ undefined otherwise}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).skewness()))
            fpm:  4.66638488864711
            mpm:  4.6663848886471080333888156530966594181843951627799767712161292417182974688156461
            dpm:  4.6663848886471080333888156530966594181843951627799767712161292417182974688156453
            gpm:  4.666384888647108033388815653096659418184395162779976771216129241718297468815646129
            apm: [4.66638488864710803338881565309665941818439516277997677121612924171829746881565 +/- 7.16e-78]
          sreal:  4.666384
          dreal:  4.66638488864711
          ereal:  4.6663848886471080328
          qreal:  4.66638488864710803338881565309666
          oreal:  4.6663848886471080333888156530966594181843951627799767712161292417182975
          mreal:  4.6663848886471080333888156530966594181843951627799767712161292417182974688156462


|cr|

.. method:: dist_inverse_gamma.kurtosis()

    Returns the kurtosis of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{kurtosis}_X = 3 +  \frac{6(5a - 11)}{(a - 3)(a - 4)} \text{ for } a > 4, \text{ undefined otherwise}    

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).kurtosis()))
            fpm:  164.538461538462
            mpm:  164.53846153846153846153846153846153846153846153846153846153846153846153846153846
            dpm:  164.53846153846153846153846153846153846153846153846153846153846153846153846153843
            gpm:  164.5384615384615384615384615384615384615384615384615384615384615384615384615384627
            apm: [164.538461538461538461538461538461538461538461538461538461538461538461538461538 +/- 5.69e-76]
          sreal:  164.5383
          dreal:  164.538461538462
          ereal:  164.53846153846153834
          qreal:  164.538461538461538461538461538462
          oreal:  164.53846153846153846153846153846153846153846153846153846153846153846154
          mreal:  164.53846153846153846153846153846153846153846153846153846153846153846153846153848


|cr|

.. method:: dist_inverse_gamma.kurtosis_excess()

    Returns the excess kurtosis of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{KurtosisExcess}_X =  \frac{6(5a - 11)}{(a - 3)(a - 4)} \text{ for } a > 4, \text{ undefined otherwise}    

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 10.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).kurtosis_excess()))
            fpm:  161.538461538462
            mpm:  161.53846153846153846153846153846153846153846153846153846153846153846153846153846
            dpm:  161.53846153846153846153846153846153846153846153846153846153846153846153846153843
            gpm:  161.5384615384615384615384615384615384615384615384615384615384615384615384615384627
            apm: [161.538461538461538461538461538461538461538461538461538461538461538461538461538 +/- 5.69e-76]
          sreal:  161.5383
          dreal:  161.538461538462
          ereal:  161.53846153846153834
          qreal:  161.538461538461538461538461538462
          oreal:  161.53846153846153846153846153846153846153846153846153846153846153846154
          mreal:  161.53846153846153846153846153846153846153846153846153846153846153846153846153848


|cr|

.. method:: dist_inverse_gamma.support_lower_endpoint()

    Returns the lower endpoint of the support of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{SupportLowerEndpoint}_X = 0

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; gui.setdps(60)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).support_lower_endpoint()))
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

.. method:: dist_inverse_gamma.support_upper_endpoint()

    Returns the upper endpoint of the support of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{SupportUpperEndpoint}_X =  \text{ctx.maxvalue()}

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).support_upper_endpoint()))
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

.. method:: dist_inverse_gamma.range_lower_endpoint()

    Returns the lower endpoint of the range of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{RangeLowerEndpoint}_X = -\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).range_lower_endpoint()))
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

.. method:: dist_inverse_gamma.range_upper_endpoint()

    Returns the upper endpoint of the range of a random variable `X`, following an inverse gamma distribution:

    .. math:: \text{RangeUpperEndpoint}_X = +\infty

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; gui.setdps(80)
        >>> for ctx in gui.ctxlist_dist: print(ctx.fmtname + ': ' + ctx.fmt(ctx.dist_inverse_gamma(a, b).range_upper_endpoint()))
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

.. method:: dist_inverse_gamma.c_x(t)

    Returns `C_X(t)`, the characteristic function of a random variable `X`, following an inverse gamma distribution:

    .. math:: C_X(t) = \frac{2(-i \beta t)^{\alpha /2}}{\Gamma(\alpha)} K_{\alpha}(\sqrt{-4 i \beta t}),

    where `K_n(\cdot)` denotes the modified Bessel function of the second kind.


    The following function from `D05_InverseGamma.py <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma.py>`__ produces a plot of the characteristic function:

    .. code-block:: python

        def demo_manual_plot_c_x():
            print('<H2 Title="demo_manual_plot_c_x()">')
            gui_plot(ctx = fpm, target = 'c_x', a = [15.0], b = [3.0], tlim = [-64, 64])
            print('</H2>')


    .. image:: ../../_static/B04_StatisticalDistributions/C07_IncompleteGamma/D05_InverseGamma/fpm_dist_inverse_gamma_c_x.*
        :width: 80 %

    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; t = 0.9; gui.setdps(30)
        >>> for ctx in gui.ctxlist_pm: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.dist_inverse_gamma(a, b).c_x(t)))
            fpm:  (0.702227624059627, 0.590235947385772)
            mpm:  (0.702227624059699141700088151844, 0.590235947385804022373918693498)
            dpm:  (0.702227624059699141700088151836, 0.590235947385804022373918693490)
            gpm:  (0.702227624059699141700088151843792, 0.590235947385804022373918693497278)
            apm: ([0.702227624059699141700088152 +/- 2.21e-28], [0.5902359473858040223739186935 +/- 5.45e-29])





|newpage|

.. method:: dist_inverse_gamma.m_x(t)

    The moment generating function does not exist.



|cr|

.. method:: dist_inverse_gamma.k_x(t, k = 0)

    The cumulant generating function does not exist.






|cr|

.. method:: dist_inverse_gamma.moments(k)

    Returns the first `j` raw moments, `\mu_j, j = 1 \ldots k`, of a random variable `X`, following an inverse gamma distribution. The rth moments only exists for `\alpha > r`.

    .. math:: \mu'_X(r) =  \frac{\beta^n}{(\alpha - 1) \cdots (\alpha - n)}


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         mu = ctx.dist_inverse_gamma(a, b).moments(i)
        ...         print(ctx.fmtname + ', mu['+ str(i) + ']:', mu[i])
        ...     print()
            fpm, mu[1]: 0.8181818181818185
            mpm, mu[1]: 0.8181818181818181818181818181818181818181818181818181818181818181818182
            dpm, mu[1]: 0.8181818181818181818181818181818181818181818181818181818181818181818183
            gpm, mu[1]: 0.8181818181818181818181818181818181818181818181818181818181818181818181785
            apm, mu[1]: [0.818181818181818181818181818181818181818181818181818181818181818181818 +/- 3.90e-70]

            fpm, mu[2]: 0.9604743083003957
            mpm, mu[2]: 0.9604743083003952569169960474308300395256916996047430830039525691699604
            dpm, mu[2]: 0.9604743083003952569169960474308300395256916996047430830039525691699609
            gpm, mu[2]: 0.9604743083003952569169960474308300395256916996047430830039525691699604413
            apm, mu[2]: [0.960474308300395256916996047430830039525691699604743083003952569169960 +/- 7.10e-70]

            fpm, mu[3]: 1.9948312557008219
            mpm, mu[3]: 1.994831255700820918212222560048647005168744299179081787777439951352995
            dpm, mu[3]: 1.994831255700820918212222560048647005168744299179081787777439951352995
            gpm, mu[3]: 1.994831255700820918212222560048647005168744299179081787777439951352994732
            apm, mu[3]: [1.994831255700820918212222560048647005168744299179081787777439951352995 +/- 6.16e-70]

            fpm, mu[4]: 17.95348130130741
            mpm, mu[4]: 17.95348130130738826391000304043782304651869869261173608999695956217695
            dpm, mu[4]: 17.95348130130738826391000304043782304651869869261173608999695956217695
            gpm, mu[4]: 17.95348130130738826391000304043782304651869869261173608999695956217695109
            apm, mu[4]: [17.9534813013073882639100030404378230465186986926117360899969595621770 +/- 5.31e-68]



|newpage|

.. method:: dist_inverse_gamma.cumulants(k)

    Returns the first `j` cumulants, `\kappa_j, j = 1 \ldots k`, of a random variable `X`, following an inverse gamma distribution. The cumulants are calculated from the moments.


    An example with all supported contexts:

    .. code-block:: python

        >>> from xlcalcnet import *
        >>> a = 4.3; b = 2.7; k=4; gui.setdps(70)
        >>> for i in range(1, k+1):
        ...     for ctx in gui.ctxlist_pm:
        ...         kappa = ctx.dist_inverse_gamma(a, b).cumulants(k)
        ...         print(ctx.fmtname + ', kappa['+ str(i) + ']:', kappa[i])
        ...     print()
            fpm, kappa[1]: 0.8181818181818185
            mpm, kappa[1]: 0.8181818181818181818181818181818181818181818181818181818181818181818182
            dpm, kappa[1]: 0.8181818181818181818181818181818181818181818181818181818181818181818183
            gpm, kappa[1]: 0.8181818181818181818181818181818181818181818181818181818181818181818181785
            apm, kappa[1]: [0.818181818181818181818181818181818181818181818181818181818181818181818 +/- 3.90e-70]

            fpm, kappa[2]: 0.2910528206970895
            mpm, kappa[2]: 0.291052820697089471793029105282069708947179302910528206970894717930291
            dpm, kappa[2]: 0.2910528206970894717930291052820697089471793029105282069708947179302913
            gpm, kappa[2]: 0.2910528206970894717930291052820697089471793029105282069708947179302910217
            apm, kappa[2]: [0.291052820697089471793029105282069708947179302910528206970894717930291 +/- 6.87e-70]

            fpm, kappa[3]: 0.7327203877688966
            mpm, kappa[3]: 0.73272038776889657234608725805276290364324859473979129027637831087346
            dpm, kappa[3]: 0.732720387768896572346087258052762903643248594739791290276378310873459
            gpm, kappa[3]: 0.7327203877688965723460872580527629036432485947397912902763783108734599719
            apm, kappa[3]: [0.73272038776889657234608725805276290364324859473979129027637831087346 +/- 2.15e-69]

            fpm, kappa[4]: 13.684204870387514
            mpm, kappa[4]: 13.68420487038749527405242013557037438622272573180044998638690718923754
            dpm, kappa[4]: 13.68420487038749527405242013557037438622272573180044998638690718923754
            gpm, kappa[4]: 13.68420487038749527405242013557037438622272573180044998638690718923754127
            apm, kappa[4]: [13.6842048703874952740524201355703743862227257318004499863869071892375 +/- 6.37e-68]








