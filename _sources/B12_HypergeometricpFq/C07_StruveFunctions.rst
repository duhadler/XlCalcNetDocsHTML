

.. |newpage| raw:: latex

   \newpage


.. |br| raw:: html

   <br />






|newpage|

Struve functions
===============================================================================




Struve function `\mathbf{H}_n(x)`
-------------------------------------------------------------------------------

.. method:: ctx.struve_h(nu, x)

    Returns the Struve function `H_{\nu}(x)`. See also  Wikipedia :cite:p:`WikipediaFun1044`, MathWorld :cite:p:`WolframFun1044`, NIST :cite:p:`DLMFun1044`, :cite:t:`Ehrhardt2018` (3.1.9.3), Mpmath :cite:p:`MpmathFun1044`.

    .. math ::

        \,\mathbf{H}_n(x) =
        \sum_{k=0}^\infty \frac{(-1)^k}{\Gamma(k+\frac{3}{2})
            \Gamma(k+n+\frac{3}{2})} {\left({\frac{z}{2}}\right)}^{2k+n+1}


    which is a solution to the Struve differential equation

    .. math ::

        z^2 f''(z) + z f'(z) + (z^2-n^2) f(z) = \frac{2 z^{n+1}}{\pi (2n-1)!!}.


    We also have 

    .. math ::    \textbf{H}_{\nu}(x) = \left(\frac{z}{2}\right)^{\nu+1} {}_1\widetilde{F}_2\left(1; \frac{3}{2}, \nu+\frac{3}{2}; -\frac{z^2}{4}  \right)





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; x = 0.7; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.struve_h(n, x)))
        fpm:  7.11522657424341E-06
        mpm:  0.00000711522657424341004330587899204167738433534549719864633296907650680771389921227439616851624
        dpm:  0.00000711522657424341004330587899204167738433534549719864633296907650680771389921227439616851624
        gpm:  7.1152265742434100433058789920416773843353454971986463329690765068077138992122743961685162402e-06
        apm: [7.1152265742434100433058789920416773843353454971986463329690765068077138992122743961685162e-6 +/- 4.96e-95]
     math53:  7.11522657424341E-06
     sflint:  7.115226E-06
     dflint:  7.11522657424341E-06
     eflint:  7.1152265742434100428e-06
     qflint:  7.11522657424341004330587899204167e-06
     oflint:  7.1152265742434100433058789920416773843353454971986463329690765068077139e-06
     mflint:  7.11522657424341004330587899204167738433534549719864633296907650680771389921227439616851624E-06
     aflint: [7.1152265742434100433058789920416773843353454971986463329690765068077138992122743961685162e-6 +/- 5.81e-95]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.struve_h(n, x)))
        fpm:  (1.58536734715831, 1.15137345622075)
        mpm:  (1.585367347158309338460051256313422572977, 1.151373456220754798002167285373268940345)
    cmath53:  (1.58536734715831, 1.15137345622076)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.struve_h(n, x))))
        fpm:  1.58536734715831
        mpm:  1.58536734715830933846005125631342257297737745430855609604270513885381802069929160079013586
        dpm:  1.58536734715830933846005125631342257297737745430855609604270513885381802069929160079013586
        gpm:  1.5853673471583093384600512563134225729773774543085560960427051388538180206992916007901358599
        apm: [1.585367347158309338460051256313422572977377454308556096042705138853818020699291600790136 +/- 2.29e-88]
    cmath53:  1.58536734715831
    sflintc:  1.585367
    dflintc:  1.58536734715831
    eflintc:  1.5853673471583093385
    qflintc:  1.58536734715830933846005125631342
    oflintc:  1.585367347158309338460051256313422572977377454308556096042705138853818
    mflintc:  1.58536734715830933846005125631342257297737745430855609604270513885381802069929160079013586
    aflintc: [1.585367347158309338460051256313422572977377454308556096042705138853818020699291600790136 +/- 4.76e-88]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.struve_h(n, x))))
        fpm:  1.15137345622075
        mpm:  1.15137345622075479800216728537326894034531509475896110860657521680535577723845409833626051
        dpm:  1.15137345622075479800216728537326894034531509475896110860657521680535577723845409833626051
        gpm:  1.1513734562207547980021672853732689403453150947589611086065752168053557772384540983362605101
        apm: [1.151373456220754798002167285373268940345315094758961108606575216805355777238454098336261 +/- 5.89e-88]
    cmath53:  1.15137345622076
    sflintc:  1.151373
    dflintc:  1.15137345622075
    eflintc:  1.151373456220754798
    qflintc:  1.15137345622075479800216728537327
    oflintc:  1.1513734562207547980021672853732689403453150947589611086065752168053558
    mflintc:  1.15137345622075479800216728537326894034531509475896110860657521680535577723845409833626051
    aflintc: [1.151373456220754798002167285373268940345315094758961108606575216805355777238454098336260 +/- 8.67e-88]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C07_StruveFunctions/D01a_StruveHReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C07_StruveFunctions/D01b_StruveHCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C07_StruveFunctions/D01_StruveH.cs>`__. 











|newpage|

Struve function `\mathbf{L}_{\nu}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.struve_l(nu, x)


    Returns the Struve function L. See also  Wikipedia :cite:p:`WikipediaFun1044`, MathWorld :cite:p:`WolframFun1045`, NIST :cite:p:`DLMFun1044`, :cite:t:`Ehrhardt2018` (3.1.9.4), Mpmath :cite:p:`MpmathFun1045`.


    Returns the Struve function `\mathbf{L}_{\nu}(x)`, defined as

    .. math ::  \textbf{L}_{\nu}(x) = \left(\tfrac{1}{2}x\right)^{\nu+1} \sum_{k=0}^\infty \frac{\left(\tfrac{1}{2}x\right)^{2k}}{\Gamma\left(k+\tfrac{3}{2}\right) \Gamma\left(k+\nu+\tfrac{3}{2}\right)}.


    which solves to the modified Struve differential equation

    .. math ::

        z^2 f''(z) + z f'(z) - (z^2+n^2) f(z) = \frac{2 z^{n+1}}{\pi (2n-1)!!}.



    We also have

    .. math ::

        \,\mathbf{L}_n(z) = -i e^{-n\pi i/2} \mathbf{H}_n(i z)




