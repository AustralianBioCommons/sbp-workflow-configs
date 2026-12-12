# sbp-workflow-configs
The centralised repository to manage all Structural Biology Platform workflow configurations 

## Offline execution of workflows in _workflow_ queue

When running workflows offline in _workflow_ queue with `nextflow/25.10.x` via Seqera, the following steps can be used to ensure that the workflow runs successfully without external network access.

1. Clone the workflow repo to a local directory on Gadi, under a folder named after the GitHub organisation (e.g. `AustralianBioCommons`). For example:

    ```bash
    cd /path/to/local/directory
    mkdir AustralianBioCommons
    cd AustralianBioCommons
    git clone https://github.com/AustralianBioCommons/sbp-proteinfold.git
    ```

2. Within the Seqera pre-run script, set the `NXF_ASSETS` environment variable to point to the parent directory of the GitHub organisation folder, while also setting `NXF_OFFLINE` to `true`. For example:

    ```bash
    module load nextflow/25.10.4
    export NXF_OFFLINE=true
    export NXF_ASSETS=/path/to/local/directory
    ```

3. Run the workflow via Seqera, using the Git repo as the "Pipeline to launch" (e.g. `https://github.com/AustralianBioCommons/sbp-proteinfold.git`)

## Using mini or prod databases with _protienfold_ and _wisps_

To use different databases across different SBP instances (e.g. mini databases on `dev` and prod databases on `staging`/`prod`), set the `PF_DB_BASE_DIR` environment variable to the appropriate database base directory before running the _protienfold_ or _wisps_ workflows. On Seqera, this can be set in the pre-run script.

To use mini databases:
```bash
export PF_DB_BASE_DIR="/g/data/if89/proteinfold_dbs/proteinfold_minidbs"
```

To use prod databases:
```bash
export PF_DB_BASE_DIR="/g/data/li87/proteinfold_dbs"
```

## Input-aware walltime config for _proteinfold_ and _wisps_

The walltime of the `COLABFOLD_BATCH` and `RUN_BOLTZ` processes is not fixed. It is estimated from the size of the input, so small jobs don't over-request time and large jobs don't time out.

**How the time is defined**
- **colabfold_batch**
    - The total sequence length of each prediction is read from the header line of its A3M file (`#len1,len2,...  copy1,copy2,...`), so the large alignment is never read.
    - Longer sequences take disproportionately longer, so the sequence length is mapped to an estimated run time by size tiers.
    - A fixed base time is added for startup and buffer.
    - The estimate is rounded up to whole hours and capped at the maximum walltime of the queue.
- **boltz**
    - The size of the input YAML file is used as a proxy for the total sequence length, since the sequences are stored in the file.
    - The time is the total input size divided by a fixed rate (`BOLTZ_INPUTS_PER_HOUR`, KB per hour), rounded up to whole hours.

**Pipeline specifics**
- **proteinfold**: each task predicts one complex, so the time depends on the sequence length and on the number of recycles (`colabfold_num_recycles`).
  ```
  time = ceil_hours(BASE_MIN + colabMinPerCycle * params.colabfold_num_recycles) * task.attempt
  ```
- **wisps**: each task processes a batch of A3M files, so the time is the sum of the estimates for the files in the batch.
  ```
  time = ceil_hours(BASE_MIN + SUM(colabMinutes)) * task.attempt
  ```

`ceil_hours` rounds up to whole hours, and every estimate is capped at `MAX_H`. `colabMinPerCycle` and `colabMinutes` are the sequence-length tiers defined at the top of the config. `task.attempt` increases the requested time on each retry, if failed tasks are retried.