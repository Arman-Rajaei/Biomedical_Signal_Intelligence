# SNA Analyzer: A Signal Processing and Machine Learning Toolkit for Neural and Cardiovascular Signals

A MATLAB app for sympathetic nerve activity (SNA) analysis. Raw recording in, clustered spikes and bursts out.
> **Note:** The full implementation is maintained in a private research repository.
## Overview

This project sits at the intersection of biomedical signal processing, algorithm development, and machine learning. Wavelet-based signal processing handles denoising and pattern detection in low-SNR recordings, algorithm development connects the different stages of the pipeline, and machine learning wraps the back end. Using k-means clustering with elbow analysis, the final stage explores the relationship between action potentials and bursts, turning a complex research workflow into a usable end-to-end software tool.

![Pipeline overview](figures/1.png)



## Walkthrough

![End-to-end walkthrough](figures/GUI.gif)

## Pipeline stages

### 1. Import

Load one signal file and one or more noise files. Signal, arterial blood pressure, raw SNA, and the integrated SNA channel are previewed in a linked four-panel view. A toggle flips the preview between the signal and the concatenated noise buffer.

![Import tab](figures/A1.png)

### 2. AP detection

Continuous wavelet transform of the noise buffer sets an amplitude threshold. The same wavelet applied to the signal locates candidate action potentials, which are then filtered by signal amplitude, extracted into fixed-length windows, and realigned to the true local peak.

![AP detection tab](figures/A2.png)

### 3. New mother wavelet

The mean spike waveform becomes a custom mother wavelet through `pat2cwav`. Rerunning AP detection with this new wavelet produces a refined template. Iterations are unlimited, and each new wavelet overlays on the plot so you can watch the shape converge.

![New mother wavelet tab](figures/A3.png)

### 4. Burst detection

The integrated SNA is low-frequency filtered, thresholded against a level derived from the noise buffer, then merged across small gaps. Short bursts are dropped, and burst boundaries are refined against a smoothed version of the filtered signal. Detected bursts are drawn over the raw integrated signal for visual verification.

![Burst detection tab](figures/A4.png)

### 5. Clustering

K-means clusters all detected action potentials by amplitude and all detected bursts by amplitude. The grouped bar chart cross-tabulates the two: for each burst category (including APs that fell outside all bursts), it shows how the AP clusters are distributed. An elbow analysis on each side helps pick the optimum number of clusters. Start with a generous K, then dial back to where the WCSS decrease rate flattens.

![Clustering tab](figures/A5.png)

## Architecture

Each pipeline stage lives in a standalone function that can be called from the command line or unit-tested in isolation. The GUI is a thin layer that collects parameters and hands them off. This makes the tool usable both interactively and in batch mode.

![Architecture](figures/2.png)

## Parameters

Every knob that shapes the pipeline is exposed in the UI. Defaults are tuned for rat SNA recordings at 10 kHz. For other species or preparations, adjusting the sampling rate, dominant frequency, and AP length is usually enough to make the same pipeline work.

![Parameters](figures/3.png)

## Publication

The method and validation results are published in Autonomic Neuroscience (2026):
[https://www.sciencedirect.com/science/article/pii/S1566070226000263](https://www.sciencedirect.com/science/article/pii/S1566070226000263)

If you use the tool or the method in your own work, please cite that paper.

## 🧑‍💻 Author

**Arman Rajaei**
