# Two new GBS4EO papers headed to IGARSS 2027

## Introduction

Can a photonic quantum computer help us make sense of what satellites see? That’s the question behind GBS4EO, and today we’re sharing two new results from the project: a quantum-native method for choosing the most useful spectral bands in hyperspectral images, and a quantum-native approach to finding methane plumes in airborne imagery. We’re preparing both papers for submission to IGARSS 2027, the IEEE International Geoscience and Remote Sensing Symposium.

## About GBS4EO

GBS4EO (Gaussian Boson Sampling for Earth Observation) is a project in ESA Φ-lab’s Collaborative Innovation Network. It asks whether Gaussian Boson Sampling (GBS), a model of photonic quantum computing, can be useful for analyzing Earth Observation data. KP Labs leads the project as prime contractor, working with IT4Innovations National Supercomputing Center (Czech Republic) and Jagiellonian University (Poland).

The project links quantum machine learning to two concrete Earth Observation tasks: hyperspectral band selection and methane leak detection. The idea that ties the work together is to recast both tasks as graph problems that a GBS device can sample. Spectral bands or pixels become the nodes of a graph, and GBS is used to find densely connected groups of nodes. Those groups are then turned into selected features or segmentation labels.

Along the way, the team has built AI-ready datasets and classical baselines, the open-source Quantula library of Earth Observation algorithms, and a GBS Compiler that translates photonic operations into qubit-based circuits exportable as OpenQASM 2.0. Both repositories are public on GitHub.
