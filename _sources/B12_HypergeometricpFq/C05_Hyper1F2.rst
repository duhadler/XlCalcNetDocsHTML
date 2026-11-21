

.. |newpage| raw:: latex

   \newpage


.. |br| raw:: html

   <br />






|newpage|


Hypergeometric function  `{}_1F_2`
===============================================================================




.. _rst_mpm_hyp1f2: 

Non-regularized hypergeometric function  `{}_1F_2`
-------------------------------------------------------------------------------


.. method:: ctx.hyperg_1f2(a, b1, b2, z)


    Returns the generalized hypergeometric function `{}_1F_2`.


    Returns `\displaystyle  \,_1F_2(a_1;b_1,b_2;x) = \sum_{k=0}^{\infty} \frac{(a_1)_k} {(b_1)_k(b_2)_k} \frac{x^k}{k!}`

    We also have `\displaystyle  \,_1F_2(a_1;b_1,b_2;x) = \frac{\Gamma(b_2)}{\Gamma(a_1)\Gamma(b_2-a_1)} \int_0^1 (1-t)^{b_2-a_1-1} t^{a_1-1} {}_0F_1(b_1, t x) \: \mathrm{d}t`, where `\Re(b_2) > \Re(a_1) > 0`.


    See also  MathWorld :cite:p:`WolframFun1061`, MathWorld :cite:p:`WolframFun1061a`, Wikipedia :cite:p:`WikipediaFun1065`, NIST :cite:p:`DLMFun1065`, :cite:t:`Nijimbere2017`, :cite:t:`Tarasov2016`, Mpmath :cite:p:`MpmathFun1061`.


    See also: https://functions.wolfram.com/HypergeometricFunctions/Hypergeometric1F2/07/01/01/

    See also: https://functions.wolfram.com/HypergeometricFunctions/Hypergeometric1F2/17/01/01/

    See also: https://functions.wolfram.com/HypergeometricFunctions/Hypergeometric1F2/06/02/03/

    See also: https://functions.wolfram.com/HypergeometricFunctions/Hypergeometric1F2/25/01/





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 1.5; b1 = 7.1; b2 = 5.1; x = -1.5; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.hyperg_1f2(a, b1, b2, x)))
        fpm:  0.940157879363911
        mpm:  0.940157879363911319248634462721423307466248375998118047093399791481685406365481123698665693
        dpm:  0.940157879363911319248634462721423307466248375998118047093399791481685406365481123698665693
        gpm:  0.940157879363911319248634462721423307466248375998118047093399791481685406365481123698665693
        apm: [0.9401578793639113192486344627214233074662483759981180470933997914816854063654811236986657 +/- 5.75e-89]
     math53:  0.940157879383149
     sflint:  0.9401579
     dflint:  0.940157879363911
     eflint:  0.94015787936391131925
     qflint:  0.940157879363911319248634462721423
     oflint:  0.94015787936391131924863446272142330746624837599811804709339979148168541
     mflint:  0.940157879363911319248634462721423307466248375998118047093399791481685406365481123698665691
     aflint: [0.940157879363911319248634462721423307466248375998118047093399791481685406365481123698666 +/- 5.49e-88]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 1.5;  b1 = 5.7; b2 = 15.3; x = 6.4+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.hyperg_1f2(a, b1, b2, x)))
        fpm:  (1.11768358896714, 0.039873513071479)
        mpm:  (1.117683588967142892126858027477339176677, 0.03987351307147904758927565138723162972634)
    cmath53:  (1.11768358896715, 0.0398735130714792)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 1.5;  b1 = 5.7; b2 = 15.3; x = 6.4+2j;  gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.hyperg_1f2(a, b1, b2, x))))
        fpm:  1.11768358896714
        mpm:  1.11768358896714289212685802747733917667702525258706637467415244714315461745806065418509114
        dpm:  1.11768358896714289212685802747733917667702525258706637467415244714315461745806065418509114
        gpm:  1.1176835889671428921268580274773391766770252525870663746741524471431546174580606541850911399
        apm: [1.117683588967142892126858027477339176677025252587066374674152447143154617458060654185091 +/- 2.40e-88]
    cmath53:  1.11768358896715
    sflintc:  1.117684
    dflintc:  1.11768358896714
    eflintc:  1.1176835889671428921
    qflintc:  1.11768358896714289212685802747734
    oflintc:  1.1176835889671428921268580274773391766770252525870663746741524471431546
    mflintc:  1.11768358896714289212685802747733917667702525258706637467415244714315461745806065418509114
    aflintc: [1.117683588967142892126858027477339176677025252587066374674152447143154617458060654185091 +/- 4.77e-88]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 1.5;  b1 = 5.7; b2 = 15.3; x = 6.4+2j;  gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.hyperg_1f2(a, b1, b2, x))))
        fpm:  0.039873513071479
        mpm:  0.039873513071479047589275651387231629726337415588243110865179560962429030443424143805594284
        dpm:  0.039873513071479047589275651387231629726337415588243110865179560962429030443424143805594284
        gpm:  0.039873513071479047589275651387231629726337415588243110865179560962429030443424143805594284001
        apm: [0.03987351307147904758927565138723162972633741558824311086517956096242903044342414380559428 +/- 7.42e-90]
    cmath53:  0.0398735130714792
    sflintc:  0.03987351
    dflintc:  0.039873513071479
    eflintc:  0.039873513071479047591
    qflintc:  0.0398735130714790475892756513872316
    oflintc:  0.03987351307147904758927565138723162972633741558824311086517956096242903
    mflintc:  0.0398735130714790475892756513872316297263374155882431108651795609624290304434241438055942839
    aflintc: [0.0398735130714790475892756513872316297263374155882431108651795609624290304434241438055943 +/- 2.80e-89]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C05_Hyper1F2/D01a_Hyperg1F2Real.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C05_Hyper1F2/D01b_Hyperg1F2Cplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C05_Hyper1F2/D01_Hyperg1F2.cs>`__. 








|newpage|

.. _rst_mpm_hyp1f2r: 

Regularized hypergeometric function  `{}_1\widetilde{F}_2`
---------------------------------------------------------------------------------------

.. method:: ctx.hyperg_1f2r(a, b1, b2, z)


    Returns the regularized generalized hypergeometric function  `{}_1\widetilde{F}_2(a, b1, b2; z)`.

    See also  MathWorld :cite:p:`WolframFun1061`, MathWorld :cite:p:`WolframFun1061a`, Wikipedia :cite:p:`WikipediaFun1065`, NIST :cite:p:`DLMFun1065`, :cite:t:`Nijimbere2017`, :cite:t:`Tarasov2016`, Mpmath :cite:p:`MpmathFun1061`.





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 1.5; b1 = 7.1; b2 = 5.1; x = -1.5; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.hyperg_1f2r(a, b1, b2, x)))
        fpm:  3.87350722396526E-05
        mpm:  0.0000387350722396525823864152589815173851786191135841656631898318980656128291696293612272588823
        dpm:  0.0000387350722396525823864152589815173851786191135841656631898318980656128291696293612272588823
        gpm:  3.8735072239652582386415258981517385178619113584165663189831898065612829169629361227258882301e-05
        apm: [3.873507223965258238641525898151738517861911358416566318983189806561282916962936122725888e-5 +/- 4.63e-93]
     math53:  3.87350722404452E-05
     sflint:  3.873508E-05
     dflint:  3.87350722396526E-05
     eflint:  3.8735072239652582397e-05
     qflint:  3.87350722396525823864152589815174e-05
     oflint:  3.8735072239652582386415258981517385178619113584165663189831898065612831e-05
     mflint:  3.87350722396525823864152589815173851786191135841656631898318980656128291696293612272588823E-05
     aflint: [3.87350722396525823864152589815173851786191135841656631898318980656128291696293612272589e-5 +/- 2.79e-92]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 1.5;  b1 = 5.7; b2 = 15.3; x = 6.4+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.hyperg_1f2r(a, b1, b2, x)))
        fpm:  (7.90010242328962E-14, 2.81837221509318E-15)
        mpm:  (7.900102423289618861571275826443965138646e-14, 2.818372215093177622975515412638300600108e-15)
    cmath53:  (7.90010242328969E-14, 2.81837221509321E-15)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 1.5;  b1 = 5.7; b2 = 15.3; x = 6.4+2j;  gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.hyperg_1f2r(a, b1, b2, x))))
        fpm:  7.90010242328962E-14
        mpm:  0.0000000000000790010242328961886157127582644396513864612787038255102507376948800329965926574294662769108
        dpm:  7.90010242328961886157127582644396513864612787038255102507376948800329965926574294662769108E-14
        gpm:  7.9001024232896188615712758264439651386461278703825510250737694880032996592657429466276910806e-14
        apm: [7.900102423289618861571275826443965138646127870382551025073769488003299659265742946627691e-14 +/- 8.16e-102]
    cmath53:  7.90010242328969E-14
    sflintc:  7.900101E-14
    dflintc:  7.9001024232896E-14
    eflintc:  7.90010242328961886e-14
    qflintc:  7.90010242328961886157127582644395e-14
    oflintc:  7.9001024232896188615712758264439651386461278703825510250737694880032989e-14
    mflintc:  7.90010242328961886157127582644396513864612787038255102507376948800329965926574294662769103E-14
    aflintc: [7.90010242328961886157127582644396513864612787038255102507376948800329965926574294662769e-14 +/- 3.48e-101]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 1.5;  b1 = 5.7; b2 = 15.3; x = 6.4+2j;  gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.hyperg_1f2r(a, b1, b2, x))))
        fpm:  2.81837221509318E-15
        mpm:  0.00000000000000281837221509317762297551541263830060010817510903912932034830413210769385103589197821561594
        dpm:  2.81837221509317762297551541263830060010817510903912932034830413210769385103589197821561594E-15
        gpm:  2.8183722150931776229755154126383006001081751090391293203483041321076938510358919782156159402e-15
        apm: [2.818372215093177622975515412638300600108175109039129320348304132107693851035891978215616e-15 +/- 3.16e-103]
    cmath53:  2.81837221509321E-15
    sflintc:  2.818372E-15
    dflintc:  2.81837221509317E-15
    eflintc:  2.8183722150931776226e-15
    qflintc:  2.8183722150931776229755154126383e-15
    oflintc:  2.8183722150931776229755154126383006001081751090391293203483041321076936e-15
    mflintc:  2.81837221509317762297551541263830060010817510903912932034830413210769385103589197821561592E-15
    aflintc: [2.818372215093177622975515412638300600108175109039129320348304132107693851035891978215616e-15 +/- 9.46e-103]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C05_Hyper1F2/D02a_Hyperg1F2rReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C05_Hyper1F2/D02b_Hyperg1F2rCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C05_Hyper1F2/D02_Hyperg1F2.cs>`__. 







