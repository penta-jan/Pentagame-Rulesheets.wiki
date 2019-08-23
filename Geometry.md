To draw a Pentagame board precisely requires knowledge of the exact proportions of the stops on the board. We know that these can neither be of identical size, nor can they be chosen at random. There is only one exact solution, as we will demonstrate now. \label{compute} \index{board} \index{sizes of stops}


We begin with some definitions, so that we know what we are talking about (Figure \ref{fig:stops}). 
\begin{itemize}
    \item Call the long lines within the pentagram `legs' $L$ and the short ones `arms' $K$.
    \item There are $l$ stops on each leg (usually $l=6$) and $k$ stops on each arm (usually $k=3$). (Other lengths are conceivable but impractical.)\footnote{We will see that $l \approx \varphi k$ so that $c\approx j$.}  
    \item Call the radius of \textbf{s}tops on the lines $s$, 
    \item call the radius of a \textbf{c}orner stop $c,$
    \item call the radius of a crossing (or \textbf{j}unction) $j$.
    \item call the \textbf{r}adius of the pentagram $r$.
\end{itemize}

The most important formula will be the golden ratio:
\begin{equation}\label{eq:golden}
        \varphi=\frac{\sqrt{5}+1}{2}
\end{equation}

In the course of our investigation we will deal with the angle $18\text{\textdegree}=\vartheta=\pi/10$. This angle is half the angle of the points of the pentagram. This angle has a property that will come in extremely handy:
\begin{equation}\label{eq:angletheta}
   \sin(\vartheta)=\frac{\varphi}{2}
\end{equation}

We begin by setting $s=1$, so the size of the stops on the star be unit. 
Thus, we are left with the task to identify only two sizes: corner size $c$ and junction size $j$. As a result we need, and will find, two conditions. The radius of the board $r$ will follow as a corollary.

\medskip 
\firstcond\ The lines in a pentagram are in golden proportion. 
Thus we know the following, where the left hand side (l.h.s.) of the equation is the `leg' and the right hand side (r.h.s.) is the `arm':
\begin{equation}
c+j+2l=\varphi(2j+2k)\label{eq:fund-1} 
\end{equation}

This can be solved for $j$ by insertion of $\varphi=(\sqrt{5}+1)/2,\; l=6,\; k=3$ :
\begin{equation}
j=\frac{c+9+\sqrt{5}}{\sqrt{5}}\label{eq:j-1}
\end{equation}

\medskip
\secondcond\  Take a closer look at the corner (Figure \ref{fig:The-corner-condition-1}). 
There we have three circles: the actual corner circle $c$ and two adjacent stops $s_{1,2}=1$. All three are tangential to each other. 
In addition both stops $s$ are tangential to our angle $\vartheta=\pi / 10 =18\text{\textdegree}$. 
That makes four conditions for three circles. 
The proportion $s \mapsto c$ is fully determined by the angle $\vartheta$, and it is independent of the number of stops on the board. 


%\begin{figure}[H]
%\begin{centering}
%\includegraphics[width=0.71\textwidth]{cornercircles}
%\par\end{centering}
%\caption{\label{fig:The-corner-condition-1}Corner condition}
%\end{figure}
 
\begin{figure}[h]
    \centering
    \input{16TIKZ-cornercondition.tex}
    \caption{\label{fig:The-corner-condition-1}Corner Condition}
    \label{fig:Coco}
\end{figure}


$ABC$ is a triangle with a right angle $\angle BCA$; thus we can make use of trigonometric functions. In this case we see that by definition
\begin{equation}
\frac{BC}{AB}=\sin(\vartheta)
\end{equation}

This is now easy to solve since $\overline{BC}= s = 1$ and  $\overline{AB}=c+1$  and since we remember  $\sin(\vartheta)$ from Equation~(\ref{eq:angletheta}) as $\sin(\vartheta)=\varphi / 2$; 
thus this becomes
\begin{equation}
    \frac{1}{c+1}=\frac{\varphi}{2}
\end{equation}
which is equivalent to
\begin{equation}
c=\frac{2}{\varphi}+1
\end{equation}
And with the golden ratio Equation~(\ref{eq:golden}) that even reduces to \begin{equation}
c=\sqrt{5}=2.23606\dots s.
\end{equation}

