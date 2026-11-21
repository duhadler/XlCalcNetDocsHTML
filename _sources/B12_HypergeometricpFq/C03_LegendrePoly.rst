

.. |newpage| raw:: latex

   \newpage


.. |br| raw:: html

   <br />






|newpage|

Legendre polynomials and related
===============================================================================


Legendre polynomial (or function) of the first kind, `P_n(x)`
-------------------------------------------------------------------------------

.. method:: ctx.legendre_p(n, x)

    where ``ctx`` is ``math53``, ``ctxboost`` or ``ctxflint``.

    Returns `\displaystyle P_n(x) = \,_2F_1\left(-n, n+1, 1, \frac{1-x}{2}\right)`, the Legendre polynomial of degree `n`. The Legendre polynomials are orthogonal on the interval `(-1, 1)` with `w(x) = 1`. If `n \geq 0` the function uses the following recurrence relation, with `P_n(x) = P_{-n-1}(x)`:

    .. math::
       :nowrap:

       \begin{eqnarray}
        P_0 (x) & = & 1 \\
        P_1 (x) & = & x \nonumber \\ 
        (n+1)P_{n+1} (x)& = & (2n+1) P_{n}(x) - n P_{n-1}(x).  \nonumber
       \end{eqnarray}


    See also  Wikipedia :cite:p:`WikipediaFun132`, MathWorld :cite:p:`WolframFun132`, NIST :cite:p:`DLMFun132`,  BoostMath :cite:p:`BoostFun132`, :cite:t:`Ehrhardt2018` (3.7.13), Flint :cite:p:`FlintFun134`, Flint :cite:p:`FlintFun135`, Mpmath :cite:p:`MpmathFun132`. 





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; x = 0.7; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.legendre_p(n, x)))
        fpm:  -0.36519875
        mpm:  -0.36519875
        dpm:  -0.36519875
        gpm:  -0.36519875000000000000000000000000000000000000000000000000000000000000000000000000000000000002
        apm: [-0.36519875000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.04e-90]
     math53:  -0.36519875
      sreal:  -0.3651987
      dreal:  -0.36519875
      ereal:  -0.36519874999999999993
      qreal:  -0.36519875
      oreal:  -0.36519875
      mreal:  -0.36519875
     sflint:  -0.3651987
     dflint:  -0.36519875
     eflint:  -0.36519874999999999999
     qflint:  -0.36519875
     oflint:  -0.36519875
     mflint:  -0.36519875
     aflint: [-0.36519875000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.38e-90]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.legendre_p(n, x)))
        fpm:  (-587.685063496227, 285.080242752594)
        mpm:  (-587.6850634962271590076745712225535414944, 285.0802427525939169916645233440706859917)
    cmath53:  (-587.685063496227, 285.080242752594)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.legendre_p(n, x))))
        fpm:  -587.685063496227
        mpm:  -587.685063496227159007674571222553541494380745821370617374408481586028756987223960616189902
        dpm:  -587.685063496227159007674571222553541494380745821370617374408481586028756987223960616189902
        gpm:  -587.68506349622715900767457122255354149438074582137061737440848158602875698722396061618990203
        apm: [-587.685063496227159007674571222553541494380745821370617374408481586028756987223960616190 +/- 3.54e-85]
    cmath53:  -587.685063496227
    sflintc:  -587.6849
    dflintc:  -587.685063496227
    eflintc:  -587.6850634962271589
    qflintc:  -587.685063496227159007674571222553
    oflintc:  -587.68506349622715900767457122255354149438074582137061737440848158602876
    mflintc:  -587.685063496227159007674571222553541494380745821370617374408481586028756987223960616189901
    aflintc: [-587.68506349622715900767457122255354149438074582137061737440848158602875698722396061619 +/- 1.03e-84]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.legendre_p(n, x))))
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


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C03_LegendrePoly/D01a_LegendrePReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C03_LegendrePoly/D01b_LegendrePCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C03_LegendrePoly/D01_LegendreP.cs>`__. 









|newpage|

Associated Legendre function of the first kind, `P^m_l(x)`
-------------------------------------------------------------------------------

.. method:: ctx.legendre_plm(l, m, x)

    where ``ctx`` is ``math53``, ``ctxboost`` or ``ctxflint``.

    Returns `\displaystyle  \frac{1}{\Gamma(1-m)} \frac{(1+z)^{m/2}}{(1-z)^{m/2}} \,_2F_1\left(-n, n+1, 1-m, \frac{1-z}{2}\right).`, the (associated) Legendre function of the first kind of degree `n` and order `m`. Taking `m = 0` gives the ordinary Legendre function of the first kind, `P_n(z)`.

    See also  Wikipedia :cite:p:`WikipediaFun133`, MathWorld :cite:p:`WolframFun133`, NIST :cite:p:`DLMFun132`,  BoostMath :cite:p:`BoostFun132`, :cite:t:`Ehrhardt2018` (3.7.14), Flint :cite:p:`FlintFun134`, Flint :cite:p:`FlintFun135`, Mpmath :cite:p:`MpmathFun133`. 

    
    Many different branch cut conventions appear in the literature.
    If *type* is 0, the version

    .. math ::

        P_n^m(z) = \frac{(1+z)^{m/2}}{(1-z)^{m/2}}
            \mathbf{F}\left(-n, n+1, 1-m, \frac{1-z}{2}\right)

    is computed, and if *type* is 1, the alternative version

    .. math ::

        {\mathcal P}_n^m(z) = \frac{(z+1)^{m/2}}{(z-1)^{m/2}}
            \mathbf{F}\left(-n, n+1, 1-m, \frac{1-z}{2}\right).

    is computed. Type 0 and type 1 respectively correspond to
    type 2 and type 3 in *Mathematica* and *mpmath*.





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; m = 3; x = 0.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.legendre_plm(n, m, x)))
        fpm:  8.65914461606197
        mpm:  8.65914461606196989377063429172933311252628048685551644466277140683058847791646801471123577
        dpm:  8.65914461606196989377063429172933311252628048685551644466277140683058847791646801471123577
        gpm:  8.6591446160619698937706342917293331125262804868555164446627714068305884779164680147112357699
        apm: [8.6591446160619698937706342917293331125262804868555164446627714068305884779164680147112358 +/- 6.63e-89]
     math53:  8.65914461606197
      sreal:  8.659142
      dreal:  8.65914461606197
      ereal:  8.6591446160619698902
      qreal:  8.65914461606196989377063429172933
      oreal:  8.6591446160619698937706342917293331125262804868555164446627714068305885
      mreal:  8.65914461606196989377063429172933311252628048685551644466277140683058847791646801471123574
     sflint:  8.659142
     dflint:  8.65914461606197
     eflint:  8.6591446160619698911
     qflint:  8.65914461606196989377063429172934
     oflint:  8.6591446160619698937706342917293331125262804868555164446627714068305885
     mflint:  8.65914461606196989377063429172933311252628048685551644466277140683058847791646801471123574
     aflint: [8.659144616061969893770634291729333112526280486855516444662771406830588477916468014711236 +/- 3.57e-88]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  m = 2.7; x = 1.3+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.legendre_plm(n, m, x)))
        fpm:  (-1707.11013945552, -3740.97092372944)
        mpm:  (-1707.110139455524676508827586231616408208, -3740.970923729435104938121982999704378803)
    cmath53:  (-1707.11013945553, -3740.97092372949)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  m = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.legendre_plm(n, m, x))))
        fpm:  -1707.11013945552
        mpm:  -1707.11013945552467650882758623161640820823637284090687989202916002371944277301641763231792
        dpm:  -1707.11013945552467650882758623161640820823637284090687989202916002371944277301641763231792
        gpm:  -1707.1101394555246765088275862316164082082363728409068798920291600237194427730164176323179201
        apm: [-1707.110139455524676508827586231616408208236372840906879892029160023719442773016417632 +/- 4.39e-82]
    cmath53:  -1707.11013945553
    sflintc:  -1707.11
    dflintc:  -1707.11013945552
    eflintc:  -1707.1101394555246763
    qflintc:  -1707.11013945552467650882758623162
    oflintc:  -1707.1101394555246765088275862316164082082363728409068798920291600237194
    mflintc:  -1707.11013945552467650882758623161640820823637284090687989202916002371944277301641763231792
    aflintc: [-1707.110139455524676508827586231616408208236372840906879892029160023719442773016417632 +/- 7.15e-82]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  m = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.legendre_plm(n, m, x))))
        fpm:  -3740.97092372944
        mpm:  -3740.97092372943510493812198299970437880295242293970386789500991569431916429181257928662763
        dpm:  -3740.97092372943510493812198299970437880295242293970386789500991569431916429181257928662763
        gpm:  -3740.9709237294351049381219829997043788029524229397038678950099156943191642918125792866276299
        apm: [-3740.970923729435104938121982999704378802952422939703867895009915694319164291812579287 +/- 4.94e-82]
    cmath53:  -3740.97092372949
    sflintc:  -3740.97
    dflintc:  -3740.97092372944
    eflintc:  -3740.9709237294351041
    qflintc:  -3740.9709237294351049381219829997
    oflintc:  -3740.9709237294351049381219829997043788029524229397038678950099156943192
    mflintc:  -3740.97092372943510493812198299970437880295242293970386789500991569431916429181257928662762
    aflintc: [-3740.970923729435104938121982999704378802952422939703867895009915694319164291812579287 +/- 7.70e-82]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C03_LegendrePoly/D02a_LegendrePlmReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C03_LegendrePoly/D02b_LegendrePlmCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C03_LegendrePoly/D02_LegendrePlm.cs>`__. 











