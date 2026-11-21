

.. |newpage| raw:: latex

   \newpage


.. |br| raw:: html

   <br />




|newpage|

Chebyshev, Gegenbauer and Jacobi polynomials
===============================================================================


Chebyshev polynomial (or function) of the first kind, `T_n(x)`
-------------------------------------------------------------------------------

.. method:: ctx.chebyshev_t(n, x)

    where ``ctx`` is ``math53``, ``ctxboost`` or ``ctxflint``.

    Returns `\displaystyle T_n(z) = {}_2F_1\left(-n,n,\frac{1}{2},\frac{1-z}{2}\right)`, the Chebyshev polynomial of the first kind.  The `T_n (x)` are orthogonal on the interval `(-1, 1)`, with respect to the weight function `w(x) = (1 - x^2 )^{-1/2}`. 

    For integer `n`, the following recursion can be used, with `T_n (x) = T_{-n} (x)`:

    .. math::
       :nowrap:

       \begin{eqnarray}
        T_0 (x) & = & 1 \\
        T_1 (x) & = & x \nonumber \\ 
        T_{n+1} (x)& = & 2x T_{n}(x) - T_{n-1}(x).  \nonumber
       \end{eqnarray}


    See also  Wikipedia :cite:p:`WikipediaFun136`, MathWorld :cite:p:`WolframFun136`, NIST :cite:p:`DLMFun134`,  BoostMath :cite:p:`BoostFun136`, :cite:t:`Ehrhardt2018` (3.7.1), Flint :cite:p:`FlintFun134`, Flint :cite:p:`FlintFun135`, Mpmath :cite:p:`MpmathFun136`, :cite:t:`Ehrhardt2018` (3.7.5).





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; x = 2.7; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.chebyshev_t(n, x)))
        fpm:  1915.66512
        mpm:  1915.66512
        dpm:  1915.66512
        gpm:  1915.6651200000000000000000000000000000000000000000000000000000000000000000000000000000000001
        apm: [1915.66512000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 7.72e-87]
     math53:  1915.66512
      sreal:  1915.665
      dreal:  1915.66512
      ereal:  1915.6651200000000003
      qreal:  1915.66512
      oreal:  1915.6651199999999999999999999999999999999999999999999999999999999999996
      mreal:  1915.66512
     sflint:  1915.665
     dflint:  1915.66512
     eflint:  1915.6651200000000002
     qflint:  1915.66512
     oflint:  1915.66512
     mflint:  1915.66512
     aflint: [1915.6651200000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.25e-86]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.chebyshev_t(n, x)))
        fpm:  (-7854.64278457654, -1755.63843088816)
        mpm:  (-7854.642784576544684668360760277879941641, -1755.638430888161577777763998247937327169)
    cmath53:  (-7854.64278457654, -1755.63843088816)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.chebyshev_t(n, x))))
        fpm:  -7854.64278457654
        mpm:  -7854.64278457654468466836076027787994164159149874942193831462978399995976618529205233946686
        dpm:  -7854.64278457654468466836076027787994164159149874942193831462978399995976618529205233946686
        gpm:  -7854.6427845765446846683607602778799416415914987494219383146297839999597661852920523394668599
        apm: [-7854.642784576544684668360760277879941641591498749421938314629783999959766185292052339467 +/- 2.50e-85]
    cmath53:  -7854.64278457654
    sflintc:  -7854.642
    dflintc:  -7854.64278457654
    eflintc:  -7854.6427845765446838
    qflintc:  -7854.64278457654468466836076027788
    oflintc:  -7854.6427845765446846683607602778799416415914987494219383146297839999597
    mflintc:  -7854.64278457654468466836076027787994164159149874942193831462978399995976618529205233946681
    aflintc: [-7854.642784576544684668360760277879941641591498749421938314629783999959766185292052339467 +/- 4.00e-85]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.chebyshev_t(n, x))))
        fpm:  -1755.63843088816
        mpm:  -1755.63843088816157777776399824793732716921726528686412775682877830515168031873271473121741
        dpm:  -1755.63843088816157777776399824793732716921726528686412775682877830515168031873271473121741
        gpm:  -1755.63843088816157777776399824793732716921726528686412775682877830515168031873271473121741
        apm: [-1755.6384308881615777777639982479373271692172652868641277568287783051516803187327147312174 +/- 6.56e-86]
    cmath53:  -1755.63843088816
    sflintc:  -1755.637
    dflintc:  -1755.63843088816
    eflintc:  -1755.6384308881615768
    qflintc:  -1755.63843088816157777776399824793
    oflintc:  -1755.6384308881615777777639982479373271692172652868641277568287783051515
    mflintc:  -1755.63843088816157777776399824793732716921726528686412775682877830515168031873271473121737
    aflintc: [-1755.638430888161577777763998247937327169217265286864127756828778305151680318732714731217 +/- 5.18e-85]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D01a_ChebyshevTReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D01b_ChebyshevTCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C02_ChebyshevPoly/D01_ChebyshevT.cs>`__. 










|newpage|

Chebyshev polynomial of the second kind, `U_n(x)`
-------------------------------------------------------------------------------

.. method:: ctx.chebyshev_u(n, x)

    where ``ctx`` is ``math53``, ``ctxboost`` or ``ctxflint``.

    Returns `\displaystyle U_n(z) = (n+1) {}_2F_1\left(-n,n+2,\frac{3}{2},\frac{1-z}{2}\right)`, the Chebyshev polynomial of the second kind. The `U_n (x)` are orthogonal on the interval `(-1, 1)`, with respect to the weight function `w(x) = (1 - x^2 )^{1/2}`.

    For integer `n`, the following recursion can be used, with  `U_{-1} (x) = 0` and `U_n (x) = -U_{-n-2} (x)`:

    .. math::
       :nowrap:

       \begin{eqnarray}
        U_0 (x) & = & 1 \\
        U_1 (x) & = & 2x \nonumber \\ 
        U_{n+1} (x)& = & 2x U_{n}(x) - U_{n-1}(x).  \nonumber
       \end{eqnarray}

    See also  Wikipedia :cite:p:`WikipediaFun136`, MathWorld :cite:p:`WolframFun137`, NIST :cite:p:`DLMFun134`, :cite:t:`Ehrhardt2018` (3.7.2), BoostMath :cite:p:`BoostFun136`, Flint :cite:p:`FlintFun134`, Flint :cite:p:`FlintFun135`, Mpmath :cite:p:`MpmathFun137`. 






An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; x = 2.7; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.chebyshev_u(n, x)))
        fpm:  3977.99424
        mpm:  3977.99424
        dpm:  3977.99424
        gpm:  3977.9942399999999999999999999999999999999999999999999999999999999999999999999999999999999998
        apm: [3977.9942400000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 9.81e-87]
     math53:  3977.99424
      sreal:  3977.995
      dreal:  3977.99424
      ereal:  3977.9942399999999996
      qreal:  3977.99424
      oreal:  3977.9942399999999999999999999999999999999999999999999999999999999999999
      mreal:  3977.99424
     sflint:  3977.995
     dflint:  3977.99424
     eflint:  3977.9942400000000002
     qflint:  3977.99424
     oflint:  3977.9942400000000000000000000000000000000000000000000000000000000000001
     mflint:  3977.99424
     aflint: [3977.9942400000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.67e-86]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.chebyshev_u(n, x)))
        fpm:  (157.912651254367, -326.358713184796)
        mpm:  (157.9126512543668742753297091465319282798, -326.3587131847961465096465150153361664313)
    cmath53:  (157.912651254367, -326.358713184796)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.chebyshev_u(n, x))))
        fpm:  157.912651254367
        mpm:  157.912651254366874275329709146531928279801444735977017866080766120305862782201873668214547
        dpm:  157.912651254366874275329709146531928279801444735977017866080766120305862782201873668214547
        gpm:  157.912651254366874275329709146531928279801444735977017866080766120305862782201873668214547
        apm: [157.91265125436687427532970914653192827980144473597701786608076612030586278220187366821455 +/- 8.83e-87]
    cmath53:  157.912651254367
    sflintc:  157.9126
    dflintc:  157.912651254367
    eflintc:  157.91265125436687423
    qflintc:  157.912651254366874275329709146532
    oflintc:  157.91265125436687427532970914653192827980144473597701786608076612030585
    mflintc:  157.912651254366874275329709146531928279801444735977017866080766120305862782201873668214544
    aflintc: [157.9126512543668742753297091465319282798014447359770178660807661203058627822018736682145 +/- 5.53e-86]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.chebyshev_u(n, x))))
        fpm:  -326.358713184796
        mpm:  -326.358713184796146509646515015336166431295239599196457807436101119576255584634146937361598
        dpm:  -326.358713184796146509646515015336166431295239599196457807436101119576255584634146937361598
        gpm:  -326.35871318479614650964651501533616643129523959919645780743610111957625558463414693736159802
        apm: [-326.35871318479614650964651501533616643129523959919645780743610111957625558463414693736160 +/- 7.53e-87]
    cmath53:  -326.358713184796
    sflintc:  -326.3587
    dflintc:  -326.358713184796
    eflintc:  -326.35871318479614647
    qflintc:  -326.358713184796146509646515015336
    oflintc:  -326.35871318479614650964651501533616643129523959919645780743610111957625
    mflintc:  -326.358713184796146509646515015336166431295239599196457807436101119576255584634146937361596
    aflintc: [-326.3587131847961465096465150153361664312952395991964578074361011195762555846341469373616 +/- 1.47e-86]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D02a_ChebyshevUReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D02b_ChebyshevUCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C02_ChebyshevPoly/D02_ChebyshevU.cs>`__. 