An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; x = 0.7; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.struve_l(n, x)))
        fpm:  7.29628428348686E-06
        mpm:  0.00000729628428348686042701421480707298997982917082960688508867650391052365492204840572857542182
        dpm:  0.00000729628428348686042701421480707298997982917082960688508867650391052365492204840572857542182
        gpm:  7.2962842834868604270142148070729899798291708296068850886765039105236549220484057285754218199e-06
        apm: [7.2962842834868604270142148070729899798291708296068850886765039105236549220484057285754218e-6 +/- 2.26e-95]
     math53:  7.29628428348686E-06
     sflint:  7.296283E-06
     dflint:  7.29628428348686E-06
     eflint:  7.2962842834868604261e-06
     qflint:  7.29628428348686042701421480707299e-06
     oflint:  7.2962842834868604270142148070729899798291708296068850886765039105236549e-06
     mflint:  7.29628428348686042701421480707298997982917082960688508867650391052365492204840572857542181E-06
     aflint: [7.2962842834868604270142148070729899798291708296068850886765039105236549220484057285754218e-6 +/- 8.54e-95]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.struve_l(n, x)))
        fpm:  (-1.2672328541782, 2.69498812044357)
        mpm:  (-1.267232854178196821383813330136527375289, 2.694988120443572819233907091034900186256)
    cmath53:  (-1.2672328541782, 2.69498812044357)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.struve_l(n, x))))
        fpm:  -1.2672328541782
        mpm:  -1.26723285417819682138381333013652737528873775146884729981334015264887403692446050520736669
        dpm:  -1.26723285417819682138381333013652737528873775146884729981334015264887403692446050520736669
        gpm:  -1.2672328541781968213838133301365273752887377514688472998133401526488740369244605052073666901
        apm: [-1.267232854178196821383813330136527375288737751468847299813340152648874036924460505207367 +/- 4.59e-88]
    cmath53:  -1.2672328541782
    sflintc:  -1.267233
    dflintc:  -1.2672328541782
    eflintc:  -1.2672328541781968215
    qflintc:  -1.26723285417819682138381333013653
    oflintc:  -1.267232854178196821383813330136527375288737751468847299813340152648874
    mflintc:  -1.26723285417819682138381333013652737528873775146884729981334015264887403692446050520736669
    aflintc: [-1.267232854178196821383813330136527375288737751468847299813340152648874036924460505207367 +/- 8.72e-88]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.struve_l(n, x))))
        fpm:  2.69498812044357
        mpm:  2.69498812044357281923390709103490018625569422279453822605249039914932378917832873565916926
        dpm:  2.69498812044357281923390709103490018625569422279453822605249039914932378917832873565916926
        gpm:  2.69498812044357281923390709103490018625569422279453822605249039914932378917832873565916926
        apm: [2.694988120443572819233907091034900186255694222794538226052490399149323789178328735659169 +/- 4.18e-88]
    cmath53:  2.69498812044357
    sflintc:  2.694988
    dflintc:  2.69498812044357
    eflintc:  2.6949881204435728193
    qflintc:  2.6949881204435728192339070910349
    oflintc:  2.6949881204435728192339070910349001862556942227945382260524903991493238
    mflintc:  2.69498812044357281923390709103490018625569422279453822605249039914932378917832873565916926
    aflintc: [2.694988120443572819233907091034900186255694222794538226052490399149323789178328735659169 +/- 8.62e-88]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C07_StruveFunctions/D02a_StruveLReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C07_StruveFunctions/D02b_StruveLCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C07_StruveFunctions/D02_StruveL.cs>`__. 












|newpage|

Struve function `\mathbf{K}_{\nu}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.struve_k(nu, z)


    Returns the Struve function K(nu, z) = H(nu,z) - Y(n, z). See also  Wikipedia :cite:p:`WikipediaFun1044`, MathWorld :cite:p:`WolframFun1045`, NIST :cite:p:`DLMFun1044`.

    .. math :: \mathbf{K}_{\nu}\left(z\right)=\mathbf{H}_{\nu}\left(z\right)-Y_{\nu}\left(z \right) 




