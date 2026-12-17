## Alternativ notation
$$
f(x)\to L\text{ när } x\to a
$$
## Gränsvärdets Definition
$$
f(x) \text{ har gränsvärdet } A \text{ då } x\to\infty\text{ om de för varje avstånd } \epsilon>0 \text{ finns ett värde } \omega \text{ sådant att } \\
|f(x)-A|<\epsilon \text{ för alla } x<\omega
$$
### Enligt Lars Filipsson (för $x\to a$)
$$
\lim\limits_{x\to a} = L \text{ betyder att för varje tal } \epsilon>0 \\
\text{ finns } \delta \text{ så } |f(x)-L| < \epsilon\text{ för alla x som uppfyller } 0<|x-a|<\delta
$$
## Standardgränsvärden
### X upphöjt i en Konstant
$$x^\alpha \to \left\{
\begin{array}{ll}
	\infty \text{ då } x\to\infty,\alpha\gt0 \\
	0 \text{ då } x\to\infty,\alpha\lt0 \\
\end{array}
\right. $$ 
### Konstant upphöjt i x
$$
a^x\to\left\{
\begin{array}{ll}
	\infty\text{ då } x\to\infty,a\gt1 \\
	0 \text{ då } x\to\infty, 0\lt a\lt 1
\end{array}
\right.
$$
### a Log x
$$
\log_ax\to\infty\text{ då } x \to \infty
$$
### Arctan x
$$
\arctan(x)\to
\left\{
\begin{array}{ll}
\frac{\pi}{2} \text{ då } x\to\infty\\
-\frac{\pi}{2}\text{ då } x\to-\infty\\
\end{array}
\right.
$$
## Räkneregler
Om $\lim\limits_{x\to\infty}f(x)=A,\lim\limits_{x\to\infty}g(x)=B$
Så gäller följande
1. $\lim\limits_{x\to\infty}(f(x)+g(x))=A+B$
2. $\lim\limits_{x\to\infty}(f(x)*g(x))=A*B$
3. $\lim\limits_{x\to\infty}(f(x)/g(x))=\frac{A}{B}$ om $B\ne0$
## Instägningslagen
om $h(x)\leq f(x)\leq k(x)$ och $\lim\limits_{x\to a}h(x)=\lim\limits_{x\to a}k(x)$ då kommer även $\lim\limits_{x\to a}h(x)=\lim\limits_{x\to a}k(x)=\lim\limits_{x\to a}f(x)$