|newpage|


Chebyshev polynomials of the third kind, `V_n(x)`
-------------------------------------------------------------------------------

.. method:: ctx.chebyshev_v(n,x) 

    Returns `\displaystyle V_n(x)`, the Chebyshev polynomial of the first kind.  The `V_n (x)` are orthogonal on the interval `(-1, 1)`, with respect to the weight function `w(x) = (1 + x^2 )^{1/2}  (1 - x)^{-1/2}`. 



    The function can also be calculated as `\displaystyle V_n(x) = (-1)^n (2n+1) {}_2F_1\left(-n,n+1,\frac{3}{2},\frac{1+x}{2}\right)`, which allows for complex `n` and `x`.


    We also have `\displaystyle V_n(x) = \sqrt{\frac{2}{1+x}} T_{2n+1} \left( \sqrt{\frac{x+1}{2}} \right)` for `x \ge 0`, and `V_n (x) = (-1)^n W_{n}(-x)` for `x < 0`. 


    For integer `n` and real `x`, the following recursion can be used, with `V_{-n-1}(x) = V_{n}(x)`:

    .. math::
       :nowrap:

       \begin{eqnarray}
        V_0 (x) & = & 1 \\
        V_1 (x) & = & 2x-1 \nonumber \\ 
        V_{n+1} (x)& = & 2x V_{n}(x) - V_{n-1}(x).  \nonumber
       \end{eqnarray}


    See also  Wikipedia :cite:p:`WikipediaFun136`, MathWorld :cite:p:`WolframFun136`, NIST :cite:p:`DLMFun134`, :cite:t:`Ehrhardt2018` (3.7.3).




