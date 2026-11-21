

.. |newpage| raw:: latex

   \newpage


.. |br| raw:: html

   <br />




|newpage|



Anger, Weber and Lommel functions
===============================================================================


.. _rst_mpm_angerj: 

Anger function `\mathbf{J}_{\nu}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.anger_j(n, z)


    Returns the Anger function J. See also  Wikipedia :cite:p:`WikipediaFun1046`, MathWorld :cite:p:`WolframFun1046`, NIST :cite:p:`DLMFun1046`.

    Gives the Anger function

    .. math ::

        \mathbf{J}_{\nu}(z) = \frac{1}{\pi}
            \int_0^{\pi} \cos(\nu t - z \sin t) dt

    which is an entire function of both the parameter `\nu` and
    the argument `z`. It solves the inhomogeneous Bessel differential
    equation

    .. math ::

        f''(z) + \frac{1}{z}f'(z) + \left(1-\frac{\nu^2}{z^2}\right) f(z)
            = \frac{(z-\nu)}{\pi z^2} \sin(\pi \nu).



    We also have 

    .. math::
       :nowrap:

       \begin{eqnarray}
        \textbf{J}_{\nu}(z) & = & \frac{z}{2} \sin\left(\tfrac{1}{2}\pi\nu \right) {}_1\widetilde{F}_2\left(1; \tfrac{1}{2}(3-\nu), \tfrac{1}{2}(3+\nu); -\frac{z^2}{4}  \right) \\
        &+& \cos\left(\tfrac{1}{2}\pi\nu \right) {}_1\widetilde{F}_2\left(1; 1-\tfrac{1}{2}\nu, 1+\tfrac{1}{2}\nu; -\frac{z^2}{4}  \right)  \nonumber 
       \end{eqnarray}





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; x = 0.7; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.anger_j(n, x)))
        fpm:  4.28824070588855E-05
        mpm:  0.0000428824070588854928745924933201374243721904468969398253598482659660051109741085294871199398
        dpm:  0.0000428824070588854928745924933201374243721904468969398253598482659660051109741085294871199398
        gpm:  4.2882407058885492874592493320137424372190446896939825359848265966005110974108529487119939802e-05
        apm: [4.2882407058885492874592493320137424372190446896939825359848265966005110974108529487120e-5 +/- 2.37e-91]
     math53:  4.28824070598653E-05
     sflint:  4.28824E-05
     dflint:  4.28824070588855E-05
     eflint:  4.2882407058885492871e-05
     qflint:  4.28824070588854928745924933201374e-05
     oflint:  4.2882407058885492874592493320137424372190446896939825359848265966005111e-05
     mflint:  4.28824070588854928745924933201374243721904468969398253598482659660051109741085294871199398E-05
     aflint: [4.288240705888549287459249332013742437219044689693982535984826596600511097410852948711994e-5 +/- 2.24e-93]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.anger_j(n, x)))
        fpm:  (1.21100408186514, -0.884667750497147)
        mpm:  (1.211004081865142595041540287024156398688, -0.884667750497147442247296754472247756681)
    cmath53:  (1.21100408160357, -0.88466775060031)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.anger_j(n, x))))
        fpm:  1.21100408186514
        mpm:  1.21100408186514259504154028702415639868786469048175506044497278236971346083816835309960749
        dpm:  1.21100408186514259504154028702415639868786469048175506044497278236971346083816835309960749
        gpm:  1.2110040818651425950415402870241563986878646904817550604449727823697134608381683530996074901
        apm: [1.211004081865142595041540287024156398687864690481755060444972782369713460838168353099607 +/- 5.75e-88]
    cmath53:  1.21100408160357
    sflintc:  1.211004
    dflintc:  1.21100408186514
    eflintc:  1.2110040818651425951
    qflintc:  1.21100408186514259504154028702416
    oflintc:  1.2110040818651425950415402870241563986878646904817550604449727823697135
    mflintc:  1.21100408186514259504154028702415639868786469048175506044497278236971346083816835309960749
    aflintc: [1.211004081865142595041540287024156398687864690481755060444972782369713460838168353099607 +/- 8.39e-88]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.anger_j(n, x))))
        fpm:  -0.884667750497147
        mpm:  -0.884667750497147442247296754472247756681007885700339113279736054215233448198041015117024211
        dpm:  -0.884667750497147442247296754472247756681007885700339113279736054215233448198041015117024211
        gpm:  -0.88466775049714744224729675447224775668100788570033911327973605421523344819804101511702421095
        apm: [-0.884667750497147442247296754472247756681007885700339113279736054215233448198041015117024 +/- 3.15e-88]
    cmath53:  -0.88466775060031
    sflintc:  -0.8846678
    dflintc:  -0.884667750497147
    eflintc:  -0.88466775049714744227
    qflintc:  -0.884667750497147442247296754472248
    oflintc:  -0.88466775049714744224729675447224775668100788570033911327973605421523345
    mflintc:  -0.884667750497147442247296754472247756681007885700339113279736054215233448198041015117024212
    aflintc: [-0.884667750497147442247296754472247756681007885700339113279736054215233448198041015117024 +/- 6.29e-88]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C08_AngerWeberLommelFunctions/D01a_AngerJReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C08_AngerWeberLommelFunctions/D01b_AngerJCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C08_AngerWeberLommelFunctions/D01_AngerJ.cs>`__. 













