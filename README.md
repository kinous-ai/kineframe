# kineframe

Companion repository of *Reference frames are the static limit of a dynamical representation* (S. Goria,
[arXiv:XXXX.XXXXX](https://arxiv.org/abs/XXXX.XXXXX)).

![Four YCB bananas with the same shape, thrown the same way, take different paths; the replay shows each hidden mass](media/banana_throws.gif)

![Four YCB hammers with the same shape, thrown the same way, take different paths; the replay shows each hidden mass](media/hammer_throws.gif)

Each clip shows four objects with the same YCB mesh, launched by the same impulse at the same point of the surface.
Each hides a mass of a different size in a different place, so their flights and tumbles differ. Colour only marks
which object is which; translucent copies left along the flight show how each one turned. The replay draws the shells translucent with the hidden mass inside. The throws are simulated
in MuJoCo with the paper's object models, with hidden masses larger than in the paper's experiments so that the
differences are visible, and are slowed down three times.

In the paper, a recognized object reference frame is extended with velocity, force and mass distribution, and the
object's identity and mass distribution are inferred from a few such throws.

The code implementing the method, the estimator and all experiments, with the configurations and result files needed
to reproduce every figure and table, will be released here on journal publication.

Media: CC BY 4.0. © 2026 Kinous Limited.