|newpage|

Legendre function of the second kind, `Q_l(x)`
-------------------------------------------------------------------------------

.. method:: ctx.legendre_q(l, x)

    where ``ctx`` is ``math53``, ``ctxboost`` or ``ctxflint``.

    See also: https://en.wikipedia.org/wiki/Legendre_polynomials

    Returns `\displaystyle Q_n(x) = \,_2F_1\left(\frac{l+1}{2}, \frac{l+2}{2}; l+\frac{3}{2}; \frac{1}{x^2}\right)`, the Legendre function of the second kind of degree `l`. For integer `l \geq 0` and `x \ne 1`, the following recurrence relations hold:

    .. math::
       :nowrap:

       \begin{eqnarray}
        Q_0 (x) & = & \frac{1}{2} \log \left(\frac{1+x}{1-x}\right) \\
        Q_1 (x) & = &  \frac{x}{2} \log \left(\frac{1+x}{1-x}\right) -1  \nonumber \\ 
        (k+1)Q_{k+1} (x)& = & (2k+1) Q_{k}(x) - k Q_{k-1}(x).  \nonumber
       \end{eqnarray}


    See also  Wikipedia :cite:p:`WikipediaFun132`, MathWorld :cite:p:`WolframFun132`, NIST :cite:p:`DLMFun132`,  BoostMath :cite:p:`BoostFun132`, :cite:t:`Ehrhardt2018` (3.7.15), Flint :cite:p:`FlintFun134`, Flint :cite:p:`FlintFun135`, Mpmath :cite:p:`MpmathFun133a`. 


    This function returns `Q^m_l (x)`, the associated Legendre functions of the second kind with `l \geq 0`, `l+m \geq 0` and `x \neq 1`, defined as

    .. math:: Q^m_l (x) = (-1)^m (1-x^2)^{m/2} \frac{d^m}{\mathrm{d}x^m} Q_{l} (x), \quad |x|<1,

    .. math:: Q^m_l (x) = (x^2-1)^{m/2} \frac{d^m}{\mathrm{d}x^m} Q_{l} (x), \quad |x|>1.





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; x = 0.7; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.legendre_q(n, x)))
        fpm:  0.260392098078458
        mpm:  0.260392098078458057628366459635950049062411910372227945265030967641194153266061226074686655
        dpm:  0.260392098078458057628366459635950049062411910372227945265030967641194153266061226074686655
        gpm:  0.26039209807845805762836645963595004906241191037222794526503096764119415326606122607468665498
        apm: [0.2603920980784580576283664596359500490624119103722279452650309676411941532660612260746867 +/- 5.27e-89]
     math53:  0.260392098078458
      sreal:  0.2603922
      dreal:  0.260392098078458
      ereal:  0.26039209807845805765
      qreal:  0.26039209807845805762836645963595
      oreal:  0.26039209807845805762836645963595004906241191037222794526503096764119416
      mreal:  0.260392098078458057628366459635950049062411910372227945265030967641194153266061226074686655
     sflint:  0.2603922
     dflint:  0.260392098078458
     eflint:  0.26039209807845805768
     qflint:  0.26039209807845805762836645963595
     oflint:  0.26039209807845805762836645963595004906241191037222794526503096764119415
     mflint:  0.260392098078458057628366459635950049062411910372227945265030967641194153266061226074686655
     aflint: [0.2603920980784580576283664596359500490624119103722279452650309676411941532660612260746867 +/- 6.51e-89]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.legendre_q(n, x)))
        fpm:  (5682.22574273818, -2756.39181924375)
        mpm:  (5682.225742738181668262151673482452173015, -2756.391819243749608037869721955792581085)
    cmath53:  (5682.22574273822, -2756.39181924377)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.legendre_q(n, x))))
        fpm:  5682.22574273818
        mpm:  5682.22574273818166826215167348245217301388854697257051059911676526881211228877201968989131
        dpm:  5682.22574273818166826215167348245217301388854697257051059911676526881211228877201968989131
        gpm:  5682.2257427381816682621516734824521730138885469725705105991167652688121122887720196898913095
        apm: [5682.22574273818166826215167348245217301388854697257051059911676526881211228877201968989 +/- 2.02e-84]
    cmath53:  5682.22574273822
    sflintc:  5682.23
    dflintc:  5682.22574273818
    eflintc:  5682.2257427381816726
    qflintc:  5682.22574273818166826215167348247
    oflintc:  5682.2257427381816682621516734824521730138885469725705105991167652688121
    mflintc:  5682.22574273818166826215167348245217301388854697257051059911676526881211228877201968989135
    aflintc: [5682.22574273818166826215167348245217301388854697257051059911676526881211228877201968989 +/- 3.44e-84]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.legendre_q(n, x))))
        fpm:  -2756.39181924375
        mpm:  -2756.39181924374960803786972195579258108414321873074416328121464497377520547167442011501236
        dpm:  -2756.39181924374960803786972195579258108414321873074416328121464497377520547167442011501236
        gpm:  -2756.3918192437496080378697219557925810841432187307441632812146449737752054716744201150123601
        apm: [-2756.391819243749608037869721955792581084143218730744163281214644973775205471674420115012 +/- 8.23e-85]
    cmath53:  -2756.39181924377
    sflintc:  -2756.395
    dflintc:  -2756.39181924375
    eflintc:  -2756.3918192437496109
    qflintc:  -2756.3918192437496080378697219558
    oflintc:  -2756.3918192437496080378697219557925810841432187307441632812146449737752
    mflintc:  -2756.39181924374960803786972195579258108414321873074416328121464497377520547167442011501239
    aflintc: [-2756.39181924374960803786972195579258108414321873074416328121464497377520547167442011501 +/- 3.78e-84]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C03_LegendrePoly/D03a_LegendreQReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C03_LegendrePoly/D03b_LegendreQCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C03_LegendrePoly/D03_LegendreQ.cs>`__. 








|newpage|

Associated Legendre function of the second kind, `Q^m_l(x)`
-------------------------------------------------------------------------------

.. method:: ctx.legendre_qlm(l, m, x)

    where ``ctx`` is ``math53``, ``ctxboost`` or ``ctxflint``.

    For generalization to hypergeometric functions, see https://en.wikipedia.org/wiki/Legendre_function#Solutions_of_the_differential_equation

    and https://en.wikipedia.org/wiki/Associated_Legendre_polynomials#Generalization_via_hypergeometric_functions




    Returns `\displaystyle Q_l^m(z) = \frac{\pi}{2 \sin(\pi m)} \left( \cos(\pi m) P_l^m(z) - \frac{\Gamma(1+m+l)}{\Gamma(1-m+l)} P_l^{-m}(z)\right)`, the (associated) Legendre function of the second kind of degree `l` and order `m`.

    Here `\displaystyle P_l^m(z)` is the Legendre function of the first kind of degree `l` and order `m`. The formula above should be understood as limit when `m` is an integer. Taking `m = 0` gives the ordinary Legendre function of the second kind, `Q_n(z)`.

    A different formula from Wikipedia:

    .. math:: Q_{\lambda}^{\mu}(z) = \frac{\sqrt{\pi}\ \Gamma(\lambda+\mu+1)}{2^{\lambda+1}\Gamma(\lambda+3/2)}\frac{1}{z^{\lambda+\mu+1}}(1-z^2)^{\mu/2} \,_2F_1 \left(\frac{\lambda+\mu+1}{2}, \frac{\lambda+\mu+2}{2}; \lambda+\frac{3}{2}; \frac{1}{z^2}\right)



    For integer `m`, `l \geq 0`, `l+m \geq 0` and `x \neq 1`, the function can be defined by

    .. math:: Q^m_l (x) = (-1)^m (1-x^2)^{m/2} \frac{d^m}{\mathrm{d}x^m} Q_{l} (x), 

    .. math:: Q^{-m}_l (x) = (x^2-1)^{m/2} \frac{(l-m)!}{(l+m)!} Q_{l}^m (x).

    The factor `(-1)^m` is omitted if `|x|>1`, see NIST :cite:p:`DLMFun132` (14.9.14).

    See also  Wikipedia :cite:p:`WikipediaFun132`, MathWorld :cite:p:`WolframFun132`, NIST :cite:p:`DLMFun132`,  BoostMath :cite:p:`BoostFun132`, :cite:t:`Ehrhardt2018` (3.7.16), Mpmath :cite:p:`MpmathFun133a`.


    
    Sets *res* to the associated Legendre function of the second kind
    evaluated for degree *n*, order *m*, and argument *z*.
    When *m* is zero, this reduces to the Legendre function `Q_n(z)`.

    Many different branch cut conventions appear in the literature.
    If *type* is 0, the version

    .. math ::

        Q_n^m(z) = \frac{\pi}{2 \sin(\pi m)}
            \left( \cos(\pi m) P_n^m(z) -
            \frac{\Gamma(1+m+n)}{\Gamma(1-m+n)} P_n^{-m}(z)\right)

    is computed, and if *type* is 1, the alternative version

    .. math ::

        \mathcal{Q}_n^m(z) = \frac{\pi}{2 \sin(\pi m)} e^{\pi i m}
            \left( \mathcal{P}_n^m(z) -
            \frac{\Gamma(1+m+n)}{\Gamma(1-m+n)} \mathcal{P}_n^{-m}(z)\right)

    is computed. Type 0 and type 1 respectively correspond to
    type 2 and type 3 in *Mathematica* and *mpmath*.





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; m = 3; x = 0.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.legendre_qlm(n, m, x)))
        fpm:  84.1117927182943
        mpm:  84.1117927182942865732947549816655694861455083893510693200081849025940691933986791439189422
        dpm:  84.1117927182942865732947549816655694861455083893510693200081849025940691933986791439189422
        gpm:  84.1117927182942865732947549816655694861455083893510693200081849025940691933986791439189422
        apm: [84.111792718294286573294754981665569486145508389351069320008184902594069193398679143918942 +/- 4.46e-88]
     math53:  84.1117927182943
     sflint:  84.11179
     dflint:  84.1117927182943
     eflint:  84.111792718294286574
     qflint:  84.1117927182942865732947549816656
     oflint:  84.111792718294286573294754981665569486145508389351069320008184902594069
     mflint:  84.1117927182942865732947549816655694861455083893510693200081849025940691933986791439189422
     aflint: [84.111792718294286573294754981665569486145508389351069320008184902594069193398679143918942 +/- 8.48e-88]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  m = 2.7; x = 1.3+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.legendre_plm(n, m, x)))
        fpm:  (-1707.11013945552, -3740.97092372944)
        mpm:  (-1707.110139455524676508827586231616408208, -3740.970923729435104938121982999704378803)
    cmath53:  (-1707.11013945553, -3740.97092372949)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  m = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.legendre_plm(n, m, x))))
        fpm:  -1707.11013945552
        mpm:  -1707.11013945552467650882758623161640820823637284090687989202916002371944277301641763231792
        dpm:  -1707.11013945552467650882758623161640820823637284090687989202916002371944277301641763231792
        gpm:  -1707.1101394555246765088275862316164082082363728409068798920291600237194427730164176323179201
        apm: [-1707.110139455524676508827586231616408208236372840906879892029160023719442773016417632 +/- 4.39e-82]
    cmath53:  -1707.11013945553
    sflintc:  -1707.11
    dflintc:  -1707.11013945552
    eflintc:  -1707.1101394555246763
    qflintc:  -1707.11013945552467650882758623162
    oflintc:  -1707.1101394555246765088275862316164082082363728409068798920291600237194
    mflintc:  -1707.11013945552467650882758623161640820823637284090687989202916002371944277301641763231792
    aflintc: [-1707.110139455524676508827586231616408208236372840906879892029160023719442773016417632 +/- 7.15e-82]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  m = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.legendre_plm(n, m, x))))
        fpm:  -3740.97092372944
        mpm:  -3740.97092372943510493812198299970437880295242293970386789500991569431916429181257928662763
        dpm:  -3740.97092372943510493812198299970437880295242293970386789500991569431916429181257928662763
        gpm:  -3740.9709237294351049381219829997043788029524229397038678950099156943191642918125792866276299
        apm: [-3740.970923729435104938121982999704378802952422939703867895009915694319164291812579287 +/- 4.94e-82]
    cmath53:  -3740.97092372949
    sflintc:  -3740.97
    dflintc:  -3740.97092372944
    eflintc:  -3740.9709237294351041
    qflintc:  -3740.9709237294351049381219829997
    oflintc:  -3740.9709237294351049381219829997043788029524229397038678950099156943192
    mflintc:  -3740.97092372943510493812198299970437880295242293970386789500991569431916429181257928662762
    aflintc: [-3740.970923729435104938121982999704378802952422939703867895009915694319164291812579287 +/- 7.70e-82]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C03_LegendrePoly/D04a_LegendreQlmReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C03_LegendrePoly/D04b_LegendreQlmCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C03_LegendrePoly/D04_LegendreQlm.cs>`__. 