|newpage|

.. _rst_mpm_webere: 

Weber function `\mathbf{E}_{\nu}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.weber_e(n, z)


    Returns the Weber function E. See also  Wikipedia :cite:p:`WikipediaFun1046`, MathWorld :cite:p:`WolframFun1047`, NIST :cite:p:`DLMFun1046`.

    Gives the Weber function

    .. math ::

        \mathbf{E}_{\nu}(z) = \frac{1}{\pi}
            \int_0^{\pi} \sin(\nu t - z \sin t) dt

    which is an entire function of both the parameter `\nu` and
    the argument `z`. It solves the inhomogeneous Bessel differential
    equation

    .. math ::

        f''(z) + \frac{1}{z}f'(z) + \left(1-\frac{\nu^2}{z^2}\right) f(z)
            = -\frac{1}{\pi z^2} (z+\nu+(z-\nu)\cos(\pi \nu)).


    We also have 

    .. math::
       :nowrap:

       \begin{eqnarray}
        \textbf{E}_{\nu}(z) & = & \sin\left(\tfrac{1}{2}\pi\nu \right) {}_1\widetilde{F}_2\left(1; \tfrac{1}{2}(2-\nu), \tfrac{1}{2}(2+\nu); -\frac{z^2}{4}  \right) \\
        &-& \frac{z}{2} \cos\left(\tfrac{1}{2}\pi\nu \right) {}_1\widetilde{F}_2\left(1; \tfrac{1}{2}(3-\nu), \tfrac{1}{2}(3+\nu); -\frac{z^2}{4}  \right) \nonumber 
       \end{eqnarray}




An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; x = 0.7; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.weber_e(n, x)))
        fpm:  0.130449480097192
        mpm:  0.13044948009719227917695317101185978248942757510362011498596610370122767165773139912392784
        dpm:  0.13044948009719227917695317101185978248942757510362011498596610370122767165773139912392784
        gpm:  0.13044948009719227917695317101185978248942757510362011498596610370122767165773139912392784
        apm: [0.130449480097192279176953171011859782489427575103620114985966103701227671657731399123927839 +/- 7.09e-91]
     math53:  0.130449480097192
     sflint:  0.1304495
     dflint:  0.130449480097192
     eflint:  0.13044948009719227918
     qflint:  0.13044948009719227917695317101186
     oflint:  0.13044948009719227917695317101185978248942757510362011498596610370122767
     mflint:  0.13044948009719227917695317101185978248942757510362011498596610370122767165773139912392784
     aflint: [0.13044948009719227917695317101185978248942757510362011498596610370122767165773139912392784 +/- 1.26e-90]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.weber_e(n, x)))
        fpm:  (-0.91843272843188, -1.11402264879626)
        mpm:  (-0.918432728431880287821782897068956212345, -1.114022648796258235490478978607232055848)
    cmath53:  (-0.918432726780381, -1.11402264814492)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.weber_e(n, x))))
        fpm:  -0.91843272843188
        mpm:  -0.918432728431880287821782897068956212344958043158702945730728136700918303743843590122206892
        dpm:  -0.918432728431880287821782897068956212344958043158702945730728136700918303743843590122206892
        gpm:  -0.91843272843188028782178289706895621234495804315870294573072813670091830374384359012220689197
        apm: [-0.9184327284318802878217828970689562123449580431587029457307281367009183037438435901222069 +/- 9.79e-89]
    cmath53:  -0.918432726780381
    sflintc:  -0.9184327
    dflintc:  -0.91843272843188
    eflintc:  -0.91843272843188028781
    qflintc:  -0.918432728431880287821782897068956
    oflintc:  -0.91843272843188028782178289706895621234495804315870294573072813670091831
    mflintc:  -0.918432728431880287821782897068956212344958043158702945730728136700918303743843590122206892
    aflintc: [-0.918432728431880287821782897068956212344958043158702945730728136700918303743843590122207 +/- 4.56e-88]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 1.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.weber_e(n, x))))
        fpm:  -1.11402264879626
        mpm:  -1.11402264879625823549047897860723205584845536240672327160839956260476743742595094698531061
        dpm:  -1.11402264879625823549047897860723205584845536240672327160839956260476743742595094698531061
        gpm:  -1.11402264879625823549047897860723205584845536240672327160839956260476743742595094698531061
        apm: [-1.1140226487962582354904789786072320558484553624067232716083995626047674374259509469853106 +/- 9.69e-89]
    cmath53:  -1.11402264814492
    sflintc:  -1.114023
    dflintc:  -1.11402264879626
    eflintc:  -1.1140226487962582354
    qflintc:  -1.11402264879625823549047897860723
    oflintc:  -1.1140226487962582354904789786072320558484553624067232716083995626047674
    mflintc:  -1.11402264879625823549047897860723205584845536240672327160839956260476743742595094698531061
    aflintc: [-1.114022648796258235490478978607232055848455362406723271608399562604767437425950946985311 +/- 7.34e-88]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C08_AngerWeberLommelFunctions/D02a_WeberEReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C08_AngerWeberLommelFunctions/D02b_WeberECplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C08_AngerWeberLommelFunctions/D02_WeberE.cs>`__. 



















