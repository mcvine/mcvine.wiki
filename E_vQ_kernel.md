Example kernel spec

```
<E_vQ_Kernel 
	E_Q="pi:=3.1415926535897932; twopi:=2*pi; a:=7.255; b:=5.002; c:=5.548; beta:=96.75/180.*pi;  h:=a*Qz/twopi; k:=b*Qx/twopi; l:=c*(cos(beta)*Qz+sin(beta)*Qy)/twopi; lmod2:=l%2; lmod2p:=if(lmod2 &lt; 0, lmod2+2, lmod2); cospih2:=cos(h/2*pi)^2; cospil2:=cos(l/2*pi)^2; cospik2:=cos(k*pi)^2; dkmod1:=abs(k-int(k)); (40.6367249928^2.8*(1-cospih2^0.8*cospik2^0.8) + 61.0931639187^2.8*(1-cospil2^1.5*cospik2^0.8)) ^ (1./2.8) * exp(-dkmod1*0.15117106907) + if(lmod2p >0.5 &amp; lmod2p &lt; 1.5, 13.5, 0)"
	S_Q="1"
	Emax="90*meV"
	/>
```
In the example the `E_Q` expression is fairly complex. 
The `h`, `k`, `l` were first computed from `Qx`, `Qy`, `Qz`, and then some more intermediate variables were defined, and
the `E_Q` expression is constructed in the last expression.

The `S_Q` can also be more sophisticated. It can be expressed in terms of `Qx` `Qy` `Qz` `Q` and `s`, where `s=Q/4\pi`.