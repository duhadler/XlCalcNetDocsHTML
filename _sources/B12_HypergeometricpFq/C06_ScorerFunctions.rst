

.. |newpage| raw:: latex

   \newpage


.. |br| raw:: html

   <br />






|newpage|

Scorer functions
===============================================================================



Scorer function `\mathrm{Gi}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.scorer_gi(x)

    Returns the Scorer function Gi, which gives a particular solution to the inhomogeneous Airy differential equation `f''(x) - x f(x) = 1/\pi`. 

    See also: MathWorld :cite:p:`WolframFun1050`, Wikipedia :cite:p:`WikipediaFun1050`, :cite:t:`Ehrhardt2018` (3.1.7.7), NIST :cite:p:`DLMFun1050`, Mpmath :cite:p:`MpmathFun1050`.


    The Scorer function Gi is  defined as

    .. math::   \text{Gi}(x) = \frac{1}{\pi} \int_0^\infty \sin \left(xt - \frac{1}{3}t^3 \right) \mathrm{d}t.


    Another particular solution is given by the Scorer Hi-function. The two functions are related as `\mathrm{Gi}(z) + \mathrm{Hi}(z) = \mathrm{Bi}(z)`.


    We also have 

    .. math :: \text{Gi}(z) = \tfrac{1}{3} \text{Bi}(z) - \frac{ z^2}{2\pi}  \:   {}_1F_2\left(1; \tfrac{4}{3}, \tfrac{5}{3}; \tfrac{1}{9}z^3  \right)





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.scorer_gi(x)))
        fpm:  -0.273667592120899
        mpm:  -0.273667592120898505409843354191364219849686468823693187078191420319518031028221704964416638
        dpm:  -0.273667592120898505409843354191364219849686468823693187078191420319518031028221704964416638
        gpm:  -0.27366759212089850540984335419136421984968646882369318707819142031951803102822170496441663798
        apm: [-0.27366759212089850540984335419136421984968646882369318707819142031951803102822170496442 +/- 4.09e-87]
     math53:  -0.273667592120898
     sflint:  -0.2736675
     dflint:  -0.273667592120899
     eflint:  -0.27366759212089850536
     qflint:  -0.273667592120898505409843354191364
     oflint:  -0.27366759212089850540984335419136421984968646882369318707819142031951803
     mflint:  -0.273667592120898505409843354191364219849686468823693187078191420319518031028221704964416637
     aflint: [-0.27366759212089850540984335419136421984968646882369318707819142031951803102822170496442 +/- 5.53e-87]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1+2j; gui.setdps(50)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.scorer_gi(x)))
        fpm:  (-4.48582385946747, 16.8336667056)
        mpm:  (-4.485823859467471947744004876430862155400066370501, 16.833666705599989721407836989435215853470944949922)
    cmath53:  (-4.48582385894864, 16.8336667051578)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.scorer_gi(x))))
        fpm:  -4.48582385946747
        mpm:  -4.48582385946747194774400487643086215540006637050117417148241113997163932727066920647249176
        dpm:  -4.48582385946747194774400487643086215540006637050117417148241113997163932727066920647249176
        gpm:  -4.4858238594674719477440048764308621554000663705011741714824111399716393272706692064724917605
        apm: [-4.48582385946747194774400487643086215540006637050117417148241113997163932727066920647249 +/- 5.96e-87]
    cmath53:  -4.48582385894864
    sflintc:  -4.48582
    dflintc:  -4.48582385946747
    eflintc:  -4.4858238594674719442
    qflintc:  -4.48582385946747194774400487643085
    oflintc:  -4.4858238594674719477440048764308621554000663705011741714824111399716393
    mflintc:  -4.48582385946747194774400487643086215540006637050117417148241113997163932727066920647249172
    aflintc: [-4.4858238594674719477440048764308621554000663705011741714824111399716393272706692064725 +/- 2.21e-86]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.scorer_gi(x))))
        fpm:  16.8336667056
        mpm:  16.8336667055999897214078369894352158534709449499218755548125821099769694933695143303828527
        dpm:  16.8336667055999897214078369894352158534709449499218755548125821099769694933695143303828527
        gpm:  16.833666705599989721407836989435215853470944949921875554812582109976969493369514330382852699
        apm: [16.83366670559998972140783698943521585347094494992187555481258210997696949336951433038285 +/- 6.88e-87]
    cmath53:  16.8336667051578
    sflintc:  16.83367
    dflintc:  16.8336667056
    eflintc:  16.833666705599989722
    qflintc:  16.8336667055999897214078369894352
    oflintc:  16.833666705599989721407836989435215853470944949921875554812582109976969
    mflintc:  16.8336667055999897214078369894352158534709449499218755548125821099769694933695143303828526
    aflintc: [16.8336667055999897214078369894352158534709449499218755548125821099769694933695143303829 +/- 6.12e-86]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C06_ScorerFunctions/D01a_ScorerGiReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C06_ScorerFunctions/D01b_ScorerGiCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C06_ScorerFunctions/D01_ScorerGi.cs>`__. 








