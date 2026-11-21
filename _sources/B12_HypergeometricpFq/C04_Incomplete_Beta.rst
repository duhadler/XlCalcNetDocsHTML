

.. |newpage| raw:: latex

   \newpage


.. |br| raw:: html

   <br />





|newpage|


Incomplete beta functions
===============================================================================




Non-normalized lower incomplete beta function, `B_{\mathrm{lower}}(a,b;x)`
-------------------------------------------------------------------------------

.. method:: ctx.beta_lower(a, b, x)

    where ``ctx`` is ``math53``, ``ctxboost`` or ``ctxflint``.

    Note: ctx.beta3(a, b, x), ctxboost.IBetaNonNormalized(a, b, x)

    Returns the non-normalized incomplete beta function `\displaystyle B_x(a,b) =  B_{\mathrm{lower}}(a,b;x)  = \int_0^x t^{a-1} (1-t)^{b-1}  \, \mathrm{d}t, \,` for `a>0`, `b>0`, and `0 \leq x \leq 1`. 


    We also have `\displaystyle B_{\mathrm{lower}}(a,b;x)  = \frac{x^a}{a} {}_2F_1(a,1-b,a+1,x)`


    The function is undefined for nonpositive integer `a`.


    See also  Wikipedia :cite:p:`WikipediaFun04`, MathWorld :cite:p:`WolframFun04a`, NIST :cite:p:`DLMFun04`,  BoostMath :cite:p:`BoostFun04`,  BoostMath :cite:p:`BoostFun05`, :cite:t:`Ehrhardt2018` (3.5.3.4).