An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; x = 2.7; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.chebyshev_v(n, x)))
        fpm:  3214.16864
        mpm:  3214.16864
        dpm:  3214.16864
        gpm:  3214.1686399999999999999999999999999999999999999999999999999999999999999999999999999999999999
        apm: [3214.1686400000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 3.51e-86]
     math53:  3214.16864
      sreal:  3214.171
      dreal:  3214.16864
      ereal:  3214.1686399999999992
      qreal:  3214.16863999999999999999999999999
      oreal:  3214.1686400000000000000000000000000000000000000000000000000000000000004
      mreal:  3214.16863999999999999999999999999999999999999999999999999999999999999999999999999999999999
     sflint:  3214.169
     dflint:  3214.16864
     eflint:  3214.1686400000000003
     qflint:  3214.16864
     oflint:  3214.16864
     mflint:  3214.16864
     aflint: [3214.168640000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.45e-85]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.chebyshev_v(n, x)))
        fpm:  (-1185.75663977753, 1790.08258773879)
        mpm:  (-1185.756639777526012205413903683887524529, 1790.082587738785661448376174962603415785)
    cmath53:  (-1185.75663977753, 1790.08258773878)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.chebyshev_v(n, x))))
        fpm:  -1185.75663977753
        mpm:  -1185.75663977752601220541390368388752452907486682303431197960337545280103684356447925726564
        dpm:  -1185.75663977752601220541390368388752452907486682303431197960337545280103684356447925726564
        gpm:  -1185.7566397775260122054139036838875245290748668230343119796033754528010368435644792572656401
        apm: [-1185.75663977752601220541390368388752452907486682303431197960337545280103684356447925727 +/- 5.12e-84]
    cmath53:  -1185.75663977753
    sflintc:  -1185.757
    dflintc:  -1185.75663977753
    eflintc:  -1185.7566397775260129
    qflintc:  -1185.75663977752601220541390368389
    oflintc:  -1185.756639777526012205413903683887524529074866823034311979603375452801
    mflintc:  -1185.75663977752601220541390368388752452907486682303431197960337545280103684356447925726565
    aflintc: [-1185.75663977752601220541390368388752452907486682303431197960337545280103684356447925727 +/- 6.89e-84]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.chebyshev_v(n, x))))
        fpm:  1790.08258773879
        mpm:  1790.08258773878566144837617496260341578497949261744561553203668130479439440205654728709187
        dpm:  1790.08258773878566144837617496260341578497949261744561553203668130479439440205654728709187
        gpm:  1790.0825877387856614483761749626034157849794926174456155320366813047943944020565472870918699
        apm: [1790.082587738785661448376174962603415784979492617445615532036681304794394402056547287092 +/- 9.27e-85]
    cmath53:  1790.08258773878
    sflintc:  1790.082
    dflintc:  1790.08258773879
    eflintc:  1790.0825877387856607
    qflintc:  1790.0825877387856614483761749626
    oflintc:  1790.0825877387856614483761749626034157849794926174456155320366813047944
    mflintc:  1790.08258773878566144837617496260341578497949261744561553203668130479439440205654728709186
    aflintc: [1790.08258773878566144837617496260341578497949261744561553203668130479439440205654728709 +/- 4.43e-84]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D03a_ChebyshevVReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D03b_ChebyshevVCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C02_ChebyshevPoly/D03_ChebyshevV.cs>`__. 









|newpage|

Chebyshev polynomials of the fourth kind, `W_n(x)`
-------------------------------------------------------------------------------

.. method:: ctx.chebyshev_w(n,x)

    Returns `\displaystyle W_k(z)`, the Chebyshev polynomial of the fourth kind of degree `n \ge 0`.  The `W_n (x)` are orthogonal on the interval `(-1, 1)`, with respect to the weight function `w(x) = (1 - x)^{1/2} (1 + x^2 )^{-1/2}`. 


    The function can also be calculated as `\displaystyle W_n(z) = (-1)^n {}_2F_1\left(-n,n+1,\frac{1}{2},\frac{1+x}{2}\right)`, which allows for complex `n` and `x`.


    We also have `\displaystyle W_n(x) = U_{2n} \left( \sqrt{\frac{x+1}{2}} \right)` for `x \ge 0`, and `W_n (x) = (-1)^n V_{n}(-x)` for `x < 0`. 



    For integer `n`, the following recursion can be used, with `W_{-n-1}(x) = -W_{n}(x)`:

    .. math::
       :nowrap:

       \begin{eqnarray}
        W_0 (x) & = & 1 \\
        W_1 (x) & = & 2x+1 \nonumber \\ 
        W_{n+1} (x)& = & 2x W_{n}(x) - W_{n-1}(x).  \nonumber
       \end{eqnarray}


    See also  Wikipedia :cite:p:`WikipediaFun136`, MathWorld :cite:p:`WolframFun136`, NIST :cite:p:`DLMFun134`, :cite:t:`Ehrhardt2018` (3.7.4).




An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; x = 2.7; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.chebyshev_w(n, x)))
        fpm:  4741.81984
        mpm:  4741.81984
        dpm:  4741.81984
        gpm:  4741.8198399999999999999999999999999999999999999999999999999999999999999999999999999999999997
        apm: [4741.8198400000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 3.56e-86]
     math53:  4741.81984
      sreal:  4741.823
      dreal:  4741.81984
      ereal:  4741.819840000000001
      qreal:  4741.81983999999999999999999999999
      oreal:  4741.81984
      mreal:  4741.81983999999999999999999999999999999999999999999999999999999999999999999999999999999998
     sflint:  4741.82
     dflint:  4741.81984
     eflint:  4741.8198400000000006
     qflint:  4741.81984
     oflint:  4741.81984
     mflint:  4741.81984
     aflint: [4741.819840000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.97e-85]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.chebyshev_w(n, x)))
        fpm:  (1057.60695888758, -2503.77959889134)
        mpm:  (1057.606958887578596779165388356140473884, -2503.77959889133825010072338452581155953)
    cmath53:  (1057.60695888758, -2503.77959889133)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.chebyshev_w(n, x))))
        fpm:  1057.60695888758
        mpm:  1057.60695888757859677916538835614047388371752802989485022230168228130010401507215341028023
        dpm:  1057.60695888757859677916538835614047388371752802989485022230168228130010401507215341028023
        gpm:  1057.60695888757859677916538835614047388371752802989485022230168228130010401507215341028023
        apm: [1057.60695888757859677916538835614047388371752802989485022230168228130010401507215341028 +/- 1.13e-84]
    cmath53:  1057.60695888758
    sflintc:  1057.608
    dflintc:  1057.60695888758
    eflintc:  1057.6069588875785978
    qflintc:  1057.60695888757859677916538835614
    oflintc:  1057.6069588875785967791653883561404738837175280298948502223016822813001
    mflintc:  1057.60695888757859677916538835614047388371752802989485022230168228130010401507215341028024
    aflintc: [1057.60695888757859677916538835614047388371752802989485022230168228130010401507215341028 +/- 3.22e-84]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  x = 2.7+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.chebyshev_w(n, x))))
        fpm:  -2503.77959889134
        mpm:  -2503.77959889133825010072338452581155953061485413174896873361227541233403021767389141527855
        dpm:  -2503.77959889133825010072338452581155953061485413174896873361227541233403021767389141527855
        gpm:  -2503.7795988913382501007233845258115595306148541317489687336122754123340302176738914152785498
        apm: [-2503.77959889133825010072338452581155953061485413174896873361227541233403021767389141528 +/- 2.51e-84]
    cmath53:  -2503.77959889133
    sflintc:  -2503.779
    dflintc:  -2503.77959889134
    eflintc:  -2503.7795988913382492
    qflintc:  -2503.77959889133825010072338452581
    oflintc:  -2503.779598891338250100723384525811559530614854131748968733612275412334
    mflintc:  -2503.77959889133825010072338452581155953061485413174896873361227541233403021767389141527854
    aflintc: [-2503.77959889133825010072338452581155953061485413174896873361227541233403021767389141528 +/- 4.97e-84]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D04a_ChebyshevWReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D04b_ChebyshevWCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C02_ChebyshevPoly/D04_ChebyshevW.cs>`__. 












