# When Does Interaction Help Distributed Mean Estimation? A Sharp Communication Phase Diagram

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/when-does-interaction-help-distributed-mean-estimation-a-sharp-communication-phase-diagram.html) | [DOI](https://doi.org/10.5281/zenodo.25701676) | [alphaXiv](https://www.alphaxiv.org/abs/2701.distributed-mean-estimation-interaction)

Clients see independent vectors and send $b$ bits each. We determine minimax sample complexity for Euclidean mean estimation under bounded directional central moments of order $k>1$, with and without interaction. One bit per vector never requires interaction for order optimality. Among fixed moment orders, only $k=2$ allows a diverging interaction advantage as message lengths grow. For a sufficiently large location range, the refinement cost relative to centralized sampling under bounded covariance is of order $1+d\log(1/\varepsilon)/b$ for fixed encoders, whereas sequential protocols can use all $2^b$ symbols to encode distance scales. In one dimension, one round of feedback can save a factor of order $\log(1/\varepsilon)/\log\log(1/\varepsilon)$. In this scalar setting we also determine how many server bits per client are needed to realize the saving for every reply alphabet and location range. We also determine the size of a fixed center summary from which the server can supply these instructions. We characterize the full dependence on location, confidence, dimension and message size. The proof uses a Gaussian entropy decomposition for fixed encoders, a multiscale information bound for adaptive encoders and a noninteractive protocol that recenters periodic projection queries after communication.

Research question: When does feedback reduce the sample complexity of distributed mean estimation under a per-client bit budget? With one bit per client, noninteractive protocols are already optimal up to constant factors.

Keywords: distributed mean estimation, bounded covariance, communication complexity, feedback protocols, heavy tails

[First release](main_old_20261222.pdf)