|newpage|

Scorer function `\mathrm{Hi}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.scorer_hi(x)

    Returns the Scorer function Hi, which gives a particular solution to the inhomogeneous Airy differential equation `f''(x) - x f(x) = 1/\pi`. 


    See also: MathWorld :cite:p:`WolframFun1051`, Wikipedia :cite:p:`WikipediaFun1050`, :cite:t:`Ehrhardt2018` (3.1.7.8), Mpmath :cite:p:`MpmathFun1051`.



    Returns the Scorer function Hi, defined as

    .. math::  \text{Hi}(x) = \frac{1}{\pi} \int_0^\infty \exp \left(xt - \frac{1}{3}t^3 \right) \mathrm{d}t


    We also have 

    .. math :: \text{Hi}(z) = \tfrac{2}{3} \text{Bi}(z) + \frac{ z^2}{2\pi}  \:   {}_1F_2\left(1; \tfrac{4}{3}, \tfrac{5}{3}; \tfrac{1}{9}z^3  \right)






An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.scorer_hi(x)))
        fpm:  0.061578460551862
        mpm:  0.0615784605518620294815371518114638462801342291200758011037132794954121953615022421748098849
        dpm:  0.0615784605518620294815371518114638462801342291200758011037132794954121953615022421748098849
        gpm:  0.061578460551862029481537151811463846280134229120075801103713279495412195361502242174809884898
        apm: [0.061578460551862029481537151811463846280134229120075801103713279495412195361502242174810 +/- 8.38e-88]
     math53:  0.0615784605518621
     sflint:  0.06157846
     dflint:  0.061578460551862
     eflint:  0.061578460551862029484
     qflint:  0.0615784605518620294815371518114638
     oflint:  0.061578460551862029481537151811463846280134229120075801103713279495412195
     mflint:  0.0615784605518620294815371518114638462801342291200758011037132794954121953615022421748098849
     aflint: [0.06157846055186202948153715181146384628013422912007580110371327949541219536150224217481 +/- 2.29e-87]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1+2j; gui.setdps(50)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.scorer_hi(x)))
        fpm:  (0.0539871341542595, 0.0205571918576567)
        mpm:  (0.053987134154259481024544325047433395812813803305546, 0.020557191857656714460999523903543836136884445165074)
    cmath53:  (0.053987133635057, 0.020557192299929)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.scorer_hi(x))))
        fpm:  0.0539871341542595
        mpm:  0.0539871341542594810245443250474333958128138033055455536107648399878318099458619642931127972
        dpm:  0.0539871341542594810245443250474333958128138033055455536107648399878318099458619642931127972
        gpm:  0.053987134154259481024544325047433395812813803305545553610764839987831809945861964293112797202
        apm: [0.05398713415425948102454432504743339581281380330554555361076483998783180994586196429311 +/- 7.05e-87]
    cmath53:  0.053987133635057
    sflintc:  0.05398713
    dflintc:  0.0539871341542595
    eflintc:  0.053987134154259481024
    qflintc:  0.0539871341542594810245443250474334
    oflintc:  0.05398713415425948102454432504743339581281380330554555361076483998783181
    mflintc:  0.0539871341542594810245443250474333958128138033055455536107648399878318099458619642931127972
    aflintc: [0.0539871341542594810245443250474333958128138033055455536107648399878318099458619642931 +/- 2.68e-86]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.scorer_hi(x))))
        fpm:  0.0205571918576567
        mpm:  0.0205571918576567144609995239035438361368844451650738817651964251725088998273099837097979154
        dpm:  0.0205571918576567144609995239035438361368844451650738817651964251725088998273099837097979154
        gpm:  0.020557191857656714460999523903543836136884445165073881765196425172508899827309983709797915398
        apm: [0.02055719185765671446099952390354383613688444516507388176519642517250889982730998370980 +/- 6.32e-87]
    cmath53:  0.0205571922999255
    sflintc:  0.02055719
    dflintc:  0.0205571918576567
    eflintc:  0.020557191857656714462
    qflintc:  0.0205571918576567144609995239035438
    oflintc:  0.0205571918576567144609995239035438361368844451650738817651964251725089
    mflintc:  0.0205571918576567144609995239035438361368844451650738817651964251725088998273099837097979154
    aflintc: [0.0205571918576567144609995239035438361368844451650738817651964251725088998273099837098 +/- 1.60e-86]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C06_ScorerFunctions/D02a_ScorerHiReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C06_ScorerFunctions/D02b_ScorerHiCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C06_ScorerFunctions/D02_ScorerHi.cs>`__. 