|newpage|

.. _rst_mpm_lommels1: 

Lommel function `s_{\mu,\nu}(x) = s^{(1)}_{\mu,\nu}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.lommel_s1(mu, nu, z)


    Returns the Lommel function S1. See also  Wikipedia :cite:p:`WikipediaFun1048`, MathWorld :cite:p:`WolframFun1048`, NIST :cite:p:`DLMFun1048`.

    Gives the Lommel function `s_{\mu,\nu}` or `s^{(1)}_{\mu,\nu}`

    .. math ::

        s_{\mu,\nu}(z) = \frac{z^{\mu+1}}{(\mu-\nu+1)(\mu+\nu+1)}
            \,_1F_2\left(1; \frac{\mu-\nu+3}{2}, \frac{\mu+\nu+3}{2};
            -\frac{z^2}{4} \right)

    which solves the inhomogeneous Bessel equation

    .. math ::

        z^2 f''(z) + z f'(z) + (z^2-\nu^2) f(z) = z^{\mu+1}.



    An integral representation is given by

    .. math :: s_{\mu,\nu}(z) = \frac{\pi^2}{2} \left[ Y_{\nu} (z) \! \int_{0}^{z} \!\! t^{\mu} J_{\nu}(t) \, dt - J_\nu (z) \! \int_{0}^{z} \!\! t^{\mu} Y_{\nu}(t) \, dt \right].


    A second solution is given by :ref:`lommels2() <rst_mpm_lommels2>`.





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> nu = 5; mu = 3; x = 0.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.lommel_s1(nu, mu, x)))
        fpm:  2.6955861849005E-05
        mpm:  0.0000269558618490050240882862843025954680602387314408350473356375648337627186090458152646130244
        dpm:  0.0000269558618490050240882862843025954680602387314408350473356375648337627186090458152646130244
        gpm:  2.6955861849005024088286284302595468060238731440835047335637564833762718609045815264613024401e-05
        apm: [2.69558618490050240882862843025954680602387314408350473356375648337627186090458152646130244e-5 +/- 8.28e-95]
     math53:  2.6955861849005E-05
     sflint:  2.695587E-05
     dflint:  2.6955861849005E-05
     eflint:  2.6955861849005024094e-05
     qflint:  2.69558618490050240882862843025955e-05
     oflint:  2.6955861849005024088286284302595468060238731440835047335637564833762719e-05
     mflint:  2.69558618490050240882862843025954680602387314408350473356375648337627186090458152646130244E-05
     aflint: [2.6955861849005024088286284302595468060238731440835047335637564833762718609045815264613024e-5 +/- 5.24e-94]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> nu = 5.1;  mu = 2.7; x = 1.3+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.lommel_s1(nu, mu, x)))
        fpm:  (6.65575929223346, -2.11152500721125)
        mpm:  (6.655759292233456167113978356289524020019, -2.111525007211245411324610068138288358825)
    cmath53:  (6.65575929223343, -2.11152500721124)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> nu = 5.1;  mu = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.lommel_s1(nu, mu, x))))
        fpm:  6.65575929223346
        mpm:  6.65575929223345616711397835628952402001907925753222938143736831853432907933943415002752139
        dpm:  6.65575929223345616711397835628952402001907925753222938143736831853432907933943415002752139
        gpm:  6.6557592922334561671139783562895240200190792575322293814373683185343290793394341500275213903
        apm: [6.655759292233456167113978356289524020019079257532229381437368318534329079339434150027521 +/- 8.72e-88]
    cmath53:  6.65575929223343
    sflintc:  6.655759
    dflintc:  6.65575929223346
    eflintc:  6.6557592922334561664
    qflintc:  6.65575929223345616711397835628952
    oflintc:  6.6557592922334561671139783562895240200190792575322293814373683185343291
    mflintc:  6.65575929223345616711397835628952402001907925753222938143736831853432907933943415002752138
    aflintc: [6.65575929223345616711397835628952402001907925753222938143736831853432907933943415002752 +/- 2.83e-87]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> nu = 5.1;  mu = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.lommel_s1(nu, mu, x))))
        fpm:  -2.11152500721125
        mpm:  -2.11152500721124541132461006813828835882484710434239643837227359601727226226440680992941147
        dpm:  -2.11152500721124541132461006813828835882484710434239643837227359601727226226440680992941147
        gpm:  -2.1115250072112454113246100681382883588248471043423964383722735960172722622644068099294114702
        apm: [-2.111525007211245411324610068138288358824847104342396438372273596017272262264406809929411 +/- 6.59e-88]
    cmath53:  -2.11152500721124
    sflintc:  -2.111525
    dflintc:  -2.11152500721125
    eflintc:  -2.1115250072112454111
    qflintc:  -2.11152500721124541132461006813829
    oflintc:  -2.1115250072112454113246100681382883588248471043423964383722735960172723
    mflintc:  -2.11152500721124541132461006813828835882484710434239643837227359601727226226440680992941147
    aflintc: [-2.11152500721124541132461006813828835882484710434239643837227359601727226226440680992941 +/- 2.00e-87]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C08_AngerWeberLommelFunctions/D03a_LommelS1Real.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C08_AngerWeberLommelFunctions/D03b_LommelS1Cplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C08_AngerWeberLommelFunctions/D03_LommelS1.cs>`__. 