In words: the corner stop is $2.23606\dots$ times as large as the stops on the star. Or if the stop on the star is of unit size, the corner is of size $\sqrt{5}$, independent of the number of stops.

\medskip
 
That allows us to also solve Equation~(\ref{eq:j-1}) through insertion and find the radius of the junctions $j$:
\begin{equation}
j=\frac{9-2\sqrt{5}}{\sqrt{5}}=2.02606\dots s.
\end{equation}

In words: each junction stop is $2.02606\dots$ times as large as the stops of the star.

\begin{corollary} 
There are  necessarily three different sizes of stops, no matter how many $k$ and $l$; thus $c\neq j \neq s \quad \forall \; k,j \in \mathbb{N}$.

\emph{Proof:} If we either set $j=\sqrt{5}$ or $j=1$ then we can solve Equation~(\ref{eq:fund-1}) for $\sqrt{5}$ so that the r.h.s.~contains only natural numbers, fractions and $k,l \in \mathbb{N}$; it would then follow that  $\sqrt{5}\in \mathbb{Q}$ which is a contradiction: if $\sqrt{5}=\frac{p}{q} $ then $p^2=5q^2$, where the l.h.s.~is even and the r.h.s.~is odd $\forall\; p,q \in \mathbb{N}$. $\square$ 

\end{corollary}

These three sizes---corner, junction and unit stop---determine the size of the board in its entirety. 

We call the distance from the tip of one corner to another in a pentagram its \emph{diameter}. It can be proven that the diameter $d$ of a pentagram informs its radius $r$ thus:
\begin{equation}
r=\frac{d}{\sqrt{\varphi+2}}
\label{eq:pentagrammformel-1}
\end{equation}

