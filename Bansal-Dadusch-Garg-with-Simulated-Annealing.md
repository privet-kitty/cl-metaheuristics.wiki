## Original
1. Initialize x<sub>0</sub>(i) = 0 for all i &#8946; [n].
1. For each time step k = 1, 2, ..., T repeat the following, where A<sub>k</sub> is the set of alive variable (i.e. |x<sub>k</sub>(i)| &le; 1-1/n for i &#8946; A<sub>k</sub>). :
    1. Solve SDP in _An Algorithm for Komlos Conjecture Matching Banaszczyk's Bound_ (2016, Bansal et al.) and get an updating vector u.
    1. Let r<sub>k</sub> be a random &#8723;1 vector. For each alive variable i &#8946; A<sub>k</sub>, update x<sub>k</sub>(i) = x<sub>k-1</sub>(i)+γ&lt;r<sub>k</sub>, u<sub>i</sub>&gt;.
1. Generate the final coloring by rounding.

## Combined with simulated annealing
Let _round_ be the vector-rounding function: _round_(x)(i) = 1 if x(i) &ge; 0 and 0 else.
Let _Prob_ be the probability function used in simulated annealing. _Prob_ takes two discrepancies and current temperature.
1. Initialize x<sub>0</sub>(i) = 0 for all i &#8946; [n].
1. For each time step k = 1, 2, ..., T repeat the following, where A<sub>k</sub> is the set of alive variable (i.e. |x<sub>k</sub>(i)| &le; 1-1/n for i &#8946; A<sub>k</sub>) and _Temp_<sub>k</sub> is the current temperature:
    1. Solve SDP in _An Algorithm for Komlos Conjecture Matching Banaszczyk's Bound_ (2016, Bansal et al.) and get an updating vector u.
    1. Let r<sub>k</sub> be a random &#8723;1 vector. For each alive variable i &#8946; A<sub>k</sub>, update x<sub>k</sub>(i) = x<sub>k-1</sub>(i)+γ&lt;r<sub>k</sub>, u<sub>i</sub>&gt; with probability _Prob_(_disc_(_round_(x<sub>k</sub>)), _disc_(_round_(x<sub>k-1</sub>)), _Temp_<sub>k</sub>).
1. Generate the final coloring by rounding the _best_ relaxed coloring.