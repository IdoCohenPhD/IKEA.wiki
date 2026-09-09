'''Independent Koopman Eigenfunction Approximation''' ('''IKEA''') is a data-driven method for reconstructing a nonlinear dynamical system's governing vector field from sampled trajectories. It was introduced by Ido Cohen alongside [[Koopman Regularization]].<ref name="Cohen2026">{{cite arXiv |last=Cohen |first=Ido |title=Koopman Regularization and Independent Koopman Eigenfunction Approximation |eprint=2403.11302 |class=math.DS |date=2026 |url=https://arxiv.org/abs/2403.11302}}</ref>

== Method ==

IKEA learns a functionally independent set of '''unit velocity measurements''' (UVMs). For two samples $x_s^o$ and $x_{s'}^o$, observed at times $t_s^o$ and $t_{s'}^o$ on the same trajectory $o$, each learned measurement $m_j$ is trained to satisfy:




$$m_j(x_{s'}^o)-m_j(x_s^o)=t_{s'}^o-t_s^o.$$

The learned measurements define coordinates from which the vector field can be reconstructed.<ref name="Cohen2026" />

== Geometric constraint ==

IKEA requires the learned UVMs to be functionally independent. At every sampled state <math>x_s^o</math>, and for every <math>k\in{1,\ldots,K}</math>, their gradients must satisfy:

$$\sum_{\substack{j=1 \ j\ne k}}^{K}
\frac{\left|\left\langle\nabla m_k(x_s^o),\nabla m_j(x_s^o)\right\rangle\right|}
{\left|\nabla m_k(x_s^o)\right|\left|\nabla m_j(x_s^o)\right|}
\leq\delta<1.$$

The condition bounds the total normalized alignment between one measurement gradient and all others. Derived from the Gershgorin circle theorem, it is sufficient to ensure that the UVM Jacobian has full rank and therefore that the learned measurements are functionally independent.<ref name="Cohen2026" />



The corresponding feasibility functional is:


$$F(m)=\max\left\{\max_{k,s,o} \left(\sum_{\substack{j=1 , j\ne k}}^{K} \frac{\left|\left\langle\nabla m_k(x_s^o),\nabla m_j(x_s^o)\right\rangle\right|}
{\left|\nabla m_k(x_s^o)\right|\left|\nabla m_j(x_s^o)\right|}\right) -\delta,0\right\}.$$


== Reported results ==

In the paper's nonlinear two-dimensional trajectory-reconstruction benchmark, IKEA reported lower error than DMD and EDMD at all tested noise levels. It also outperformed SINDy once noise was added; SINDy had slightly lower error only with clean data.<ref name="Cohen2026" />

== Scope ==

Unlike Koopman Regularization, which uses vector-field samples, IKEA uses state observations paired with their sampling times. The method assumes smooth dynamics in regions without equilibria, singular points, closed or recurrent orbits.<ref name="Cohen2026" />

== References ==

<references />