In our case a diameter $d$ consists of two long lines $L$ (`legs') with $l$ stops and one short line $K$ (`arm') with $k$ stops:
\begin{equation}
    d=2L+K
\end{equation}
\begin{equation}
    L=c+12+j
\end{equation}
\begin{equation}
    K=2j+6    
\end{equation}

Consequently, we can calculate the diameter $d$
\begin{equation}
d=2(c+12+j)+(2j+6)
%d=2c+4j+4l+2k
\end{equation}

and insert this into Equation~(\ref{eq:pentagrammformel-1}) for the overall radius~$r$. In the resulting term we can insert the terms for $j$ and $c$ from above. The result is a rather complicated term that does not reduce much. It can be slightly simplified to this:
\begin{equation}\label{eq:too_complicated}
r=\frac{2}{5}\sqrt{1570+698\sqrt{5}} 
\end{equation}

If you compute this you gain the numerical solution 
\begin{equation}
r= 22.38133\dots s.   
\end{equation}

In words: the pentagram from centre to tip is $22.38133\dots$ times the size of a stop on the star.

The entire board will of course have to be slightly larger, since the corner stops are protruding; their centre point lies on the pentagram, they protrude just by their radius. Thus the absolute board size is
\begin{equation}
 R=r+\sqrt{5}
\end{equation}
The numeric result is
\begin{equation}
 R=24.61740\dots s.
\end{equation}

Table~(\ref{tab:sizes-all}) collects all the values we have found. 
With these you can draw the board precisely. If you want to draw the board, these are the sizes you must set your compass to. Draw a circle with $22.38mm$ radius, in this construct a pentagram. Set your compass to the values of corners and junctions, adding those. Then set your compass to unit length and complete the stops on the star. Et voilà! (Figure \ref{fig:The-board-today})
   

\begin{table}[h]
    \centering
    \captionabove{The sizes on the board}
    \begin{tabular}{r l}
        \toprule
         stop on star & $s = 1$ \\
         corner stop & $c = 2.23606\dots$ \\
         junction stop & $j = 2.02606\dots$ \\
         pentagram & $r = 22.38133\dots$ \\
         entire board  & $R= 24.61740\dots$ \\
        \bottomrule
    \end{tabular}
    \label{tab:sizes-all}
\end{table}
    


\begin{figure}[ht]
\begin{centering}
\includegraphics[width=0.61\textwidth]{Pentagame_board_2018.png}
\par\end{centering}
\caption{\label{fig:The-board-today}The board today}

\end{figure}

%There are 100 stops on the board, of which 10 are nodes, of which 5 are corners and 5 are crossings. 
%There are 20 lines, 5 between the crossings bearing 3 stops each; $5\cdot2$ linking corners and junctions, bearing 6 stops each; and 5 connecting the corners, also bearing 3 stops each. 
%That makes a total of $2\cdot5+2\cdot5\cdot3+2\cdot5\cdot6=100$ stops.
%The is isomporphy; you could as well play inside-out as outside-in.
%The three stops on the ring between corners are equal; the middle one is rounded only for decorative reasons.



 
\begin{corollary}
The board can be constructed using \index{ruler and compass}ruler and compass alone, because all trigonometric functions of the angles have algebraic solutions and all roots are square roots. Such a construction is not easy; the proof is the complexity of Equation~(\ref{eq:too_complicated}).
\end{corollary}

\paragraph{Comment}

That to draw such a board precisely is non-trivial could help explain
why there are no \index{petteia}\emph{petteia }boards of old; while
you can easily draw a close enough approximation of a board like this
using chalk whenever you need one, you are in a tight spot when it
comes to fabricating a precisely cut artefact. 

%begin{center}
%    $\star$
%\end{center}

\begin{comment}
    
    \paragraph{Comment 2}
    
    Since ancient times was known that a pentagram can be constructed using ruler and compass alone. But nobody could ever find a way to construct a polygon with seven sides. The riddle was finally solved by Carl Friedrich \noun{Gauß} in 1796. Using complex numbers he managed to proof that  constructing a heptagon precisely with ruler and compass is impossible.\footnote{\noun{Gauß} also proved that a 17-sided polygon \emph{can} be drawn; such a polygon adorns his tombstone.}
    
    \paragraph{Comment 3}
    
    Complex numbers are particularly helpful regarding circular structures, and hence also when it comes to constructing the board. With their help the (cartesian) coordinates of the five corners are easy to find.
    
    A `root of unity' is any number $z$ which when raised to a higher power~$n$ equals~$1$: $z^n=1$. There is only one real number that satisfies this, which is obviously $z=1$. Things change when we allow complex numbers; there are infinitely many roots of unity, and they all lie on the unit circle. 
    
    It is easy to see that there are two numbers that satisfy $z^2=1$, namely the two real numbers $z_1=1$ and $z_2=-1$. It is also easy to see that four numbers $z\in\mathbb{C}$ satisfy $z^4=1$, namely $\left\{1,-1,i,-i\right\}$. These four \emph{fourth roots of unity} form a square. It can be shown that the three numbers that satisfy $z^3=1$ form a triangle. Consequently the five fifths roots of unity form a pentagon. These are the numbers  $z\in\mathbb{C}$ that satisfy $z^5=1 $.  
    
    From  \noun{\index{Euler,~L.}Euler}'s identity
    \begin{equation}
    e^{i\varphi}=\cos\varphi+i\sin\varphi    
    \end{equation}
    follows that the five roots of unity are: %
    
    %\begin{equation}
        \begin{multline}
            \left\{ e^{\frac{2\pi ik}{5}}\mid k \in \left\{ 1,2,3,4\right\}\right\} \\ =\left\{ \frac{u\sqrt{5}-1}{4}+vi\sqrt{\frac{5+u\sqrt{5}}{8}}\mid u,v\in\left\{ -1,1\right\} \right\} 
        \end{multline}
    %\end{equation}
    
    Plugging in $u,v\in\left\{ -1,1\right\}$ into the r.h.s.~gives us the desired coordinates of the corners in a unit circle in cartesian coordinates, and plugging $k\in\left\{1,2,3,4\right\}$ into the l.h.s.~gives us polar coordinates to greatly simplify things.   
    
    %The coordinates of the junctions can be found as follows. Call the short lenght $K$ and the long one $L$ and consider a unit circle:
    
    %\begin{equation}
    %    K=\frac{\sqrt{\varphi+2}}{\sqrt{5}+2}
    %\end{equation}

\end{comment}