An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; x = 0.7; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.struve_k(n, x)))
        fpm:  1499.99832436671
        mpm:  1499.99832436671242377636923929616576119040938995303856652668489796193088912368635561609083
        dpm:  1499.99832436671242377636923929616576119040938995303856652668489796193088912368635561609083
        gpm:  1499.99832436671242377636923929616576119040938995303856652668489796193088912368635561609083
        apm: [1499.9983243667124237763692392961657611904093899530385665266848979619308891236863556160908 +/- 3.62e-86]
     math53:  1499.99832436671
     sflint:  1499.998
     dflint:  1499.99832436671
     eflint:  1499.9983243667124239
     qflint:  1499.99832436671242377636923929617
     oflint:  1499.9983243667124237763692392961657611904093899530385665266848979619309
     mflint:  1499.99832436671242377636923929616576119040938995303856652668489796193088912368635561609083
     aflint: [1499.9983243667124237763692392961657611904093899530385665266848979619308891236863556160908 +/- 5.92e-86]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.struve_k(n, x)))
        fpm:  (0.693027562025222, -0.0153278739884393)
        mpm:  (0.6930275620252216283372417599290600861947, -0.0153278739884392629732421348226096667463)
    cmath53:  (0.693027562025205, -0.015327873988455)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.struve_k(n, x))))
        fpm:  0.693027562025222
        mpm:  0.693027562025221628337241759929060086194726570808574128702316295619457383872813174094492683
        dpm:  0.693027562025221628337241759929060086194726570808574128702316295619457383872813174094492683
        gpm:  0.69302756202522162833724175992906008619472657080857412870231629561945738387281317409449268297
        apm: [0.693027562025221628337241759929060086194726570808574128702316295619457383872813174094493 +/- 8.88e-88]
    cmath53:  0.693027562025205
    sflintc:  0.6930276
    dflintc:  0.693027562025222
    eflintc:  0.69302756202522162836
    qflintc:  0.69302756202522162833724175992906
    oflintc:  0.69302756202522162833724175992906008619472657080857412870231629561945738
    mflintc:  0.693027562025221628337241759929060086194726570808574128702316295619457383872813174094492683
    aflintc: [0.69302756202522162833724175992906008619472657080857412870231629561945738387281317409449 +/- 4.72e-87]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.struve_k(n, x))))
        fpm:  -0.0153278739884393
        mpm:  -0.0153278739884392629732421348226096667463069763257076454025613992699077498733754377228075023
        dpm:  -0.0153278739884392629732421348226096667463069763257076454025613992699077498733754377228075023
        gpm:  -0.0153278739884392629732421348226096667463069763257076454025613992699077498733754377228075023
        apm: [-0.01532787398843926297324213482260966674630697632570764540256139926990774987337543772281 +/- 3.08e-87]
    cmath53:  -0.015327873988455
    sflintc:  -0.01532787
    dflintc:  -0.0153278739884393
    eflintc:  -0.015327873988439262966
    qflintc:  -0.0153278739884392629732421348226096
    oflintc:  -0.01532787398843926297324213482260966674630697632570764540256139926990775
    mflintc:  -0.0153278739884392629732421348226096667463069763257076454025613992699077498733754377228075021
    aflintc: [-0.01532787398843926297324213482260966674630697632570764540256139926990774987337543772281 +/- 4.57e-87]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C07_StruveFunctions/D03a_StruveKReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C07_StruveFunctions/D03b_StruveKCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C07_StruveFunctions/D03_StruveK.cs>`__. 














|newpage|

Struve function `\mathbf{M}_{\nu}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.struve_m(nu, z)

    Returns the Struve function M(nu, z) = L(nu,z) - I(n, z).. See also  Wikipedia :cite:p:`WikipediaFun1044`, MathWorld :cite:p:`WolframFun1045`, NIST :cite:p:`DLMFun1044`.

    .. math :: \mathbf{M}_{\nu}\left(z\right)=\mathbf{L}_{\nu}\left(z\right)-I_{\nu}\left(z \right).