An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1; b = 2.7; x = 0.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.beta_lower(a, b, x)))
        fpm:  0.00025902351857273
        mpm:  0.000259023518572730339700733755478686585899536406331303004616646945206390367203720269161467375
        dpm:  0.000259023518572730339700733755478686585899536406331303004616646945206390367203720269161467375
        gpm:  0.00025902351857273033970073375547868658589953640633130300461664694520639036720372026916146737499
        apm: [0.0002590235185727303397007337554786865858995364063313030046166469452063903672037202691614674 +/- 5.95e-92]
     math53:  0.00025902351857273
      sreal:  0.0002590236
      dreal:  0.00025902351857273
      ereal:  0.00025902351857273033979
      qreal:  0.000259023518572730339700733755478687
      oreal:  0.00025902351857273033970073375547868658589953640633130300461664694520639038
      mreal:  0.000259023518572730339700733755478686585899536406331303004616646945206390367203720269161467376
     sflint:  0.0002590236
     dflint:  0.00025902351857273
     eflint:  0.00025902351857273033976
     qflint:  0.000259023518572730339700733755478687
     oflint:  0.00025902351857273033970073375547868658589953640633130300461664694520639037
     mflint:  0.000259023518572730339700733755478686585899536406331303004616646945206390367203720269161467375
     aflint: [0.000259023518572730339700733755478686585899536406331303004616646945206390367203720269161467 +/- 5.15e-91]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = -5.1;  b = 2.7; x = 1.3+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.beta_lower(a, b, x)))
        fpm:  (-0.0766323039719658, 0.0374767560423731)
        mpm:  (-0.07663230397196577149050336439009566044537, 0.03747675604237312283364793488552210131328)
    cmath53:  (-0.0766323039719661, 0.0374767560423731)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = -5.1;  b = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.beta_lower(a, b, x))))
        fpm:  -0.0766323039719658
        mpm:  -0.0766323039719657714905033643900956604453540062628584227430851722228211825532347080261120946
        dpm:  -0.0766323039719657714905033643900956604453540062628584227430851722228211825532347080261120946
        gpm:  -0.076632303971965771490503364390095660445354006262858422743085172222821182553234708026112094604
        apm: [-0.0766323039719657714905033643900956604453540062628584227430851722228211825532347080261121 +/- 4.81e-89]
    cmath53:  -0.0766323039719661
    sflintc:  -0.07663238
    dflintc:  -0.0766323039719661
    eflintc:  -0.076632303971965771557
    qflintc:  -0.0766323039719657714905033643900959
    oflintc:  -0.076632303971965771490503364390095660445354006262858422743085172222821194
    mflintc:  -0.076632303971965771490503364390095660445354006262858422743085172222821182553234708026112095
    aflintc: [-0.076632303971965771490503364390095660445354006262858422743085172222821182553234708026112 +/- 2.35e-88]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = -5.1;  b = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.beta_lower(a, b, x))))
        fpm:  285.080242752594
        mpm:  285.080242752593916991664523344070685991730229451017792537170221199378929065838906495610633
        dpm:  285.080242752593916991664523344070685991730229451017792537170221199378929065838906495610633
        gpm:  285.08024275259391699166452334407068599173022945101779253717022119937892906583890649561063297
        apm: [285.080242752593916991664523344070685991730229451017792537170221199378929065838906495611 +/- 6.18e-85]
    cmath53:  285.080242752594
    sflintc:  285.0803
    dflintc:  285.080242752594
    eflintc:  285.080242752593917
    qflintc:  285.080242752593916991664523344071
    oflintc:  285.08024275259391699166452334407068599173022945101779253717022119937893
    mflintc:  285.080242752593916991664523344070685991730229451017792537170221199378929065838906495610633
    aflintc: [285.08024275259391699166452334407068599173022945101779253717022119937892906583890649561 +/- 1.56e-84]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C04_IncompleteBeta/D01a_BetaLowerReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C04_IncompleteBeta/D01b_BetaLowerCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C04_IncompleteBeta/D01_BetaLower.cs>`__. 









|newpage|

.. _rst_mpm_ibeta: 

Normalized incomplete beta function, `I_{x}(a,b)`
---------------------------------------------------------------------------------------------------

.. method:: ctx.ibeta(a, b, x)

    where ``ctx`` is ``math53``, ``ctxboost``, ``ctxflint``.

    Returns the normalized incomplete beta function `\displaystyle I_x(a,b) = \frac{1}{B(a,b)}  \int_0^x t^{a-1} (1-t)^{b-1}  \, \mathrm{d}t, \,` for `a>0`, `b>0`, and `0 \leq x \leq 1`. 

    See also  Wikipedia :cite:p:`WikipediaFun04`, MathWorld :cite:p:`WolframFun04b`, NIST :cite:p:`DLMFun04`,  BoostMath :cite:p:`BoostFun04`,  BoostMath :cite:p:`BoostFun05`, :cite:t:`Ehrhardt2018` (3.5.3.3), Flint :cite:p:`FlintFun01`, Flint :cite:p:`FlintFun02`.



    Returns the normalised incomplete beta function `I_x(a,b)` for `a>0`, `b>0`, and `0 \leq x \leq 1`.

    .. math :: I_x(a,b) = \frac{B_x(a,b)}{B(a,b)}, \quad B_x(a,b) = \int_0^x t^{a-1} (1-t)^{b-1} \mathrm{d}t.

    There are some special cases

    .. math :: I_0(a,b)=0, \quad I_1(a,b)=1, \quad I_x(a,1)=x^a,

    and the symmetry relation `I_x(a,b)=1-I_{1-x}(b,a)`, which is used for `x>a/(a+b)`.


    Computes the (lower) incomplete beta function, defined by
    `B(a,b;z) = \int_0^z t^{a-1} (1-t)^{b-1}`,
    optionally the regularized incomplete beta function
    `I(a,b;z) = B(a,b;z) / B(a,b;1)`.

    In general, the integral must be interpreted using analytic continuation.
    The precise definitions for all parameter values are

    .. math ::

        B(a,b;z) = \frac{z^a}{a} {}_2F_1(a, 1-b, a+1, z)

    .. math ::

        I(a,b;z) = \frac{\Gamma(a+b)}{\Gamma(b)} z^a {}_2{\widetilde F}_1(a, 1-b, a+1, z).

    Note that both functions with this definition are undefined
    for nonpositive integer *a*, and *I* is undefined for nonpositive integer
    `a + b`.





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1; b = 2.7; x = 0.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.ibeta(a, b, x)))
        fpm:  0.0202731750343528
        mpm:  0.020273175034352775418650131899395977901530009851449417230213148805694564100318618821547749
        dpm:  0.020273175034352775418650131899395977901530009851449417230213148805694564100318618821547749
        gpm:  0.020273175034352775418650131899395977901530009851449417230213148805694564100318618821547749001
        apm: [0.02027317503435277541865013189939597790153000985144941723021314880569456410031861882154775 +/- 3.94e-90]
     math53:  0.0202731750343528
      sreal:  0.02027318
      dreal:  0.0202731750343528
      ereal:  0.020273175034352775425
      qreal:  0.020273175034352775418650131899396
      oreal:  0.020273175034352775418650131899395977901530009851449417230213148703655384
      mreal:  0.0202731750343527754186501318993959779015300098514494172302131487036553845998678052987021025
     sflint:  0.02027318
     dflint:  0.0202731750343528
     eflint:  0.020273175034352775425
     qflint:  0.020273175034352775418650131899396
     oflint:  0.020273175034352775418650131899395977901530009851449417230213148805694564
     mflint:  0.0202731750343527754186501318993959779015300098514494172302131488056945641003186188215477489
     aflint: [0.0202731750343527754186501318993959779015300098514494172302131488056945641003186188215477 +/- 6.02e-89]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = -5.1;  b = 2.7; x = 1.3+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.ibeta(a, b, x)))
        fpm:  (0.770236483995743, -0.37668141644552)
        mpm:  (0.7702364839957428894027508216870848256727, -0.3766814164455196251975557800014282826658)
    cmath53:  (0.770236483995748, -0.37668141644552)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = -5.1;  b = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.ibeta(a, b, x))))
        fpm:  0.770236483995743
        mpm:  0.770236483995742889402750821687084825672701804675327031193177532457620286633793174628379319
        dpm:  0.770236483995742889402750821687084825672701804675327031193177532457620286633793174628379319
        gpm:  0.77023648399574288940275082168708482567270180467532703119317753245762028663379317462837931901
        apm: [0.770236483995742889402750821687084825672701804675327031193177532457620286633793174628379 +/- 7.54e-88]
    cmath53:  0.770236483995748
    sflintc:  0.7702366
    dflintc:  0.770236483995743
    eflintc:  0.7702364839957428895
    qflintc:  0.770236483995742889402750821687085
    oflintc:  0.77023648399574288940275082168708482567270180467532703119317753245762031
    mflintc:  0.770236483995742889402750821687084825672701804675327031193177532457620286633793174628379316
    aflintc: [0.77023648399574288940275082168708482567270180467532703119317753245762028663379317462838 +/- 2.09e-87]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = -5.1;  b = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.ibeta(a, b, x))))
        fpm:  -0.37668141644552
        mpm:  -0.376681416445519625197555780001428282665886661805446618979455251627327689152874367132718392
        dpm:  -0.376681416445519625197555780001428282665886661805446618979455251627327689152874367132718392
        gpm:  -0.37668141644551962519755578000142828266588666180544661897945525162732768915287436713271839199
        apm: [-0.376681416445519625197555780001428282665886661805446618979455251627327689152874367132718 +/- 7.83e-88]
    cmath53:  -0.37668141644552
    sflintc:  -0.3766811
    dflintc:  -0.376681416445518
    eflintc:  -0.37668141644551962491
    qflintc:  -0.376681416445519625197555780001427
    oflintc:  -0.37668141644551962519755578000142828266588666180544661897945525162732764
    mflintc:  -0.376681416445519625197555780001428282665886661805446618979455251627327689152874367132718371
    aflintc: [-0.37668141644551962519755578000142828266588666180544661897945525162732768915287436713272 +/- 2.91e-87]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C04_IncompleteBeta/D02a_IBetaReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C04_IncompleteBeta/D02b_IBetaCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C04_IncompleteBeta/D02_Ibeta.cs>`__. 











