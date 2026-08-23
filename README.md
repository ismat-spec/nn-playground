# Neural Network Playground

A neural network trained **live in the browser** — forward pass,
backpropagation and SGD-with-momentum written from scratch in vanilla
JavaScript. No TensorFlow, no libraries, no build step.

**[▶ Try it live](https://ismat-spec.github.io/projects/nn/)**

![Two-spirals dataset solved at 100% accuracy](docs/screenshot.png)

## What it does

- Four datasets: blobs, XOR, circles, and the classic **two-spirals**
  benchmark, generated on the fly with noise.
- Configurable architecture (1–3 hidden layers, tanh or ReLU) and learning
  rate; training runs inside `requestAnimationFrame` so the page stays
  responsive while thousands of epochs run.
- Three live views: the **decision-boundary heatmap**, a **network diagram**
  whose line thickness is each connection's |weight| (blue positive, orange
  negative), and the **loss curve**.
- A **feature-engineering switch**: raw (x, y) inputs, or engineered
  features (x², y², xy, sin 4x, sin 4y). Raw inputs crawl on the spirals;
  engineered features solve them in seconds — representation beats model
  size, demonstrated live.

## The interesting engineering

- **Backprop by hand.** The chain rule over plain arrays (~60 lines),
  sigmoid + binary cross-entropy at the output so the output delta reduces
  to `prediction − label`.
- **Momentum matters.** Plain SGD flatlined near 60% on the spirals; adding
  momentum 0.9 and Xavier-scale initialisation fixed optimisation — a small
  taste of why real frameworks ship better-than-vanilla optimisers.
- **Honest rendering.** The boundary is recomputed from the current weights
  every frame — what you see is always the network's true state.

## Run locally

Open `index.html` in a browser. That's it.