|newpage|

Gegenbauer (ultraspherical) polynomial, `C_{n}^{\alpha}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.gegenbauer_c(n, alpha, x)

    where ``ctx`` is ``math53``, ``ctxboost`` or ``ctxflint``.


    Returns `\displaystyle C_n^{(a)}(z)`, the Gegenbauer polynomial of degree `n` with parameter `a`. The Gegenbauer polynomials are orthogonal on the interval `(-1, 1)`, with respect to the weight function `w(x) = (1 - x^2)^{a-1/2}` .

    If `a \neq 0` the function uses the recurrence formulas

    .. math::
       :nowrap:

       \begin{eqnarray}
        C^{(a)}_0 (x) & = & 1 \\
        C^{(a)}_1 (x) & = & 2ax \nonumber \\ 
        nC^{(a)}_n (x)& = & 2(n+a-1)x C^{(a)}_{n-1}(x) - (n+2a-2)  C^{(a)}_{n-2}(x).  \nonumber
       \end{eqnarray}

    For `a = 0` the result can be expressed in Chebyshev polynomials: `\displaystyle C^{(0)}_0 (x) =  1, \quad  C^{(0)}_n (x) =  2/n T_n(x)`.

    See also  Wikipedia :cite:p:`WikipediaFun139`, MathWorld :cite:p:`WolframFun139`, NIST :cite:p:`DLMFun134`,  BoostMath :cite:p:`BoostFun139`, :cite:t:`Ehrhardt2018` (3.7.6), Flint :cite:p:`FlintFun134`, Flint :cite:p:`FlintFun135`, Mpmath :cite:p:`MpmathFun139`. 


    The function can also be expressed as

    .. math ::

        C_n^{a}(z)=\frac{(2 a)_n}{\Gamma(n+1)} {}_2F_1\left(-n,2 a+n,a+\frac{1}{2},\frac{1-z}{2}\right).

    For nonnegative integer *n*, this is a polynomial in *a* and *z*,
    even when the parameters are such that the hypergeometric series
    is undefined. In such cases, the polynomial is evaluated using
    direct methods.





An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; lambda1 = 2.7; x = 1.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.gegenbauer_c(n, lambda1, x)))
        fpm:  1052.46460052136
        mpm:  1052.46460052136
        dpm:  1052.46460052136
        gpm:  1052.46460052136
        apm: [1052.46460052136000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 6.99e-87]
     math53:  1052.46460052136
      sreal:  1052.464
      dreal:  1052.46460052136
      ereal:  1052.4646005213599995
      qreal:  1052.46460052136
      oreal:  1052.46460052136
      mreal:  1052.46460052136
     sflint:  1052.464
     dflint:  1052.46460052136
     eflint:  1052.4646005213599999
     qflint:  1052.46460052136
     oflint:  1052.46460052136
     mflint:  1052.46460052135999999999999999999999999999999999999999999999999999999999999999999999999999
     aflint: [1052.4646005213600000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.02e-86]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  lambda1 = 2.7; x = 1.3+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.gegenbauer_c(n, lambda1, x)))
        fpm:  (-0.142396171103226, 0.0419948938921326)
        mpm:  (-0.1423961711032261952231571044309736950272, 0.04199489389213257093336910431708196498507)
    cmath53:  (-0.142396171103225, 0.0419948938921321)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  lambda1 = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.gegenbauer_c(n, lambda1, x))))
        fpm:  -0.142396171103226
        mpm:  -0.14239617110322619522315710443097369502721262303233410786367036461963158471671881781078578
        dpm:  -0.14239617110322619522315710443097369502721262303233410786367036461963158471671881781078578
        gpm:  -0.14239617110322619522315710443097369502721262303233410786367036461963158471671881781078578001
        apm: [-0.142396171103226195223157104430973695027212623032334107863670364619631584716718817810786 +/- 4.00e-88]
    cmath53:  -0.142396171103225
    sflintc:  -0.1423959
    dflintc:  -0.142396171103225
    eflintc:  -0.14239617110322619495
    qflintc:  -0.142396171103226195223157104430973
    oflintc:  -0.14239617110322619522315710443097369502721262303233410786367036461963154
    mflintc:  -0.142396171103226195223157104430973695027212623032334107863670364619631584716718817810785774
    aflintc: [-0.142396171103226195223157104430973695027212623032334107863670364619631584716718817810786 +/- 8.32e-88]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = -5.1;  lambda1 = 2.7; x = 1.3+2j; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.gegenbauer_c(n, lambda1, x))))
        fpm:  0.0419948938921326
        mpm:  0.0419948938921325709333691043170819649850823981769272235809152340554874288451499562969439586
        dpm:  0.0419948938921325709333691043170819649850823981769272235809152340554874288451499562969439586
        gpm:  0.041994893892132570933369104317081964985082398176927223580915234055487428845149956296943958602
        apm: [0.041994893892132570933369104317081964985082398176927223580915234055487428845149956296944 +/- 1.91e-88]
    cmath53:  0.0419948938921321
    sflintc:  0.04199484
    dflintc:  0.0419948938921324
    eflintc:  0.041994893892132570881
    qflintc:  0.0419948938921325709333691043170818
    oflintc:  0.04199489389213257093336910431708196498508239817692722358091523405548742
    mflintc:  0.0419948938921325709333691043170819649850823981769272235809152340554874288451499562969439578
    aflintc: [0.041994893892132570933369104317081964985082398176927223580915234055487428845149956296944 +/- 5.43e-88]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D05a_GegenbauerCReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D05b_GegenbauerCCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C02_ChebyshevPoly/D05_GegenbauerC.cs>`__. 












