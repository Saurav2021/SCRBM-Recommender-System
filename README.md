# SCRBM — Semantic-Collaborative Restricted Boltzmann Machine

> **Paper under review** — Springer JAIHC (Journal of Ambient Intelligence and  
> Humanized Computing), 2026. Code released upon acceptance.

## Overview
Hybrid architecture fusing energy-based collaborative filtering (RBM) with  
Sentence-BERT semantic embeddings via learnable convex blend.  
Extended as SCRBM+ with density-adaptive four-way gating.

## Results
| Dataset | HR@10 | NDCG@10 | vs LightGCN |
|---------|-------|---------|-------------|
| MovieLens-1M | 0.7367 | 0.5513 | +5.7% HR@10 |
| MovieLens-10M | — | — | +34.9% HR@10 |
| Cold-start (<20 interactions) | — | — | +87% HR@10 vs NCF |

## Authors
Saurav Kumar (1st), Ayush, Sanjana Verma, Govind Kumar Jha  
GEC Munger, Bihar Engineering University
