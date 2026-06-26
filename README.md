# Generative AI Applications — Variational Autoencoder (VAE)

**Student:** Sam Sepassi
**GitHub Repository:** https://github.com/samsepassi1/generative-ai-project
**Dataset:** Fashion-MNIST (Zalando Research) — 70,000 grayscale images, 10 clothing classes, 28×28 px
**Model:** Variational Autoencoder (VAE) — latent dim = 16

---

## Results

| Metric | Value |
|---|---|
| Final Train ELBO Loss | 194.87 |
| Final Val ELBO Loss | 204.53 |
| Final KL Divergence | 21.13 |
| Final Reconstruction Loss | 173.74 |
| Hardest class (MSE) | Shirt (0.0358) |
| Easiest class (MSE) | Bag (0.0189) |

**Key finding:** Footwear classes form distinct latent clusters; upper-body garments (T-shirt, Shirt, Pullover, Coat) overlap — consistent with their visual similarity at 28×28 resolution.

---

## Repository Structure

```
generative-ai-project/
├── generative_model.ipynb              # Main notebook (runs top-to-bottom)
├── Generative_AI_Analysis_Report.pdf   # Full analysis report with 8 APA citations
├── requirements.txt                    # Python environment
├── fig1_vae_loss_curves.png            # ELBO, reconstruction, KL curves
├── fig2_generated_samples.png          # 32 generated samples from prior
├── fig3_per_class_mse.png              # Per-class reconstruction MSE
├── fig4_latent_space_tsne.png          # Latent space t-SNE visualization
├── DATASET_ACCESS.txt                  # Dataset sourcing instructions
└── README.md
```

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook generative_model.ipynb
```

Run all cells top-to-bottom. Fashion-MNIST downloads automatically via `torchvision`.

---

## Citations

- Kingma & Welling (2014) — VAE / ELBO / reparameterization trick
- Goodfellow et al. (2014) — GANs (comparison)
- Goodfellow, Bengio & Courville (2016) — Deep Learning textbook
- Kingma & Ba (2015) — Adam optimizer
- Xiao et al. (2017) — Fashion-MNIST dataset
- Barocas & Hardt (2017) — Fairness / bias
- Mitchell et al. (2019) — Model cards
- Bender et al. (2021) — Stochastic parrots / responsible AI
