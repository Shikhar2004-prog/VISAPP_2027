# UDP-GAT: Unsupervised OCR Verification via Data Programming and Graph Attention Networks (VISAPP 2027)

Camera-ready paper for VISAPP 2027 by **Shikhar Dubey** (IIT Mandi), **Nitin Kumar** (Shiv Nadar University, Delhi), **Saurabh Shigwan** (Shiv Nadar University, Delhi) and **Rohit Saluja** (IIT Mandi, BharatGen).

**Paper:** [VISAPP_2027_285_CameraReady.pdf](VISAPP_2027_285_CameraReady.pdf) · **DOI:** [10.5281/zenodo.25424994](https://doi.org/10.5281/zenodo.25424994)

UDP-GAT is an unsupervised OCR verifier that combines data programming with a Graph Attention Network. Each OCR word is rendered in a clean font and compared with the real word crop through a character-level line graph. Twelve heuristic labelling functions vote on the graph nodes, a probabilistic model aggregates their votes, and GATv2 learns to classify the word-level graph. Both parts train jointly with no human labels. On CORD, FUNSD and a custom 10K low-resolution (75 DPI) word set, UDP-GAT reaches F1 0.80-0.84 versus 0.60-0.74 for the best baseline, and stays close to a fully supervised GATv2 on CORD and FUNSD.
