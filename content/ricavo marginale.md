Ricavo conseguito dall'impresa alla vendita di un unità aggiuntiva:![[Screenshot 2026-04-24 alle 17.19.56.png]]
$$MR= \frac {\Delta{RT}} {\Delta{Q}} $$


con:
$RT$= [[ricavo totale]]
$MR$= [[ricavo marginale]]
$RMe$= [[ricavo medio]] 
$Q^{RT_{max}}$= punto in cui il ricavo è massimo
generalmente, per la [[legge dei rendimenti marginali decrescenti]] la curva è inclinata negativamente,
ma nel caso della [[concorrenza perfetta]] corrisponde a 
$$MR= \frac {\Delta{RT}} {\Delta{Q}} = P^*$$ 
 e quindi anche al [[ricavo medio]]: 
$$P^*=MR=RMe$$ e si ha dunque una retta orizzontale costante
```tikz
\begin{document}
\begin{tikzpicture}
\draw[->] (0,0) -- (7,0) node[right] {$Q$};
\draw[->] (0,0) -- (0,5) node[above] {$P$};

% Retta orizzontale P* = RMe = RM
\draw[red, thick, domain=0:6.5, samples=100] plot (\x, {2.5});
\node[red, right] at (6.5,2.5) {$P^* = RMe = RM$};

% Indicazione P* sull'asse
\draw[dashed] (0,2.5) -- (0,2.5);
\node[left] at (0,2.5) {$P^*$};

\end{tikzpicture}
\end{document}
```