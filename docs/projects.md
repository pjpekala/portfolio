---
hide:
  - navigation
---

# Projects

Selected public repositories and academic research projects across ML interpretability, autonomous systems, computer vision, and applied AI tooling.

---

## Scientific ML & Interpretability

### CFD Sparse Autoencoder Pipeline (`cfd-sae`)
A resumable, Colab-first Computational Fluid Dynamics (CFD) interpretability pipeline that trains a **MeshGraphNet** surrogate on cylinder-flow mesh data, extracts intermediate embeddings, and trains a **sparse autoencoder (SAE)** to uncover and analyze interpretable physical features.

<ul class="pill-list">
  <li class="pill">PyTorch</li>
  <li class="pill">MeshGraphNet</li>
  <li class="pill">Sparse Autoencoders</li>
  <li class="pill">Mechanistic Interpretability</li>
</ul>

[:fontawesome-brands-github: View `cfd-sae` on GitHub](https://github.com/pjpekala/cfd-sae){ .md-button }

---

## Autonomous Systems & Computer Vision

### Sensor Modality Comparison for AV Path Planning via RL
Evaluated Soft Actor-Critic (SAC) agents in **MetaDrive** (using Stable Baselines3) across four perception configurations—**sparse LiDAR, dense LiDAR, bird's-eye view (BEV), and RGB camera**—to measure trade-offs between observation density and sample efficiency.

* Implemented a custom `uint8` replay buffer to significantly reduce GPU memory footprint.
* Ran multi-seed training across RunPod cloud GPUs and local hardware, synthesizing results into a technical report and slide deck.

<ul class="pill-list">
  <li class="pill">Reinforcement Learning (SAC)</li>
  <li class="pill">MetaDrive</li>
  <li class="pill">Stable Baselines3</li>
  <li class="pill">PyTorch</li>
</ul>

[:fontawesome-brands-github: View `metadrive-rl-project` on GitHub](https://github.com/pjpekala/metadrive-rl-project){ .md-button }

### Object Detection Benchmark: RF-DETR vs. YOLOv11
Fine-tuned and benchmarked transformer-based **RF-DETR** against **YOLOv11** on the Udacity Self-Driving Car dataset, conducting a systematic comparison across mAP, inference latency, and generalization behavior.

<ul class="pill-list">
  <li class="pill">RF-DETR</li>
  <li class="pill">YOLOv11</li>
  <li class="pill">Object Detection</li>
  <li class="pill">Autonomous Driving</li>
</ul>

[:fontawesome-brands-github: View `udacity-self-driving-car` on GitHub](https://github.com/pjpekala/udacity-self-driving-car){ .md-button }

---

## Applied AI Tooling

<div class="grid cards" markdown>

-   :material-console: **Local RAG CLI**

    ---

    Lightweight command-line tool for indexing and querying local text and PDF documents using Retrieval-Augmented Generation.

    <ul class="pill-list">
      <li class="pill">Python</li>
      <li class="pill">RAG</li>
      <li class="pill">CLI</li>
    </ul>

    [:fontawesome-brands-github: `local-rag-cli`](https://github.com/pjpekala/local-rag-cli)

-   :material-robot-outline: **Robot Tracker MCP**

    ---

    Model Context Protocol (MCP) server paired with a web visualization simulating robot movement and tool-driven state tracking.

    <ul class="pill-list">
      <li class="pill">MCP</li>
      <li class="pill">Web Visualization</li>
    </ul>

    [:fontawesome-brands-github: `robot-tracker-mcp`](https://github.com/pjpekala/robot-tracker-mcp)

</div>
