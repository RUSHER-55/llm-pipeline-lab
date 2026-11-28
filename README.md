# LLM Pipeline Lab (Token to Space)

Live demo: https://llm-pipeline-explorer-five.vercel.app

## Problem
Tokenization and embeddings are the first steps inside every language model, but they happen out of sight, so they feel like magic.

## Solution and architecture
One HTML file with no server and no libraries.
1. **Tokenizer:** builds a vocabulary from a small corpus by word frequency. A slider shrinks the vocabulary, and dropped words are split into subword pieces by greedy longest match, with an `[UNK]` fallback.
2. **Embeddings:** each sentence becomes a 30-number vector (concept dictionary, hashed noise, mean pooling). PCA (power iteration) reduces it to 3D, k-means colours the clusters, and an HTML canvas draws the points with perspective and drag-to-rotate.

This is a simplified teaching demo, not a production tokenizer.

## Tech stack
HTML, CSS, vanilla JavaScript, Canvas 2D, deployed on Vercel.

## My contribution
Wrote the whole app myself (Aniket Panara): the tokenizer, the embedding and PCA code, the k-means clustering, the canvas renderer and the in-page documentation panel.

## Run locally
Open `index.html` in a browser.