|newpage|

First derivative of the Scorer function `\mathrm{Gi}(x)`, `\mathrm{Gi}'(x)`
---------------------------------------------------------------------------------------

.. method:: ctx.scorer_gi_prime(x)

    Returns `\mathrm{Gi}'(x)`, the first derivative of the Airy (Scorer) function `\mathrm{Gi}(x)`.

    See also: MathWorld :cite:p:`WolframFun1050`, Wikipedia :cite:p:`WikipediaFun1050`, :cite:t:`Ehrhardt2018` (3.1.7.7), NIST :cite:p:`DLMFun1050`, Mpmath :cite:p:`MpmathFun1050`.

    The function is calculated as

    .. math :: \text{Gi}'(z) = \tfrac{1}{3} \text{Bi}'(z) - \frac{1}{40\pi} \left[   40 z \cdot {}_1F_2\left(1; \tfrac{4}{3}, \tfrac{5}{3}; \tfrac{1}{9}z^3  \right)  +   3 z^4 \cdot {}_1F_2\left(2; \tfrac{7}{3}, \tfrac{8}{3}; \tfrac{1}{9}z^3  \right)    \right ]


    We also have  `\mathrm{Gi}'(x) = \mathrm{Bi}'(x) - \mathrm{Hi}'(x)`.





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.scorer_gi_prime(x)))
        fpm:  0.677853812032995
        mpm:  0.677853812032995160741732138601983841029448870649019470150440968880788934407411905299483889
        dpm:  0.677853812032995160741732138601983841029448870649019470150440968880788934407411905299483889
        gpm:  0.67785381203299516074173213860198384102944887064901947015044096888078893440741190529948388901
        apm: [0.67785381203299516074173213860198384102944887064901947015044096888078893440741190529948 +/- 5.68e-87]
     math53:  0.677853812032996
     sflint:  0.6778539
     dflint:  0.677853812032995
     eflint:  0.67785381203299516082
     qflint:  0.677853812032995160741732138601984
     oflint:  0.67785381203299516074173213860198384102944887064901947015044096888078893
     mflint:  0.67785381203299516074173213860198384102944887064901947015044096888078893440741190529948389
     aflint: [0.6778538120329951607417321386019838410294488706490194701504409688807889344074119052995 +/- 2.12e-86]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1+2j; gui.setdps(50)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.scorer_gi_prime(x)))
        fpm:  (40.239488850351, 3.53295674270294)
        mpm:  (40.239488850351018819280258754999581593456088785568, 3.532956742702943081871808099062782566037175538784)
    cmath53:  (40.2394888490383, 3.53295674229597)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.scorer_gi_prime(x))))
        fpm:  40.239488850351
        mpm:  40.2394888503510188192802587549995815934560887855675898369010988839626378309928521570628416
        dpm:  40.2394888503510188192802587549995815934560887855675898369010988839626378309928521570628416
        gpm:  40.239488850351018819280258754999581593456088785567589836901098883962637830992852157062841601
        apm: [40.2394888503510188192802587549995815934560887855675898369010988839626378309928521570628 +/- 5.07e-86]
    cmath53:  40.2394888490383
    sflintc:  40.23949
    dflintc:  40.239488850351
    eflintc:  40.239488850351018818
    qflintc:  40.2394888503510188192802587549996
    oflintc:  40.239488850351018819280258754999581593456088785567589836901098883962638
    mflintc:  40.2394888503510188192802587549995815934560887855675898369010988839626378309928521570628416
    aflintc: [40.2394888503510188192802587549995815934560887855675898369010988839626378309928521570628 +/- 7.13e-86]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.scorer_gi_prime(x))))
        fpm:  3.53295674270294
        mpm:  3.53295674270294308187180809906278256603717553878440824626695425569442238263398748695572004
        dpm:  3.53295674270294308187180809906278256603717553878440824626695425569442238263398748695572004
        gpm:  3.53295674270294308187180809906278256603717553878440824626695425569442238263398748695572004
        apm: [3.53295674270294308187180809906278256603717553878440824626695425569442238263398748695572 +/- 7.70e-87]
    cmath53:  3.53295674229597
    sflintc:  3.532948
    dflintc:  3.53295674270294
    eflintc:  3.5329567427029430736
    qflintc:  3.53295674270294308187180809906275
    oflintc:  3.5329567427029430818718080990627825660371755387844082462669542556944224
    mflintc:  3.53295674270294308187180809906278256603717553878440824626695425569442238263398748695571994
    aflintc: [3.5329567427029430818718080990627825660371755387844082462669542556944223826339874869557 +/- 4.39e-86]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C06_ScorerFunctions/D03a_ScorerGiPrimeReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C06_ScorerFunctions/D03b_ScorerGiPrimeCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C06_ScorerFunctions/D03_ScorerGiPrime.cs>`__. 









|newpage|

First derivative of the Scorer function `\mathrm{Hi}(x)`, `\mathrm{Hi}'(x)`
---------------------------------------------------------------------------------------

