

.. |newpage| raw:: latex

   \newpage


.. |br| raw:: html

   <br />




Gauss Hypergeometric Function `\,_2F_1`
===============================================================================



.. _rst_mpm_hyp2f1: 

Gauss Hypergeometric Function, `{}_2F_1(a,b;c;x)`
--------------------------------------------------------------------------------

.. method:: ctx.hyperg_2f1(a, b, c, x)

    where ``ctx`` is ``math53`` or ``ctxflint``.

    Note: ctx.hyperg2F1(a, b, c, x)


    Returns `\displaystyle  \,_2F_1(a,b,c,x) = \sum_{k=0}^{\infty} \frac{(a)_k (b)_k}{(c)_k} \frac{x^k}{k!}`, the Gauss hypergeometric function, defined for `|x| < 1`.

    See also  Wikipedia :cite:p:`WikipediaFun92`, MathWorld :cite:p:`WolframFun92`, NIST :cite:p:`DLMFun92`, :cite:t:`Ehrhardt2018` (3.8.1), BoostMath :cite:p:`BoostFun92`, Flint :cite:p:`FlintFun92`, Flint :cite:p:`FlintFun92a`, Mpmath :cite:p:`MpmathFun92`. 


    Except for special cases it is required that `-c \ne \mathbb{N}`. For `x > 1` the function is generally complex and not implemented in AMath; but if `a` or `b` is a non-positive integer, then `\,_2F_1(a,b,c,x)` becomes a polynomial in `x` and there is no restriction on `x`. 

    Special values are `\,_2F_1(0,b,c,x) = \,_2F_1(a,0,c,x) = \,_2F_1(a,b,c,0) = 1` and, if `c-a-b>0`, `\displaystyle  \,_2F_1(a,b,c,1) = \frac{\Gamma(c)\Gamma(c-a-b)}{\Gamma(c-a)\Gamma(c-b)}`.

    In AMath the analytic continuation is done using one or two linear transformations: For all `x < 1` :cite:t:`Abramowitz1970` equations (15.3.3-5) are used, and for `0 < x < 1` if `c` and `c - a - b` are no integers  :cite:t:`Abramowitz1970` equation (15.3.6). For `c = a+b \pm m, (m = 0, 1, \ldots)` the (complicated) formulas from :cite:t:`Abramowitz1970` (15.3.10-12) are implemented. If `a = -m` is a negative integer (or `b` with `a` and `b` swapped, or both and `a \ge b)` the limiting cases for the (polynomial) transformations are implemented as in  :cite:t:`Abramowitz1970` equations (15.8.6/7).


    This calls ``arb_hypgeom_2f1`` or ``acb_hypgeom_2f1``

    Returns the Gauss hypergeometric function `{}_2F_1(a, b; c; z)`.

    The Gauss hypergeometric function `{}_2F_1` is defined for `| z | < 1` by the series 


    .. math:: {}_2F_1(a,b;c;z) = \sum_{k=0}^\infty\frac{(a)_k(b)_k}{(c)_k}\cdot\frac{z^k}{k!}




    |01a_TestHypergeom2F1_re| `\quad` |01b_TestHypergeom2F1_im| `\quad` |01c_TestHypergeom2F1_abs|

    .. |01a_TestHypergeom2F1_re| image:: ../_static/ExplicitSurfaces/CplxpFq/01a_TestHypergeom2F1_re.3D.xml.jpg
       :width: 30 %

    .. |01b_TestHypergeom2F1_im| image:: ../_static/ExplicitSurfaces/CplxpFq/01b_TestHypergeom2F1_im.3D.xml.jpg
       :width: 30 %

    .. |01c_TestHypergeom2F1_abs| image:: ../_static/ExplicitSurfaces/CplxpFq/01c_TestHypergeom2F1_abs.3D.xml.jpg
       :width: 30 %


       

    **3D wpf plot**: real part (left figure), imaginary part (middle figure) and absolute value with color-coded phase (right figure) of the complex sine function `z = \sin(x + iy)`, with `-6 \le x \le 6` (blue axis), `-6 \le y \le 6` (red axis), `-10 \le z \le 10` (green axis). Function values are :ref:`loglog-transformed <rst_mpm_loglog_transformation>`.







An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1; b = 2.7; c = 1.3; x = 0.4; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.hyperg_2f1(a, b, c, x)))
        fpm:  77.1895292524782
        mpm:  77.1895292524782335908748867844514841439952026059873202962916946684790137882736476466479687
        dpm:  77.1895292524782335908748867844514841439952026059873202962916946684790137882736476466479687
        gpm:  77.189529252478233590874886784451484143995202605987320296291694668479013788273647646647968702
        apm: [77.1895292524782335908748867844514841439952026059873202962916946684790137882736476466480 +/- 5.22e-86]
     math53:  77.1895292524783
     sflint:  77.18954
     dflint:  77.1895292524783
     eflint:  77.189529252478233601
     qflint:  77.1895292524782335908748867844515
     oflint:  77.189529252478233590874886784451484143995202605987320296291694668479014
     mflint:  77.1895292524782335908748867844514841439952026059873202962916946684790137882736476466479683
     aflint: [77.189529252478233590874886784451484143995202605987320296291694668479013788273647646648 +/- 1.13e-85]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1;  b = 2.7; c = 1.3; x = 6.4+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.hyperg_2f1(a, b, c, x)))
        fpm:  (0.00059695079724092, -0.000151875587006689)
        mpm:  (0.0005969507972409198444571617338319322294025, -0.00015187558700668913840969962058787540775)
    cmath53:  (0.00059695079724092, -0.000151875587006689)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1;  b = 2.7; c = 1.3; x = 6.4+2j;  gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.hyperg_2f1(a, b, c, x))))
        fpm:  0.00059695079724092
        mpm:  0.000596950797240919844457161733831932229402499792162290053490039876653338204576936536146900574
        dpm:  0.000596950797240919844457161733831932229402499792162290053490039876653338204576936536146900574
        gpm:  0.00059695079724091984445716173383193222940249979216229005349003987665333820457693653614690057395
        apm: [0.000596950797240919844457161733831932229402499792162290053490039876653338204576936536146901 +/- 5.78e-91]
    cmath53:  0.00059695079724092
    sflintc:  0.0005969509
    dflintc:  0.00059695079724092
    eflintc:  0.00059695079724091984457
    qflintc:  0.000596950797240919844457161733831932
    oflintc:  0.0005969507972409198444571617338319322294024997921622900534900398766533382
    mflintc:  0.000596950797240919844457161733831932229402499792162290053490039876653338204576936536146900568
    aflintc: [0.000596950797240919844457161733831932229402499792162290053490039876653338204576936536146901 +/- 9.29e-91]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1;  b = 2.7; c = 1.3; x = 6.4+2j;  gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.hyperg_2f1(a, b, c, x))))
        fpm:  -0.000151875587006689
        mpm:  -0.000151875587006689138409699620587875407750013355132163739262061380432791008213715940786406136
        dpm:  -0.000151875587006689138409699620587875407750013355132163739262061380432791008213715940786406136
        gpm:  -0.00015187558700668913840969962058787540775001335513216373926206138043279100821371594078640613601
        apm: [-0.000151875587006689138409699620587875407750013355132163739262061380432791008213715940786406 +/- 2.85e-91]
    cmath53:  -0.000151875587006689
    sflintc:  -0.0001518756
    dflintc:  -0.000151875587006689
    eflintc:  -0.0001518755870066891384
    qflintc:  -0.000151875587006689138409699620587876
    oflintc:  -0.00015187558700668913840969962058787540775001335513216373926206138043279102
    mflintc:  -0.000151875587006689138409699620587875407750013355132163739262061380432791008213715940786406139
    aflintc: [-0.000151875587006689138409699620587875407750013355132163739262061380432791008213715940786406 +/- 6.19e-91]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C01_Hyper2F1/D01a_Hyperg2F1Real.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C01_Hyper2F1/D01b_Hyperg2F1Cplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C01_Hyper2F1/D01_Hyperg2F1.cs>`__. 








|newpage|

Regularized Hypergeometric Function, `{}_2\widetilde{F}_1(a,b;c;x)`
--------------------------------------------------------------------------------------------------------

.. method:: ctx.hyperg_2f1r(a, b, c, x)

    where ``ctx`` is ``math53`` or ``ctxflint``.

    Note: ctx.hyperg2F1r(a, b, c, x)

    Returns `\displaystyle {}_2\widetilde{F}_1(a,b;c;x)  = \frac{1}{\Gamma(c)} {}_2F_1(a,b;c;x)`, the regularized Gauss hypergeometric function, for `c \ne 0, -1, -2, \cdots`, or, `\\` if `c = 0, -1, -2, \cdots = -m`, the corresponding limit `\displaystyle {}_2\widetilde{F}_1(a,b;-m;x)  =  \frac{(a)_{m+1} (b)_{m+1}}{(m+1)!} x^{m+1} {}_2F_1(a+m+1,b+m+1;m+2;x)`.

    See also  Wikipedia :cite:p:`WikipediaFun92`, MathWorld :cite:p:`WolframFun92a`, NIST :cite:p:`DLMFun92`, :cite:t:`Ehrhardt2018` (3.8.2), BoostMath :cite:p:`BoostFun92`, Flint :cite:p:`FlintFun92`, Flint :cite:p:`FlintFun92a`, Mpmath :cite:p:`MpmathFun92`. 


    This calls ``arb_hypgeom_2f1`` or ``acb_hypgeom_2f1`` with regularized  set.


    Returns the regularized Gauss hypergeometric function `{}_2\widetilde{F}_1(a,b;c;z)`.

    The regularized Gauss hypergeometric function `{}_2\widetilde{F}_1(a,b;c;z)` for unrestricted `c`, is defined by

    .. math:: {}_2\widetilde{F}_1(a,b;c;z)  = \frac{1}{\Gamma(c)} {}_2F_1(a,b;c;z) = \boldsymbol{F}(a,b;c;z), \quad \quad (c \neq    0, -1, -2, \cdots)

    and by the corresponding limit if `c = 0, -1, -2, \cdots, = -n`. 






An example with real input:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1; b = 2.7; c = 1.3; x = 0.4; gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_real: print(ctx.fmtname + ': ' + ctx.fmt(ctx.hyperg_2f1r(a, b, c, x)))
        fpm:  86.0078547078667
        mpm:  86.007854707866684109059882758968657350407464123717580968012042839826501885325237412344905
        dpm:  86.007854707866684109059882758968657350407464123717580968012042839826501885325237412344905
        gpm:  86.007854707866684109059882758968657350407464123717580968012042839826501885325237412344905
        apm: [86.0078547078666841090598827589686573504074641237175809680120428398265018853252374123449 +/- 2.80e-86]
     math53:  86.0078547078667
     sflint:  86.00787
     dflint:  86.0078547078667
     eflint:  86.007854707866684123
     qflint:  86.0078547078666841090598827589687
     oflint:  86.007854707866684109059882758968657350407464123717580968012042839826502
     mflint:  86.0078547078666841090598827589686573504074641237175809680120428398265018853252374123449046
     aflint: [86.007854707866684109059882758968657350407464123717580968012042839826501885325237412345 +/- 1.87e-85]



An example with complex input, using C\#-style formatting for complex numbers for the result 

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1;  b = 2.7; c = 1.3; x = 6.4+2j;  gui.setdps(40)
    >>> for ctx in [fpm, mpm, cmath53]: print(ctx.fmtname + ': ' + ctx.fmt(ctx.hyperg_2f1r(a, b, c, x)))
        fpm:  (0.000665147953797034, -0.000169226235053427)
        mpm:  (0.0006651479537970342813687056067971385396485, -0.0001692262350534273075788009718205630450129)
    cmath53:  (0.000665147953797034, -0.000169226235053427)



An example with the same complex input as above, showing only the real part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1;  b = 2.7; c = 1.3; x = 6.4+2j;  gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.real(ctx.hyperg_2f1r(a, b, c, x))))
        fpm:  0.000665147953797034
        mpm:  0.000665147953797034281368705606797138539648461762047646141073611370489507444942482719119703969
        dpm:  0.000665147953797034281368705606797138539648461762047646141073611370489507444942482719119703969
        gpm:  0.000665147953797034281368705606797138539648461762047646141073611370489507444942482719119703969
        apm: [0.000665147953797034281368705606797138539648461762047646141073611370489507444942482719119704 +/- 2.00e-91]
    cmath53:  0.000665147953797034
    sflintc:  0.0006651481
    dflintc:  0.000665147953797034
    eflintc:  0.00066514795379703428147
    qflintc:  0.000665147953797034281368705606797139
    oflintc:  0.00066514795379703428136870560679713853964846176204764614107361137048950744
    mflintc:  0.000665147953797034281368705606797138539648461762047646141073611370489507444942482719119703962
    aflintc: [0.000665147953797034281368705606797138539648461762047646141073611370489507444942482719119704 +/- 5.90e-91]


An example with the same complex input as above, showing only the imaginary part of the result:

.. code-block:: pycon

    >>> from xlcalcnet import *
    >>> a = 5.1;  b = 2.7; c = 1.3; x = 6.4+2j;  gui.setdps(90)
    >>> for ctx in gui.ctxlist_noboost_cplx: 
    ...     print(ctx.fmtname + ': ' +  ctx.realctx.fmt(ctx.imag(ctx.hyperg_2f1r(a, b, c, x))))
        fpm:  -0.000169226235053427
        mpm:  -0.000169226235053427307578800971820563045012948815668543167300370353889524857670281322459649365
        dpm:  -0.000169226235053427307578800971820563045012948815668543167300370353889524857670281322459649365
        gpm:  -0.000169226235053427307578800971820563045012948815668543167300370353889524857670281322459649365
        apm: [-0.000169226235053427307578800971820563045012948815668543167300370353889524857670281322459649 +/- 5.31e-91]
    cmath53:  -0.000169226235053427
    sflintc:  -0.0001692262
    dflintc:  -0.000169226235053428
    eflintc:  -0.00016922623505342730758
    qflintc:  -0.000169226235053427307578800971820563
    oflintc:  -0.00016922623505342730757880097182056304501294881566854316730037035388952487
    mflintc:  -0.000169226235053427307578800971820563045012948815668543167300370353889524857670281322459649369
    aflintc: [-0.000169226235053427307578800971820563045012948815668543167300370353889524857670281322459649 +/- 9.04e-91]


The above and additional examples can be found online in the ``DataXlCalcNet`` repository or in the corresponding local ``DataXlCalcNet`` folder for `Python (real input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C01_Hyper2F1/D01a_Hyperg2F1Real.py>`__, `Python (complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A01_ExamplesPython/B12_HypergeometricpFq/C01_Hyper2F1/D01b_Hyperg2F1Cplx.py>`__, and `C\# (real or complex input) <https://github.com/duhadler/DataXlCalcNet/blob/master/DataXlCalcNet/A02_ExamplesCSharp/B12_HypergeometricpFq/C01_Hyper2F1/D01_Hyperg2F1.cs>`__. 