|newpage|

Derivative of the incomplete beta function
-------------------------------------------------------------------------------

.. method:: ctx.ibeta_prime(a, b, x)

    where ``ctx`` is ``math53``, ``ctxcpp``, ``ctxboost`` or ``ctxflint``.

    Returns the partial derivative with respect to `x` of the incomplete beta function `I_x(a,b)`. See also BoostMath :cite:p:`BoostFun06`. The function is defined as:

    .. math:: \frac{\partial}{\partial x}I_x(a,b) = \frac{x^{a-1} (1-x)^{b-1}}{B(a,b)}    .



An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1; b = 2.7; x = 0.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.ibeta(a, b, x)))
        fpm:  0.306511225030262
        mpm:  0.306511225030262476236644753809427828654412818501517032277636756486902993282782823984965508
        dpm:  0.306511225030262476236644753809427828654412818501517032277636756486902993282782823984965508
        gpm:  0.30651122503026247623664475380942782865441281850151703227763675648690299328278282398496550799
        apm: [0.30651122503026247623664475380942782865441281850151703227763675648690299328278282398496551 +/- 5.43e-90]
     math53:  0.306511225030263
      sreal:  0.3065113
      dreal:  0.306511225030263
      ereal:  0.30651122503026247612
      qreal:  0.306511225030262476236644753809428
      oreal:  0.30651122503026247623664475380942782865441281850151703227763675648690299
      mreal:  0.306511225030262476236644753809427828654412818501517032277636756486902993282782823984965483
     sflint:  0.3065113
     dflint:  0.306511225030263
     eflint:  0.30651122503026247631
     qflint:  0.306511225030262476236644753809428
     oflint:  0.306511225030262476236644753809427828654412818501517032277636756486903
     mflint:  0.30651122503026247623664475380942782865441281850151703227763675648690299328278282398496551
     aflint: [0.3065112250302624762366447538094278286544128185015170322776367564869029932827828239849655 +/- 1.96e-89]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = -5.1;  b = 2.7; x = 1.3+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.ibeta(a, b, x)))
        fpm:  (0.770236483995743, -0.37668141644552)
        mpm:  (0.7702364839957428894027508216870848256727, -0.3766814164455196251975557800014282826658)
    cmath53:  (0.770236483995748, -0.37668141644552)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = -5.1;  b = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.ibeta(a, b, x))))
        fpm:  0.770236483995743
        mpm:  0.770236483995742889402750821687084825672701804675327031193177532457620286633793174628379319
        dpm:  0.770236483995742889402750821687084825672701804675327031193177532457620286633793174628379319
        gpm:  0.77023648399574288940275082168708482567270180467532703119317753245762028663379317462837931901
        apm: [0.770236483995742889402750821687084825672701804675327031193177532457620286633793174628379 +/- 7.54e-88]
    cmath53:  0.770236483995748
    sflintc:  0.7702366
    dflintc:  0.770236483995743
    eflintc:  0.7702364839957428895
    qflintc:  0.770236483995742889402750821687085
    oflintc:  0.77023648399574288940275082168708482567270180467532703119317753245762031
    mflintc:  0.770236483995742889402750821687084825672701804675327031193177532457620286633793174628379316
    aflintc: [0.77023648399574288940275082168708482567270180467532703119317753245762028663379317462838 +/- 2.09e-87]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = -5.1;  b = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.ibeta(a, b, x))))
        fpm:  -0.37668141644552
        mpm:  -0.376681416445519625197555780001428282665886661805446618979455251627327689152874367132718392
        dpm:  -0.376681416445519625197555780001428282665886661805446618979455251627327689152874367132718392
        gpm:  -0.37668141644551962519755578000142828266588666180544661897945525162732768915287436713271839199
        apm: [-0.376681416445519625197555780001428282665886661805446618979455251627327689152874367132718 +/- 7.83e-88]
    cmath53:  -0.37668141644552
    sflintc:  -0.3766811
    dflintc:  -0.376681416445518
    eflintc:  -0.37668141644551962491
    qflintc:  -0.376681416445519625197555780001427
    oflintc:  -0.37668141644551962519755578000142828266588666180544661897945525162732764
    mflintc:  -0.376681416445519625197555780001428282665886661805446618979455251627327689152874367132718371
    aflintc: [-0.37668141644551962519755578000142828266588666180544661897945525162732768915287436713272 +/- 2.91e-87]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C04_IncompleteBeta/D03a_IBetaPrimeReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C04_IncompleteBeta/D03b_IBetaPrimeCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C04_IncompleteBeta/D03_IbetaPrime.cs>`__. 











|newpage|

Real non-normalized upper incomplete beta function, `B_{\mathrm{upper}}(a,b;x)`
---------------------------------------------------------------------------------------

.. method:: ctx.beta_upper(a, b, x)

    where ``ctx`` is ``math53``, ``ctxboost`` or ``ctxflint``.

    Note: ctx.betac(a, b, x), ctxboost.IBetacNonNormalized(a, b, x)


    Returns the non-normalized incomplete beta function `\displaystyle B_{1-x}(a,b) =  B_{\mathrm{upper}}(a,b;x)  = \int_x^1 t^{a-1} (1-t)^{b-1}  \, \mathrm{d}t, \,` for `a>0`, `b>0`, and `0 \leq x \leq 1`. 

    This can be generalized to complex `a, b` and `x` as `\displaystyle B_{\mathrm{upper}}(a,b;x) = B(a,b) - B_x(a,b)`.



    See also  Wikipedia :cite:p:`WikipediaFun04`, MathWorld :cite:p:`WolframFun04a`, NIST :cite:p:`DLMFun04`,  BoostMath :cite:p:`BoostFun04`,  BoostMath :cite:p:`BoostFun05`.



An example:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1; b = 2.7; x = 0.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.beta_upper(a, b, x)))
        fpm:  0.0125176391469356
        mpm:  0.012517639146935583802148032852874169497980747760489588810446529151947804757408354709611443
        dpm:  0.012517639146935583802148032852874169497980747760489588810446529151947804757408354709611443
        gpm:  0.012517639146935583802148032852874169497980747760489588810446529151947804757408354709611443
        apm: [0.012517639146935583802148032852874169497980747760489588810446529151947804757408354709611443 +/- 1.62e-91]
     math53:  0.0125176391469356
      sreal:  0.01251764
      dreal:  0.0125176391469356
      ereal:  0.012517639146935583803
      qreal:  0.0125176391469355838021480328528742
      oreal:  0.012517639146935583802148032852874169497980747760489588810446529151947805
      mreal:  0.012517639146935583802148032852874169497980747760489588810446529151947804757408354709611444
     sflint:  0.01251764
     dflint:  0.0125176391469356
     eflint:  0.012517639146935583801
     qflint:  0.0125176391469355838021480328528742
     oflint:  0.012517639146935583802148032852874169497980747760489588810446529151947805
     mflint:  0.0125176391469355838021480328528741694979807477604895888104465291519478047574083547096114428
     aflint: [0.0125176391469355838021480328528741694979807477604895888104465291519478047574083547096114 +/- 6.68e-89]



The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C04_IncompleteBeta/D04a_BetaUpperReal.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C04_IncompleteBeta/D04_BetaUpper.cs>`__. 