|newpage|

Jacobi polynomials, `P_{n}^{(a, b)}(x)`
-------------------------------------------------------------------------------

.. method:: ctx.jacobi_p(n, a, b, x)

    where ``ctx`` is ``math53``, ``ctxboost`` or ``ctxflint``.

    Returns `\displaystyle P_n^{(a,b)}(x)`, the Jacobi polynomial of degree `n \geq 0` with parameters `(a, b)`, where `a, b` should be greater than `-1`, and `a + b` must not be an integer less than `-1`. Jacobi polynomials are orthogonal on the interval `(-1, 1)`, with respect to the weight function `w(x) = (1 - x)^a (1 + x)^b`, if `a, b` are greater than `-1`.

    The cases `n \leq 1` are computed with the explicit formulas

    .. math:: P^{(a,b)}_0= 1, \quad   2P^{(a,b)}_1= (a - b) + (a + b + 2)x,

    and for `n > 1` there are the somewhat complicated recurrence relations

    .. math::
       :nowrap:

       \begin{eqnarray}
        P^{(a,b)}_{n+1} & = &  (A_n x + B_n)P^{(a,b)}_n - C_n P^{(a,b)}_{n-1} \\
        A_n & = & \frac{(2n + a + b + 1)(2n + a + b + 2)}{2(n + 1)(n + a + b + 1)}  \nonumber  \\
        B_n & = & \frac{(a^2 - b^2 )(2n + a + b + 1)}{2(n + 1)(n + a + b + 1)(2n + a + b)}  \nonumber \\ 
        C_n & = & \frac{(n + a)(n + b)(2n + a + b + 2)}{(n + 1)(n + a + b + 1)(2n + a + b)} .  \nonumber
       \end{eqnarray}


    See also  Wikipedia :cite:p:`WikipediaFun140`, MathWorld :cite:p:`WolframFun140`, NIST :cite:p:`DLMFun134`,  BoostMath :cite:p:`BoostFun140`, :cite:t:`Ehrhardt2018` (3.7.9), Mpmath :cite:p:`MpmathFun140`. 



    The function can also be expressed as

    .. math ::

        P_n^{(a,b)}(x)=\frac{(a+1)_n}{\Gamma(n+1)} {}_2F_1\left(-n,n+a+b+1,a+1,\frac{1-x}{2}\right).

    For nonnegative integer *n*, this is a polynomial in *a*, *b* and *z*,
    even when the parameters are such that the hypergeometric series
    is undefined. In such cases, the polynomial is evaluated using
    direct methods.