|newpage|

.. _rst_mpm_lommels2: 

Lommel function `S_{\mu,\nu}(x) = s^{(2)}_{\mu,\nu}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.lommel_s2(mu, nu, z)


    Returns the Lommel function S2. See also  Wikipedia :cite:p:`WikipediaFun1048`, MathWorld :cite:p:`WolframFun1048`, NIST :cite:p:`DLMFun1048`.


    Gives the second Lommel function `S_{\mu,\nu}` or `s^{(2)}_{\mu,\nu}`

    .. math ::

        S_{\mu,\nu}(z) = s_{\mu,\nu}(z) + 2^{\mu-1}
            \Gamma\left(\tfrac{1}{2}(\mu-\nu+1)\right)
            \Gamma\left(\tfrac{1}{2}(\mu+\nu+1)\right) \times

            \left[\sin(\tfrac{1}{2}(\mu-\nu)\pi) J_{\nu}(z) -
                  \cos(\tfrac{1}{2}(\mu-\nu)\pi) Y_{\nu}(z)
            \right]

    which solves the same differential equation as :ref:`lommels1() <rst_mpm_lommels1>`.





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> nu = 5; mu = 3; x = 0.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.lommel_s2(nu, mu, x)))
        fpm:  -31465.1797333367
        mpm:  -31465.1797333367050657437613820083240955208197654154613163863687813695354394699350766234642
        dpm:  -31465.1797333367050657437613820083240955208197654154613163863687813695354394699350766234642
        gpm:  -31465.1797333367050657437613820083240955208197654154613163863687813695354394699350766234642
        apm: [-31465.179733336705065743761382008324095520819765415461316386368781369535439469935076623464 +/- 4.34e-85]
     math53:  -31465.1797333367
     sflint:  -31465.18
     dflint:  -31465.1797333367
     eflint:  -31465.179733336705063
     qflint:  -31465.1797333367050657437613820083
     oflint:  -31465.179733336705065743761382008324095520819765415461316386368781369536
     mflint:  -31465.1797333367050657437613820083240955208197654154613163863687813695354394699350766234642
     aflint: [-31465.17973333670506574376138200832409552081976541546131638636878136953543946993507662346 +/- 4.92e-84]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> nu = 5.1;  mu = 2.7; x = 1.3+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.lommel_s2(nu, mu, x)))
        fpm:  (8.21279840159508, -49.9668492905532)
        mpm:  (8.2127984015950766765751138781369299529, -49.96684929055319499614844175907524380883)
    cmath53:  (8.21279840159499, -49.9668492905532)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> nu = 5.1;  mu = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.lommel_s2(nu, mu, x))))
        fpm:  8.21279840159508
        mpm:  8.21279840159507667657511387813692995290075387883181747674692503153190696692049406910432694
        dpm:  8.21279840159507667657511387813692995290075387883181747674692503153190696692049406910432694
        gpm:  8.2127984015950766765751138781369299529007538788318174767469250315319069669204940691043269408
        apm: [8.2127984015950766765751138781369299529007538788318174767469250315319069669204940691043 +/- 3.49e-86]
    cmath53:  8.21279840159499
    sflintc:  8.212796
    dflintc:  8.21279840159508
    eflintc:  8.2127984015950766744
    qflintc:  8.2127984015950766765751138781369
    oflintc:  8.212798401595076676575113878136929952900753878831817476746925031531907
    mflintc:  8.21279840159507667657511387813692995290075387883181747674692503153190696692049406910432692
    aflintc: [8.2127984015950766765751138781369299529007538788318174767469250315319069669204940691043 +/- 5.43e-86]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> nu = 5.1;  mu = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.lommel_s2(nu, mu, x))))
        fpm:  -49.9668492905532
        mpm:  -49.9668492905531949961484417590752438088302342448338751889861303470388844605788903014292
        dpm:  -49.9668492905531949961484417590752438088302342448338751889861303470388844605788903014292
        gpm:  -49.966849290553194996148441759075243808830234244833875188986130347038884460578890301429200002
        apm: [-49.96684929055319499614844175907524380883023424483387518898613034703888446057889030142920 +/- 7.03e-87]
    cmath53:  -49.9668492905532
    sflintc:  -49.96684
    dflintc:  -49.9668492905532
    eflintc:  -49.966849290553194983
    qflintc:  -49.9668492905531949961484417590752
    oflintc:  -49.966849290553194996148441759075243808830234244833875188986130347038884
    mflintc:  -49.9668492905531949961484417590752438088302342448338751889861303470388844605788903014291998
    aflintc: [-49.9668492905531949961484417590752438088302342448338751889861303470388844605788903014292 +/- 2.35e-86]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C08_AngerWeberLommelFunctions/D04a_LommelS2Real.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C08_AngerWeberLommelFunctions/D04b_LommelS2Cplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C08_AngerWeberLommelFunctions/D04_LommelS2.cs>`__. 

