An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; x = 0.7; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.struve_m(n, x)))
        fpm:  -3.73734052861148E-05
        mpm:  -0.0000373734052861148086852996138423591276946144394445731116837922336009157517860591168664691651
        dpm:  -0.0000373734052861148086852996138423591276946144394445731116837922336009157517860591168664691651
        gpm:  -3.7373405286114808685299613842359127694614439444573111683792233600915751786059116866469165099e-05
        apm: [-3.7373405286114808685299613842359127694614439444573111683792233600915751786059116866469165e-5 +/- 1.84e-94]
     math53:  -3.73734052861148E-05
     sflint:  -3.73734E-05
     dflint:  -3.73734052861148E-05
     eflint:  -3.7373405286114808681e-05
     qflint:  -3.73734052861148086852996138423591e-05
     oflint:  -3.7373405286114808685299613842359127694614439444573111683792233600915752e-05
     mflint:  -3.73734052861148086852996138423591276946144394445731116837922336009157517860591168664691651E-05
     aflint: [-3.7373405286114808685299613842359127694614439444573111683792233600915751786059116866469165e-5 +/- 3.10e-94]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.struve_m(n, x)))
        fpm:  (-0.621276534170741, -0.124565911947332)
        mpm:  (-0.621276534170741014469304531615562606927, -0.1245659119473323868098656810057726226946)
    cmath53:  (-0.621276534170741, -0.124565911947344)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.struve_m(n, x))))
        fpm:  -0.621276534170741
        mpm:  -0.621276534170741014469304531615562606926958426268790051711683771442161101598061228043952195
        dpm:  -0.621276534170741014469304531615562606926958426268790051711683771442161101598061228043952195
        gpm:  -0.62127653417074101446930453161556260692695842626879005171168377144216110159806122804395219502
        apm: [-0.621276534170741014469304531615562606926958426268790051711683771442161101598061228043952 +/- 4.73e-88]
    cmath53:  -0.621276534170741
    sflintc:  -0.6212766
    dflintc:  -0.621276534170741
    eflintc:  -0.6212765341707410145
    qflintc:  -0.621276534170741014469304531615563
    oflintc:  -0.6212765341707410144693045316155626069269584262687900517116837714421611
    mflintc:  -0.621276534170741014469304531615562606926958426268790051711683771442161101598061228043952195
    aflintc: [-0.62127653417074101446930453161556260692695842626879005171168377144216110159806122804395 +/- 3.23e-87]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.struve_m(n, x))))
        fpm:  -0.124565911947332
        mpm:  -0.124565911947332386809865681005772622694549865545834807485862476424181475751372359207446568
        dpm:  -0.124565911947332386809865681005772622694549865545834807485862476424181475751372359207446568
        gpm:  -0.12456591194733238680986568100577262269454986554583480748586247642418147575137235920744656801
        apm: [-0.124565911947332386809865681005772622694549865545834807485862476424181475751372359207447 +/- 7.44e-88]
    cmath53:  -0.124565911947344
    sflintc:  -0.1245659
    dflintc:  -0.124565911947332
    eflintc:  -0.12456591194733238681
    qflintc:  -0.124565911947332386809865681005773
    oflintc:  -0.12456591194733238680986568100577262269454986554583480748586247642418148
    mflintc:  -0.124565911947332386809865681005772622694549865545834807485862476424181475751372359207446567
    aflintc: [-0.12456591194733238680986568100577262269454986554583480748586247642418147575137235920745 +/- 4.60e-87]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C07_StruveFunctions/D04a_StruveMReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C07_StruveFunctions/D04b_StruveMCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C07_StruveFunctions/D04_StruveM.cs>`__. 