An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; a = 2.7; b = 1.3; x = 0.4; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.jacobi_p(n, a, b, x)))
        fpm:  -1.03801775
        mpm:  -1.03801775
        dpm:  -1.03801775
        gpm:  -1.03801775
        apm: [-1.03801775000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 2.07e-87]
     math53:  -1.03801775
      sreal:  -1.038018
      dreal:  -1.03801775
      ereal:  -1.0380177500000000001
      qreal:  -1.03801775
      oreal:  -1.03801775
      mreal:  -1.03801775
     sflint:  -1.038018
     dflint:  -1.03801775
     eflint:  -1.0380177500000000001
     qflint:  -1.03801775
     oflint:  -1.03801775
     mflint:  -1.03801775000000000000000000000000000000000000000000000000000000000000000000000000000000005
     aflint: [-1.03801775000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 7.13e-87]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5.1;  a = 2.7; b = 1.3; x = 6.4+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.jacobi_p(n, a, b, x)))
        fpm:  (44755.4332180177, 1163418.50559679)
        mpm:  (44755.43321801771524037532421993076690495, 1163418.505596794198703626552034313272436)
    cmath53:  (44755.4332180181, 1163418.5055968)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5.1;  a = 2.7; b = 1.3; x = 6.4+2j;  gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.jacobi_p(n, a, b, x))))
        fpm:  44755.4332180177
        mpm:  44755.433218017715240375324219930766904942379318416888757725177912005415519986447720879139
        dpm:  44755.433218017715240375324219930766904942379318416888757725177912005415519986447720879139
        gpm:  44755.433218017715240375324219930766904942379318416888757725177912005415519986447720879139001
        apm: [44755.433218017715240375324219930766904942379318416888757725177912005415519986447720879 +/- 3.40e-82]
    cmath53:  44755.4332180181
    sflintc:  NaN
    dflintc:  44755.4332180179
    eflintc:  44755.433218017715287
    qflintc:  44755.4332180177152403753242199309
    oflintc:  44755.433218017715240375324219930766904942379318416888757725177912005423
    mflintc:  44755.4332180177152403753242199307669049423793184168887577251779120054155199864477208791411
    aflintc: [44755.433218017715240375324219930766904942379318416888757725177912005415519986447720879 +/- 9.13e-82]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5.1;  a = 2.7; b = 1.3; x = 6.4+2j;  gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.jacobi_p(n, a, b, x))))
        fpm:  1163418.50559679
        mpm:  1163418.50559679419870362655203431327243647960982608079265418896574655121870472650423367654
        dpm:  1163418.50559679419870362655203431327243647960982608079265418896574655121870472650423367654
        gpm:  1163418.5055967941987036265520343132724364796098260807926541889657465512187047265042336765399
        apm: [1163418.50559679419870362655203431327243647960982608079265418896574655121870472650423368 +/- 4.01e-81]
    cmath53:  1163418.5055968
    sflintc:  NaN
    dflintc:  1163418.50559679
    eflintc:  1163418.5055967941985
    qflintc:  1163418.50559679419870362655203431
    oflintc:  1163418.5055967941987036265520343132724364796098260807926541889657465512
    mflintc:  1163418.5055967941987036265520343132724364796098260807926541889657465512187047265042336765
    aflintc: [1163418.50559679419870362655203431327243647960982608079265418896574655121870472650423368 +/- 5.57e-81]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D06a_JacobiPReal.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D06b_JacobiPCplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C02_ChebyshevPoly/D06_JacobiP.cs>`__. 









|newpage|

Zernike radial polynomials `R_n^m(r)`
-------------------------------------------------------------------------------

.. method:: ctx.zernike_r(n,m,r)

    Returns the Zernike radial polynomial `R_n^m(r)`, with  `r \ge 0`, and  `n \ge m \ge 0`, `n-m` even, zero otherwise. The orthogonality relation is

    .. math :: \int_0^1 R_n^m(r) R_{n'}^m(r) r  \, \mathrm{d}r = \frac{1}{2(n+1)} \delta_{nn'}.

    .. math :: R_n^m(r) = (-1)^{(n-m)/2} r^m P_{(n-m)/2}^{(m,0)}(1-2r^2) = r^m P_{(n-m)/2}^{(0,m)}(2r^2-1).


    See also: http://mathworld.wolfram.com/ZernikePolynomial.html

    See also https://en.wikipedia.org/wiki/Zernike_polynomials

    See also   :cite:t:`Ehrhardt2018` (3.7.20).




An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> n = 5; m = 1; x = 1.3; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noipm_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.zernike_r(n, m, x)))
        fpm:  14.6653
        mpm:  14.6653
        dpm:  14.6653
        gpm:  14.665300000000000000000000000000000000000000000000000000000000000000000000000000000000000001
        apm: [14.6653000000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 4.88e-89]
     math53:  14.6653
      sreal:  14.66529
      dreal:  14.6653
      ereal:  14.665299999999999995
      qreal:  14.6653
      oreal:  14.6653
      mreal:  14.6653
     sflint:  14.66529
     dflint:  14.6653
     eflint:  14.665299999999999995
     qflint:  14.6653
     oflint:  14.6653
     mflint:  14.6653
     aflint: [14.665300000000000000000000000000000000000000000000000000000000000000000000000000000000000 +/- 1.52e-88]



The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C02_ChebyshevPoly/D07a_ZernikeRReal.py>`__,  and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C02_ChebyshevPoly/D07_ZernikeR.cs>`__. 












