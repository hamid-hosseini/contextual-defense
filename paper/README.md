# Paper

**Exploitability Bounds for Learned Information States in Zero-Sum Games with Latent Context**

*AAAI Conference on Artificial Intelligence (AAAI-27)*, 2027

Seyed Hamid Hosseini¹, Seyede Fatemeh Ghoreishi², Mohsen Imani³, Mahdi Imani¹

¹ Department of Electrical and Computer Engineering, Northeastern University
² College of Engineering and Khoury College of Computer Sciences, Northeastern University
³ Department of Computer Science, University of California, Irvine




### Technical appendix

- **Proofs.** Proposition 1 (oracle adversary dominance), Lemma 1 (belief sufficiency),
  Theorem 1 (contraction and fixed point), Lemma 2 (oracle record operator),
  Theorem 2 (exploitability bound), Proposition 2 (matching lower bounds),
  Proposition 3 (absolute continuity).
- **Benchmarks.** Environment dynamics, observation and action spaces, latent context
  definitions, and reward structure for each of the four benchmarks.
- **Training and implementation.** The CTDE training loop, final hyperparameters by
  method (Table 4), and the configuration of every baseline: R-PPO, DR-RPPO, VariBAD,
  PEARL and magnetic mirror descent.
- **Compute.** A single NVIDIA A100 with 8 CPU cores and 16 GB of RAM, PyTorch 2.5.1,
  CUDA 12.1, SciPy 1.17.1, Rocky Linux 9.3.

## Citation

```bibtex
@inproceedings{hosseini2027exploitability,
  title     = {Exploitability Bounds for Learned Information States in
               Zero-Sum Games with Latent Context},
  author    = {Hosseini, Seyed Hamid and Ghoreishi, Seyede Fatemeh and
               Imani, Mohsen and Imani, Mahdi},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
