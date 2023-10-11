# Welcome to the tes-geant wiki!

Welcome to the GitHub Wiki for the GEANT4 simulation of Transition Edge Sensor (TES) sensitivity in a cryostat. This repository hosts a simulation of TES behavior within a cryogenic environment, designed for research purposes.

## Overview
Our simulation utilizes GEANT4, a versatile toolkit for particle-matter interactions. We model TES detectors in a cryostat to replicate realistic conditions, facilitating precise investigations into sensitivity and performance.

## Contents
Explore the Wiki pages for essential information, including installation guidelines and simulation usage examples.

## Getting Started
To begin, visit the relevant sections for setup and usage instructions. We encourage contributions to enhance our understanding of TES detectors in cryogenic settings.

Thank you for your interest in our simulation.
# Some useful advice. 

* Before submitting a job on Jubail check the [HPC load](https://crc-docs.abudhabi.nyu.edu/hpc/hpc_load/index.html#hpc-load). Specifically check for you partition's available cores and used cores to maximize the use of CPU's available to you. You can then include this number in your job script. 

* You can use preempt partition in case you might need more cores than available to `physics` or `students`. Beware that preempt uses mostly Dalma cores which means you probably won't have more than 8k cores at a time. Moreover, jobs pending approval in preempt partition can kill your job after a grace period of 30 minutes, therefore you should usually run short programs with as many cores as possible. 