|newpage|

.. _rst_mpm_ibetac: 

Real normalized complementory incomplete beta function, `I_{1-x}(a,b)`
-------------------------------------------------------------------------------

.. method:: ctx.ibetac(a, b, x)

    where ``ctx`` is ``math53``, ``ctxboost`` or ``ctxflint``.

    Returns the complement of the normalized incomplete beta function `\displaystyle 1-I_x(a,b) = \frac{1}{B(a,b)} \int_x^1 t^{a-1} (1-t)^{b-1} \, \mathrm{d}t, \,` for `a>0`, `b>0`, and `0 \leq x \leq 1`. 

    See also  Wikipedia :cite:p:`WikipediaFun04`, MathWorld :cite:p:`WolframFun04b`, NIST :cite:p:`DLMFun04`,  BoostMath :cite:p:`BoostFun04`,  BoostMath :cite:p:`BoostFun05`, Flint :cite:p:`FlintFun01`, Flint :cite:p:`FlintFun02`.



    Returns the non-normalised incomplete beta function `I_x(a,b)` for `a>0`, `b>0`, and `0 \leq x \leq 1`:

    .. math:: I_x(a,b) = \frac{B_x(a,b)}{B(a,b)}, \quad B_x(a,b) = \int_0^x t^{a-1} (1-t)^{b-1} \mathrm{d}t.


    .. math :: B_x(a,b) = \int_0^x t^{a-1} (1-t)^{b-1} \mathrm{d}t.

    There are some special cases

    .. math :: B_0(a,b)=0, \quad B_1(a,b)=B(a,b), \quad B_x(a,1)= \frac{x^a}{a}, \quad B_x(1,b)= \frac{1-(1-x)^b}{b},

    and the relation `B_{1-x}(a,b)=B(a,b)-B_x(b,a)`, which is used if `x>a/(a+b)`. When `a \leq 0` or `b \leq 0`, the Gauss hypergeometric function `{}_2F_2(\cdot)` is applied: If `a \neq 0` is not a negative integer, the result is

    .. math :: B_x(a,b)=\frac{x^a}{a} {}_2F_2(a,1-b,a+1,x), \quad -a \notin \mathbb{N}

    else if `b \neq 0`  is not a negative integer, the result is

    .. math :: B_x(a,b)=B(a,b) - \frac{(1-x)^b x^a}{b} {}_2F_2(1,a+b,b+1,1-x), \quad -b \notin \mathbb{N}.




