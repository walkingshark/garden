3.1.15 
<1> 1 $$\frac{xf(a)-af(x)}{x-a}=\frac{(x-a)f(a)-a(f(x)-f(a))}{x-a} =f(a)-a\frac{f(x)-f(a)}{x-a}$$
Hence the original request is $\lim_{ x \to a }(f(a)-a\frac{f(x)-f(a)}{x-a})$.
<1> 2 $$\lim_{ x \to a }\left( f(a)-a\frac{f(x)-f(a)}{x-a} \right)=\lim_{ x \to a }f(a)-a\lim_{ x \to a }\frac{f(x)-f(a)}{x-a}=f(a)-af'(a)$$
    <2> 1. $$\lim_{ x \to a } (g(x)-h(x))=\lim_{ x \to a }g(x)-\lim_{ x \to a }h(x)  $$(assuming both limit exists and the value of limit is $T_{1}$and $T_{2}$, respectively)
        <3>1. let $\epsilon>0$ and$\epsilon_{1}=\frac{\epsilon}{2}$, then we have $\exists\delta_{1}(0<\lvert x-a \rvert<\delta_{1}\implies \lvert T_{1}-g(x) \rvert<\epsilon_{1})$ and $\exists\delta_{2}(0<\lvert x-a \rvert<\delta_{2}\implies \lvert T_{2}-h(x) \rvert<\epsilon_{1})$ 
        Proof: by definition of limit.
        <3> 2. let $\delta=min(\delta_{1}, \delta_{2})$, if $0<\lvert x-a \rvert<\delta$ then we have $\lvert T_{1} -g(x)\rvert<\epsilon_{1}$ and $\lvert T_{2}-h(x) \rvert<\epsilon_{1}$
         Proof: $0<\lvert x-a \rvert<\delta\leq\delta_{1}$ and $0<\lvert x-a \rvert<\delta\leq\delta_{2}$ then by <3>1.
         <3> 3. $\lvert (T_{1}-T_{2})-(g(x)-h(x)) \rvert=\lvert (T_{1}-g(x))+(h(x)-T_{2})) \rvert\leq\lvert T_{1}-g(x) \rvert+\lvert h(x)-T_{2} \rvert<\epsilon_{1}+\epsilon_{1}=\epsilon$, QED
         Proof: by triangular inequality.

<2> 2. Let $\lim_{ x \to a }g(x)=T$, then $\lim_{ x \to a }(ag(x))=a\lim_{ x \to a }g(x)$
      Proof: Let $\epsilon>0$ and $\epsilon_{1}=\frac{\epsilon}{\lvert a \rvert}$(assuming $a\neq 0$), then $\exists\delta_{1}(0<\lvert x-a \rvert<\delta_{1}\implies \lvert T-g(x) \rvert<\epsilon_{1})$. Let $\delta=\delta_{1}$, if $0<\lvert x-a \rvert<\delta$ then $\lvert aT-ag(x)\rvert=\lvert a \rvert \lvert T-g(x) \rvert<\lvert a \rvert  \epsilon_{1}=\epsilon$. Therefore $\lim_{ x \to a }(ag(x))=aT$. If $a=0$, then the statement is now $\lim_{ x \to a }0=0$. Let $\epsilon>0$, let $\delta=\epsilon$, if $0<\lvert x-a \rvert<\delta$ then $\lvert 0-0 \rvert<\delta=\epsilon$ so still correct.
<2> 3. $\lim_{ x \to a }c=c$, where c is a real number.
     Proof: Let $\epsilon>0$, let $\delta=\epsilon$, if $0<\lvert x-a \rvert<\delta$ then $\lvert c-c \rvert<\delta=\epsilon$.
<2> 4. Now we use <2> 1, <2> 2, <2> 3 and definition of derivative to evaluate.
      

     