.. method:: ctx.scorer_hi_prime(x)

    Returns `\mathrm{Hi}'(x)`, the first derivative of the Airy (Scorer) function `\mathrm{Hi}(x)`.

    See also: MathWorld :cite:p:`WolframFun1051`, Wikipedia :cite:p:`WikipediaFun1050`, :cite:t:`Ehrhardt2018` (3.1.7.8), Mpmath :cite:p:`MpmathFun1051`.


    The function is calculated as

    .. math :: \text{Hi}'(z) = \tfrac{2}{3} \text{Bi}'(z) + \frac{1}{40\pi} \left[   40 z \cdot {}_1F_2\left(1; \tfrac{4}{3}, \tfrac{5}{3}; \tfrac{1}{9}z^3  \right)  +   3 z^4 \cdot {}_1F_2\left(2; \tfrac{7}{3}, \tfrac{8}{3}; \tfrac{1}{9}z^3  \right)    \right ]


    It can also be represented as an integral:

    .. math::  \text{Hi}'(x) = \frac{1}{\pi} \int_0^\infty t \exp \left(xt - \tfrac{1}{3}t^3 \right) \mathrm{d}t






An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.scorer_hi_prime(x)))
        fpm:  0.0116313163890561
        mpm:  0.0116313163890561492946711344039143450778969919559242723136415099395941560475757825114440243
        dpm:  0.0116313163890561492946711344039143450778969919559242723136415099395941560475757825114440243
        gpm:  0.011631316389056149294671134403914345077896991955924272313641509939594156047575782511444024299
        apm: [0.01163131638905614929467113440391434507789699195592427231364150993959415604757578251144 +/- 5.76e-87]
     math53:  0.0116313163890562
     sflint:  0.01163132
     dflint:  0.0116313163890561
     eflint:  0.011631316389056149295
     qflint:  0.0116313163890561492946711344039143
     oflint:  0.011631316389056149294671134403914345077896991955924272313641509939594156
     mflint:  0.0116313163890561492946711344039143450778969919559242723136415099395941560475757825114440243
     aflint: [0.01163131638905614929467113440391434507789699195592427231364150993959415604757578251144 +/- 9.04e-87]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1+2j; gui.setdps(50)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.scorer_hi_prime(x)))
        fpm:  (0.0078520125199649, 0.00675225039124695)
        mpm:  (0.0078520125199649048671221228120348889353701402891805, 0.0067522503912469468653140823441382637160181822246553)
    cmath53:  (0.007852013833066, 0.0067522507990132)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.scorer_hi_prime(x))))
        fpm:  0.0078520125199649
        mpm:  0.00785201251996490486712212281203488893537014028918047226928396901234212876884679914718499485
        dpm:  0.00785201251996490486712212281203488893537014028918047226928396901234212876884679914718499485
        gpm:  0.0078520125199649048671221228120348889353701402891804722692839690123421287688467991471849948498
        apm: [0.0078520125199649048671221228120348889353701402891804722692839690123421287688467991472 +/- 2.42e-86]
    cmath53:  0.007852013833066
    sflintc:  0.007852012
    dflintc:  0.0078520125199649
    eflintc:  0.0078520125199649048674
    qflintc:  0.00785201251996490486712212281203489
    oflintc:  0.0078520125199649048671221228120348889353701402891804722692839690123421288
    mflintc:  0.00785201251996490486712212281203488893537014028918047226928396901234212876884679914718499485
    aflintc: [0.0078520125199649048671221228120348889353701402891804722692839690123421287688467991472 +/- 4.48e-86]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> x = -5.1+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.scorer_hi_prime(x))))
        fpm:  0.00675225039124695
        mpm:  0.0067522503912469468653140823441382637160181822246552999963734055866963808032263875330885334
        dpm:  0.0067522503912469468653140823441382637160181822246552999963734055866963808032263875330885334
        gpm:  0.0067522503912469468653140823441382637160181822246552999963734055866963808032263875330885333995
        apm: [0.00675225039124694686531408234413826371601818222465529999637340558669638080322638753309 +/- 9.22e-87]
    cmath53:  0.00675225079900521
    sflintc:  0.006752251
    dflintc:  0.00675225039124695
    eflintc:  0.0067522503912469468657
    qflintc:  0.00675225039124694686531408234413826
    oflintc:  0.0067522503912469468653140823441382637160181822246552999963734055866963808
    mflintc:  0.0067522503912469468653140823441382637160181822246552999963734055866963808032263875330885334
    aflintc: [0.0067522503912469468653140823441382637160181822246552999963734055866963808032263875331 +/- 3.55e-86]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C06_ScorerFunctions/D04a_ScorerHiPrimeReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C06_ScorerFunctions/D04b_ScorerHiPrimeCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C06_ScorerFunctions/D04_ScorerHiPrime.cs>`__. 