|newpage|

Spherical harmonics, `Y_l^m(\theta, \phi)` 
-------------------------------------------------------------------------------

.. method:: ctx.spherical_y(l, m, theta, phi)

    where ``ctx`` is ``math53``, ``ctxboost`` or ``ctxflint``.

    Note: ctx.spherHarm(theta, phi, n, m), ctxboost.SphericalHarmonicR(theta, phi, n, m), ctxboost.SphericalHarmonicI(theta, phi, n, m)


    !!! l and m need to be integer !!!


    Returns `\displaystyle  Y_l^m(\theta,\phi) = \sqrt{\frac{2l+1}{4\pi}\frac{(l-m)!}{(l+m)!}} P_l^m(\cos \theta) e^{i m \phi}` the spherical harmonic, where  `\displaystyle P_l^m(z)` is the Legendre function of the first kind of degree `l` and order `m`, `\theta \in [0, \pi]` denotes the polar coordinate (ranging from the north pole to the south pole) and `\phi \in [0, 2 \pi]` denotes the azimuthal coordinate on a sphere. Care should be used since many different conventions for spherical coordinate variables are used.

    See also  Wikipedia :cite:p:`WikipediaFun138`, MathWorld :cite:p:`WolframFun138`, NIST :cite:p:`DLMFun138`,  BoostMath :cite:p:`BoostFun138`, :cite:t:`Ehrhardt2018` (3.7.17), Flint :cite:p:`FlintFun135`, Mpmath :cite:p:`MpmathFun138`. 