An example:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1; b = 2.7; x = 0.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.ibetac(a, b, x)))
        fpm:  0.979726824965647
        mpm:  0.979726824965647224581349868100604022098469990148550582769786851194305435899681381178452251
        dpm:  0.979726824965647224581349868100604022098469990148550582769786851194305435899681381178452251
        gpm:  0.97972682496564722458134986810060402209846999014855058276978685119430543589968138117845225101
        apm: [0.97972682496564722458134986810060402209846999014855058276978685119430543589968138117845225 +/- 4.02e-90]
     math53:  0.979726824965647
      sreal:  0.9797268
      dreal:  0.979726824965647
      ereal:  0.97972682496564722461
      qreal:  0.979726824965647224581349868100604
      oreal:  0.97972682496564722458134986810060402209846999014855058276978685129634463
      mreal:  0.979726824965647224581349868100604022098469990148550582769786851296344615400132194701297897
     sflint:  0.9797268
     dflint:  0.979726824965647
     eflint:  0.97972682496564722455
     qflint:  0.979726824965647224581349868100604
     oflint:  0.97972682496564722458134986810060402209846999014855058276978685119430544
     mflint:  0.97972682496564722458134986810060402209846999014855058276978685119430543589968138117845224
     aflint: [0.97972682496564722458134986810060402209846999014855058276978685119430543589968138117845 +/- 4.10e-87]



