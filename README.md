# Out-of-Order Superscalar Processor Simulator

A C++ simulator for modeling an out-of-order superscalar processor and analyzing how Reorder Buffer size and Issue Queue size affect processor performance.

## Overview

This project simulates a dynamic superscalar processor capable of fetching, issuing, executing, and retiring multiple instructions per cycle. It was built to study instruction-level parallelism and evaluate performance tradeoffs using microbenchmark traces.

## Features

- Out-of-order execution simulation
- Superscalar fetch and issue support
- Reorder Buffer, ROB, modeling
- Issue Queue modeling
- Pipeline performance analysis
- Microbenchmark-based evaluation
- IPC and cycle count measurement

## Build

Compile the simulator using:

```bash
make