An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 7; m = 1; theta = 0.3; phi = 0.4; gui.setdps(40)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.cplxctx.fmt(ctx.spherical_y(n, m, theta, phi)))
        fpm:  (-0.556826776194905, -0.235422584987038)
        mpm:  (-0.556826776194904682839574421093621463912, -0.2354225849870377802955976574638228105149)
        dpm:  (-0.556826776194904682839574421093621463912, -0.2354225849870377802955976574638228105149)
        gpm:  (-0.556826776194904682839574421093621463911996, -0.235422584987037780295597657463822810514899)
        apm: ([-0.55682677619490468283957442109362146391 +/- 3.29e-39], [-0.23542258498703778029559765746382281051 +/- 5.42e-39])
     math53:  (-0.556826776194905, -0.235422584987038)
      sreal:  (-0.5568268, -0.2354226)
      dreal:  (-0.556826776194905, -0.235422584987038)
      ereal:  (-0.5568267761949046829, -0.23542258498703778033)
      qreal:  (-0.556826776194904682839574421093622, -0.235422584987037780295597657463823)
      oreal:  (-0.55682677619490468283957442109362146391198190664862511813910750674049775, -0.2354225849870377802955976574638228105148634703665925206578311990956707)
      mreal:  (-0.5568267761949046828395744210936214639121, -0.2354225849870377802955976574638228105149)
     sflint:  (-0.5568268, -0.2354226)
     dflint:  (-0.556826776194905, -0.235422584987038)
     eflint:  (-0.55682677619490468285, -0.23542258498703778029)
     qflint:  (-0.556826776194904682839574421093621, -0.235422584987037780295597657463823)
     oflint:  (-0.55682677619490468283957442109362146391198190664862511813910750674049778, -0.23542258498703778029559765746382281051486347036659252065783119909567072)
     mflint:  (-0.5568267761949046828395744210936214639094, -0.2354225849870377802955976574638228105138)
     aflint: ([-0.5568267761949046828395744210936214639 +/- 2.23e-38], [-0.23542258498703778029559765746382281051 +/- 9.18e-39])



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 7;  m = 3; theta = 0.3+2j; phi = 0.4+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.spherical_y(n, m, theta, phi)))
        fpm:  (286.952309611467, 223.474194853461)
        mpm:  (286.9523096114674277916763699342003168066, 223.4741948534606532111543009334489763739)
    cmath53:  (286.952309611467, 223.474194853461)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 7;  m = 3; theta = 0.3+2j; phi = 0.4+2j;  gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.spherical_y(n, m, theta, phi))))
        fpm:  286.952309611467
        mpm:  286.952309611467427791676369934200316806582070702575731518186897005661057866115350208997169
        dpm:  286.952309611467427791676369934200316806582070702575731518186897005661057866115350208997169
        gpm:  286.95230961146742779167636993420031680658207070257573151818689700566105786611535020899716898
        apm: [286.95230961146742779167636993420031680658207070257573151818689700566105786611535020899717 +/- 6.18e-87]
    cmath53:  286.952309611467
    sflintc:  286.9523
    dflintc:  286.952309611467
    eflintc:  286.95230961146742782
    qflintc:  286.9523096114674277916763699342
    oflintc:  286.95230961146742779167636993420031680658207070257573151818689700566106
    mflintc:  286.952309611467427791676369934200316806582070702575731518186897005661057866115350208997165
    aflintc: [286.9523096114674277916763699342003168065820707025757315181868970056610578661153502089972 +/- 5.04e-86]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 7;  m = 3; theta = 0.3+2j; phi = 0.4+2j;  gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.spherical_y(n, m, theta, phi))))
        fpm:  223.474194853461
        mpm:  223.474194853460653211154300933448976373907993846409084253496258282576318644373829367536523
        dpm:  223.474194853460653211154300933448976373907993846409084253496258282576318644373829367536523
        gpm:  223.47419485346065321115430093344897637390799384640908425349625828257631864437382936753652301
        apm: [223.47419485346065321115430093344897637390799384640908425349625828257631864437382936753652 +/- 6.00e-87]
    cmath53:  223.474194853461
    sflintc:  223.4742
    dflintc:  223.474194853461
    eflintc:  223.4741948534606532
    qflintc:  223.474194853460653211154300933449
    oflintc:  223.47419485346065321115430093344897637390799384640908425349625828257632
    mflintc:  223.474194853460653211154300933448976373907993846409084253496258282576318644373829367536519
    aflintc: [223.4741948534606532111543009334489763739079938464090842534962582825763186443738293675365 +/- 3.46e-86]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C03_LegendrePoly/D05a_SphericalHarmonicsReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C03_LegendrePoly/D05b_SphericalHarmonicsCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C03_LegendrePoly/D05_SphericalHarmonic.cs>`__. 








|newpage|


Toroidal harmonics `P^m_{l-1/2}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.toroidal_plm(l,m,x)

    Returns the toroidal harmonic  `P^m_{l-1/2}(x)`, which is an associated Legendre function `P^m_l(x)` of the first kind with half-integer degree. The current implementation is based on Amath and is restricted to `l,m=0,1; x>1`, using Legendre elliptic integrals or Bulirsch elliptic integrals for numerical evaluation.

    See also: https://mathworld.wolfram.com/ToroidalFunction.html

    See also: https://dlmf.nist.gov/14.19


    See also:  :cite:t:`Ehrhardt2018` (3.7.18).