The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C04_IncompleteBeta/D05a_IBetacReal.py>`__,  and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C04_IncompleteBeta/D05_Ibetac.cs>`__. 







|newpage|

.. _rst_mpm_real_ibeta_inv: 

Inverse of the real normalised incomplete beta function
-------------------------------------------------------------------------------

.. method:: ctx.ibeta_inv(a, b, q)

    where ``ctx`` is ``math53``, ``ctxcpp``, ``ctxboost`` or ``ctxflint``.

    Returns the inverse of the normalised incomplete beta function. Calculates `x` with `Q(a,x) = p`. The input parameters are `a>0`, `b>0`, `p \geq 0`. 
    
    
    See also  Wikipedia :cite:p:`WikipediaFun04`, MathWorld :cite:p:`WolframFun04b`, NIST :cite:p:`DLMFun04`,  BoostMath :cite:p:`BoostFun04`,  BoostMath :cite:p:`BoostFun05`, :cite:t:`Ehrhardt2018` (3.5.3.5).


An example:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1; b = 2.7; x = 0.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_boost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.ibeta_inv(a, b, x)))
    fpm:  0.573032257662803
    mpm:  0.573032257662803168373034816227918723609310664191735085775555532391781607658345006169474375
    dpm:  0.573032257662803168373034816227918723609310664191735085775555532391781607658345006169474375
    gpm:  0.57303225766280316837303481622791872360931066419173508577555553239178160765834500616947437502
    apm: [0.573032257662803168373034816227918723609310664191735085775555532391781607658345006169474375 +/- 2.25e-91]
 math53:  0.573032257662803
  sreal:  0.5730323
  dreal:  0.573032257662803
  ereal:  0.57303225766280316842
  qreal:  0.573032257662803168373034816227919
  oreal:  0.57303225766280316837303481622791872360931066419173508577555553244610397
  mreal:  0.573032257662803168373034816227918723609310664191735085775555532446103962391049055773989961



