## 1 RABIT experimental results and memory budget estimates

RABIT keeps all bitmaps in memory because it targets in-memory DBMSs. If a run needs more memory than the machine's physical RAM, the operating system swaps bitmaps to and from disk, which slows the run significantly, as Figure 9 of the paper shows. On our server with 64 GB of RAM, 20 of the 36 configurations in Figure 9 fit in memory (Section 2.1). To run the other 16 configurations in memory (without swapping), reviewers can use a machine with more RAM and set `--memory-gib` accordingly. Section 2.2 lists the estimated memory requirement of each of these configurations.


## 2.1 Measured results

### Paper Section 5.1 - 100 million rows, C = 1,000

| Method | Mean trial time (min) | Total time for three trials (min) | Index size on disk (GiB) |
|---|---:|---:|---:|
| EE | 0.34-1.63 | 1.03-4.89 | 0.723 |
| RE | 0.59-10.79 | 1.77-32.36 | 11.636 |
| GE50 | 0.11-0.21 | 0.32-0.63 | 0.953 |
| GE100 | 0.18-0.31 | 0.55-0.94 | 0.843 |
| GE200 | - | - | 0.783 |

We tested each of the four methods under ten configurations, with three trials per configuration and 200 attempted operations per worker. The two time columns show the ranges across configurations for the mean time per trial and the total time for three trials, respectively. The 120 trials took about 3.27 hours in total, including initialization but excluding input generation. We included GE200 only in the index size comparison.

### Paper Section 5.2 - Figure 9

For both panels, we used 16 worker threads pinned to logical CPUs 0-7. Each worker attempted 1,000 operations per trial. Each row represents one configuration and reports the mean and total elapsed time across three trials.

#### Figure 9(a) - 100 million rows

| Cardinality C | Method | Mean trial time (min) | Total time for three trials (min) | Index size on disk (GiB) |
|---|---|---:|---:|---:|
| 100 | GE-C/20 | 0.7 | 2.1 | 0.788 |
| 100 | GE-C/10 | 1.3 | 3.9 | 0.677 |
| 100 | EE | 3.4 | 10.3 | 0.557 |
| 100 | RE | 3.1 | 9.2 | 1.162 |
| 1000 | GE-C/20 | 0.8 | 2.3 | 0.953 |
| 1000 | GE-C/10 | 1.8 | 5.4 | 0.843 |
| 1000 | EE | 5.2 | 15.5 | 0.723 |
| 1000 | RE | 26.9 | 80.6 | 11.636 |
| 10000 | GE-C/20 | 1.3 | 4.0 | 0.973 |
| 10000 | GE-C/10 | 6.9 | 20.6 | 0.863 |

Each cardinality requires about 0.373 GiB of additional disk space for the raw data column. Repeated trials and different GE configurations can reuse the same input files where applicable.

#### Figure 9(b) - 1 billion rows, C = 1,000

| Query width | Method | Mean trial time (min) | Total time for three trials (min) | Index size on disk (GiB) |
|---|---|---:|---:|---:|
| 5% | GE-C/20 | 5.7 | 17.2 | 9.531 |
| 5% | GE-C/10 | 27.6 | 82.8 | 8.428 |
| 15% | GE-C/20 | 8.9 | 26.6 | 9.531 |
| 15% | GE-C/10 | 29.6 | 88.9 | 8.428 |
| 25% | GE-C/20 | 12.1 | 36.3 | 9.531 |
| 25% | GE-C/10 | 30.5 | 91.6 | 8.428 |
| 35% | GE-C/20 | 15.5 | 46.4 | 9.531 |
| 35% | GE-C/10 | 31.5 | 94.4 | 8.428 |
| 45% | GE-C/20 | 18.5 | 55.5 | 9.531 |
| 45% | GE-C/10 | 32.8 | 98.3 | 8.428 |

The raw data column for Figure 9(b) requires an additional 3.725 GiB of disk space. Across both panels of Figure 9, the 60 completed trials took about 13.2 hours in total, excluding data generation, waiting time, and failed attempts.

## 2.2 Memory budget estimates

### Memory checks before each trial

Use `--memory-gib` to set the process memory budget based on the RAM available on your machine. Before starting a trial, the runner checks both conditions below. By default, it reserves 4 GiB of headroom for the host.

- Estimated process memory <= the budget set by `--memory-gib`.
- Estimated process memory + host headroom <= currently available physical RAM.

Adding swap space or extending the timeout does not bypass either check.

### Example - RE at C = 1,000 in Figure 9(a)

The measured peak resident set size (RSS) for this configuration was 30.9 GiB. The runner adds a 15% margin and rounds up to 35.6 GiB. This estimate falls within the default process budget of 48 GiB, so the first check passes.

With 4 GiB of headroom, the host needs at least 39.6 GiB of available RAM. If only 32 GiB is available, the runner blocks the trial. If 45 GiB is available, both memory checks pass.

### Requirements for the 16 omitted Figure 9 points

We did not complete these 16 configurations, so their execution times and peak RSS remain unknown. The runner uses the unrounded estimates for these checks. The table rounds each estimate up to the nearest 0.1 GiB.

| Configuration | Points | Estimated memory budget (GiB) |
|---|---:|---:|
| 9(a), C=10000, EE | 1 | 166.2 |
| 9(a), C=10000, RE | 1 | 422.5 |
| 9(a), C=100000, EE | 1 | 1609.0 |
| 9(a), C=100000, RE | 1 | 4194.4 |
| 9(a), C=100000, GE | 2 | 123.4 |
| 9(b), C=1000, EE | 5 | 166.2 |
| 9(b), C=1000, RE | 5 | 422.5 |

### Estimating the memory budget for RE

For a dataset with N rows and cardinality C, the runner calculates the theoretical size S of the uncompressed bitmaps in GiB as follows.

$$S = \frac{N \times C}{8 \times 1024^3}$$

In Figure 9(a), the measured peak RSS was approximately 3.35 times S at C = 100 and 2.65 times S at C = 1,000. These observations provide context for the runner's heuristic multiplier of 3. The following formula includes additional safety margins and gives the estimated process memory budget M in GiB.

$$M = (3S + 2) \times 1.2 + 1$$

For the specific workload at C = 1,000 in Figure 9(a), the runner uses the measured peak RSS plus 15% instead of this formula.

For example, at 100 million rows and C = 100,000 in Figure 9(a), S is approximately 1164.15 GiB. Rounding the estimated budget up to one decimal place gives **4194.4 GiB**. We have not validated the estimate at this scale. The actual peak RSS and minimum RAM requirement remain unknown.