An example:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; m = 3; x = 1.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.toroidal_plm(n, m, x)))
        fpm:  190.460219068109
        mpm:  190.460219068108685773448644004123657254290997530705602950513347747943101589537688942805676
        dpm:  190.460219068108685773448644004123657254290997530705602950513347747943101589537688942805676
        gpm:  190.46021906810868577344864400412365725429099753070560295051334774794310158953768894280567599
        apm: [190.46021906810868577344864400412365725429099753070560295051334774794310158953768894280568 +/- 5.36e-87]
     math53:  190.460219068109
     sflint:  190.4602
     dflint:  190.460219068109
     eflint:  190.46021906810868572
     qflint:  190.460219068108685773448644004124
     oflint:  190.4602190681086857734486440041236572542909975307056029505133477479431
     mflint:  190.460219068108685773448644004123657254290997530705602950513347747943101589537688942805676
     aflint: [190.46021906810868577344864400412365725429099753070560295051334774794310158953768894280568 +/- 7.57e-87]



The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C03_LegendrePoly/D06a_ToroidalPlmReal.py>`__,  and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C03_LegendrePoly/D06_ToroidalPlm.cs>`__. 







|newpage|


Toroidal harmonics `Q^m_{l-1/2}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.toroidal_qlm(l,m,x)

    Returns the toroidal harmonic `Q^m_{l-1/2}(x)`, which is an associated Legendre function `Q^m_l(x)` of the second kind with half-integer degree. The current implementation is based on Amath and is restricted to `l,m=0,1; x>1`, using Legendre elliptic integrals or Bulirsch elliptic integrals for numerical evaluation.

    See also: Majic (2019), https://mathworld.wolfram.com/ToroidalFunction.html

    See also:  :cite:t:`Ehrhardt2018` (3.7.18).


An example:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; m = 3; x = 1.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.toroidal_plm(n, m, x)))
        fpm:  -5.38355820545852
        mpm:  -5.38355820545852311173825912581934655618309087031271764105117599343474215568363182888057557
        dpm:  -5.38355820545852311173825912581934655618309087031271764105117599343474215568363182888057557
        gpm:  -5.3835582054585231117382591258193465561830908703127176410511759934347421556836318288805755696
        apm: [-5.3835582054585231117382591258193465561830908703127176410511759934347421556836318288806 +/- 6.55e-86]
     math53:  -5.38355820545852
     sflint:  -5.38356
     dflint:  -5.38355820545852
     eflint:  -5.3835582054585231137
     qflint:  -5.38355820545852311173825912581934
     oflint:  -5.3835582054585231117382591258193465561830908703127176410511759934347422
     mflint:  -5.38355820545852311173825912581934655618309087031271764105117599343474215568363182888057559
     aflint: [-5.383558205458523111738259125819346556183090870312717641051175993434742155683631828881 +/- 5.79e-85]



The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C03_LegendrePoly/D07a_ToroidalQlmReal.py>`__,  and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C03_LegendrePoly/D07_ToroidalQlm.cs>`__. 