The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C04_IncompleteBeta/D06a_IBetaInverseReal.py>`__,  and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C04_IncompleteBeta/D06_IbetaInverse.cs>`__. 





|newpage|

.. _rst_mpm_real_ibetac_inv: 

Inverse of the real normalised complementary incomplete beta function
-------------------------------------------------------------------------------

.. method:: ctx.ibetac_inv(a, b, q)

    where ``ctx`` is ``math53``, ``ctxcpp``, ``ctxboost`` or ``ctxflint``.

    Returns the functional inverse of the complement of the upper normalized incomplete beta function. Calculates `x` with `I_{1-x}(a,b) = p`. The input parameters are `a>0`, `b>0`, `p \geq 0, \leq 1`. 
    
    
    See also BoostMath :cite:p:`BoostFun05`, Wikipedia :cite:p:`WikipediaFun04`, MathWorld :cite:p:`WolframFun05`, NIST :cite:p:`DLMFun04`.



An example:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1; b = 2.7; x = 0.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_boost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.ibetac_inv(a, b, x)))
        fpm:  0.753686125206404
        mpm:  0.753686125206403843789016334826292211244764742543410521134501834232691444319246322698071261
        dpm:  0.753686125206403843789016334826292211244764742543410521134501834232691444319246322698071261
        gpm:  0.75368612520640384378901633482629221124476474254341052113450183423269144431924632269807126101
        apm: [0.753686125206403843789016334826292211244764742543410521134501834232691444319246322698071261 +/- 2.32e-91]
     math53:  0.753686125206404
      sreal:  0.7536861
      dreal:  0.753686125206404
      ereal:  0.75368612520640384373
      qreal:  0.753686125206403843789016334826292
      oreal:  0.75368612520640384378901633482629221124476474254341052113450032639408593
      mreal:  0.753686125206403843789016334826292211244764742543410521134500326394085925213833561792136769



The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C04_IncompleteBeta/D07a_IBetacInverseReal.py>`__,  and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C04_IncompleteBeta/D07_IbetacInverse.cs>`__. 






