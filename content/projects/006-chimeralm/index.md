---
title: "ChimeraLM: Structural Variant Detection in WGA Long-Read Sequencing"
description: "An interpretable genomic language model that filters whole-genome-amplification chimeras from long-read sequencing data, so structural variant calls reflect real rearrangements."
categories: ["Bioinformatics", "Machine Learning"]
tags: ["Deep Learning", "Language Model", "Whole-Genome Amplification", "Structural Variants"]
date: 2025-01-23
featured: true
---

ChimeraLM is an interpretable genomic language model that separates genuine structural variants from amplification artifacts in whole-genome amplified (WGA) long-read sequencing data. It is described in the paper *A Language Model Enables Accurate Structural Variant Detection in Whole-Genome Amplified Long-Read Sequencing*.

## The problem: chimeras that look like variants

Single-cell and low-input sequencing rarely escapes whole-genome amplification, and the phi29 polymerase used in MDA switches templates mid-synthesis, joining discontinuous genomic loci into a single molecule.
The chimeric reads it produces generate split-read and coverage patterns that closely resemble genuine translocations and inversions, so alignment-based SV callers read amplification artifacts as real rearrangements and inflate false positives.

Existing tools patch this with handcrafted rules: SACRA splits reads at junctions found by read-versus-read alignment, 3rd-ChimeraMiner classifies reads with multiple reference alignments, and CADECT flags reads whose sliding windows align to one another.
Each targets a single structural signature on a single platform, and none of them looks at the nucleotide content around the junction.

## Design

{{< figure src="figure1.png" alt="ChimeraLM workflow and architecture, manuscript Figure 1: (a) single-cell long-read workflow with ChimeraLM integration; (b) bulk-supported label generation; (c) model architecture from single-nucleotide tokens through HyenaDNA encoding and attention pooling to a residual MLP classifier; (d) attention pooling mechanism" numbered="true" >}}

*Manuscript Figure 1, created in BioRender (Guo, Q., 2026).*

ChimeraLM formulates artifact detection as a sequence-modeling task and learns discriminative features directly from raw reads:

- **DNA encoder.** A pre-trained HyenaDNA backbone consumes single-nucleotide tokens with a context of up to 32,768 bp and returns contextualized hidden states of dimension 256; the Hyena operators capture local motifs and long-range dependencies in one pass.
- **Attention pooling.** A two-layer scoring network turns per-position hidden states into softmax weights, collapsing each read into a single learned weighted sum. The model focuses on informative regions instead of averaging the whole read, and the same weights reveal which positions drove the decision.
- **Residual MLP head.** A 256-to-512 expansion followed by residual 512-wide blocks (GELU, dropout 0.1) ends in two logits: biological versus artificial chimera.

The complete model carries roughly 4.2M trainable parameters and is trained end-to-end with PyTorch Lightning.

## Results

On Oxford Nanopore WGA datasets, ChimeraLM removes about 90% of chimeric reads while preserving 75--87% of gold-standard SVs and 75--86% of bulk-supported SVs.
That improves structural variant validation rates by 3.2- to 26.6-fold and removes the WGA-induced biases that distort SV type distributions.

## Paper and code

{{< github repo="ylab-hi/ChimeraLM" >}}

Chimeras also appear in other chemistries: for adapter-bridged artifacts in nanopore direct RNA sequencing, see [DeepChopper](/projects/005-deepchopper/).