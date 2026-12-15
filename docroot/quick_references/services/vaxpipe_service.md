# Vaxpipe Service

## Overview

The Vaxpipe Service proposes stabilising point mutations for a **symmetric homo-oligomer antigen**. It takes an assembled structure — not a sequence — and runs three independent design methods over it, then keeps the substitutions the methods agree on and scores each one with Rosetta.

The central idea is **cross-method agreement**. Each design branch proposes candidate substitutions on its own; a substitution proposed by more than one branch carries more evidence than one proposed by a single branch.

| Design branch | What it does |
|---|---|
| **ESM** | ESM-2 (`esm2_t33_650M_UR50D`) substitution probabilities, sampled inside Rosetta |
| **ProteinMPNN** | ProteinMPNN sequence probabilities, sampled inside Rosetta |
| **Interface design** | Rosetta symmetric interface `FastDesign` |

Designs are applied to **chain A**; chain B is treated as the interface partner, so substitutions are evaluated in the context of the oligomeric interface rather than on an isolated monomer. This matters for vaccine antigen work, where the goal is usually to rigidify an assembled glycoprotein in a particular conformation.

Each surviving candidate is then modelled in Rosetta against a relaxed wild-type control and reported in **Rosetta Energy Units (REU)**.

## See also

- [Protein Stability Prediction Service (stabiliNNator)](/quick_references/services/stabilinnator_service) — per-residue proline and disulfide scoring on a single structure
- [Protein Structure Prediction Service](/quick_references/services/predict_structure_service) — generates the structures this service consumes

## Using the Vaxpipe Service

The **Vaxpipe** submenu option under the **Services** main menu (Protein Tools category) opens the submission form. *Note: You must be logged into BV-BRC to use this service.*

![Vaxpipe menu option](../images/vaxpipe/vaxpipe_services_menu.png)

If you have a sequence rather than a structure, run the [Protein Structure Prediction Service](/quick_references/services/predict_structure_service) first and use its top-ranked model (`model_1.pdb`) as the input here.

## The pipeline canvas

The form opens on a diagram of the whole pipeline. It is not decoration — every number on it is editable, and it updates live as you change settings.

![Vaxpipe pipeline canvas](../images/vaxpipe/vaxpipe_pipeline_canvas.png)

Two readouts are worth watching, because they tell you how large your run will be before you commit to it:

- **Sampling lanes** — `iterations × active branches = total sampling jobs`
- **Rosetta energy** — `mutations × branches × 2 × structures = total models`. The factor of 2 is the design model plus its wild-type control.

### Presets

Three presets set all three size parameters at once. Changing any value individually switches the chip to **Custom**.

| Preset | Iterations | Mutations | Structures | Use for |
|---|---|---|---|---|
| **Scout** | 50 | 10 | 5 | A quick look at which positions the methods agree on |
| **Reference** *(default)* | 200 | 20 | 20 | The reference workflow's run size |
| **Deep** | 500 | 50 | 50 | More samples and more candidates, for a final shortlist |

The form is a five-step sequence. Use **Next** and **Back**, the arrow keys in the canvas header, or click a numbered node to jump — though jumping ahead still requires visiting the steps you skipped.

## Step 1 — Input structure

![Input structure step](../images/vaxpipe/vaxpipe_step1_input_structure.png)

### PDB structure

A PDB file from your workspace containing a **symmetric homo-oligomer with at least two chains**. Type to filter, or use the folder button to browse the workspace.

On selection the file is parsed and validated, and the result is reported directly under the field — for example `2 chains · 44 residues each · 100% identical`. A structure that does not qualify is rejected with the reason, such as *"Vaxpipe needs a symmetric homo-oligomer with at least two chains; this file has 1."* A monomer predicted by a structure-prediction service will be rejected for this reason.

The accepted structure is rendered in the **Structure preview** panel: left-drag to rotate, scroll to zoom, right-drag to pan.

### Sample name

A prefix applied to every output file. It is filled in automatically from the structure name and the time you selected it — `3ft7_clean_0001_disulfide_20261211-175119` — so repeated runs from the same structure stay distinct. You can replace it.

## Step 2 — Sampling lanes

![Sampling lanes step](../images/vaxpipe/vaxpipe_step2_sampling_lanes.png)

Each branch can be switched off independently. At least one must be on. Turning a branch off removes it from the consensus calculation as well as from sampling, so a two-branch run reports agreement as `2/2` rather than `3/3`.

| Setting | Range | Default | Description |
|---|---|---|---|
| **Iterations** | 1–500 | 200 | Design samples drawn per method |
| **Seed offset** | — | 0 | Offsets the random seed; change it to draw a different sample from the same settings |

Iterations is the main cost driver for the design stage: total sampling jobs are `iterations × active branches`.

## Step 3 — Consensus ranking

![Consensus ranking step](../images/vaxpipe/vaxpipe_step3_consensus_ranking.png)

The top substitutions from each branch are pooled and carried into the energy stage.

| Setting | Range | Default | Description |
|---|---|---|---|
| **Mutations** | 1–50 | 20 | Top substitutions **per method** carried into the energy stage |
| **Mutation list mode** | — | One task per mutation (reference) | The reference mode reproduces the reference workflow exactly; the optimised mode differs slightly from it |

**Important:** if **Mutations** exceeds the number of distinct substitutions the sampling stage actually found, the run fails late — after the design stage has already completed. Keep it comfortably below the number of designable positions in the chain, particularly on short chains.

## Step 4 — Rosetta energy

![Rosetta energy step](../images/vaxpipe/vaxpipe_step4_rosetta_energy.png)

Each candidate is scored against the relaxed wild-type in Rosetta Energy Units — a design-versus-wild-type comparison, **not a ΔΔG**.

| Setting | Range | Default | Description |
|---|---|---|---|
| **Structures per mutation** | 1–100 | 20 | Rosetta structures sampled behind each energy-difference distribution |
| **Relax seed** | — | 1 | Seed for the wild-type relax |
| **Control seed** | — | 1 | Seed for the per-mutation control |
| **Control mode** | — | Control per mutation (reference) | How wild-type controls are generated |

This step dominates total run time. Total models are `mutations × branches × 2 × structures` — on the Reference preset, 2,400 models.

## Step 5 — Output & launch

![Output and launch step](../images/vaxpipe/vaxpipe_step5_output_launch.png)

The **Run summary** on the right restates every choice with an **Edit** link back to the relevant step, and lists anything still outstanding before the run can be submitted. **Copy** puts the summary on the clipboard; **Start over** clears the form.

### Output Folder

The workspace folder the result folder is written into. The selector reports whether you can write to the chosen folder before you commit to it, and can create a folder in place.

![Output folder selector](../images/vaxpipe/vaxpipe_output_folder_selector.png)

### Output Name

The name of the result folder created inside the Output Folder.

```
<Output Folder>/<Output Name>
```

### Licence acknowledgement

Vaxpipe runs Rosetta under a **[RosettaCommons academic licence](https://github.com/RosettaCommons/rosetta/blob/main/LICENSE.md)**. The image is not distributed; the software is reached as a service. The acknowledgement must be ticked before the run can be submitted.

Once all five steps are complete, **Submit mutations** launches the run and opens its run page.

*Note: a full run launches hundreds of Rosetta design jobs and takes hours. You do not need to keep the page open — see [Following a run](#following-a-run).*

## Following a run

**Your runs** lists every Vaxpipe submission, newest first, with its state, sample name, creation time, duration and run id. Runs in progress show a live elapsed time.

![Vaxpipe runs list](../images/vaxpipe/vaxpipe_runs_list.png)

Selecting a run opens its page. While the run is in progress this shows the workflow broken into three stages — **preprocess**, **design** and **analysis** — each expandable into its individual steps with their own status, elapsed time and task count. The currently running step is expanded automatically.

**Run state is held on the server, not in the browser.** You can close the page, or the browser entirely, and return to the run's URL later without losing anything — the run continues regardless and the page restores its full state. A finished run is marked *"Finished — no longer updating"* and stops polling.

**Cancel run** stops a run in progress. **Open output folder** jumps to the results in the workspace.

## Output Results

A completed run writes its results to `<Output Folder>/<Output Name>` and presents them on the run page in four sections.

### Consensus substitutions

The pooled ranking across all active branches.

![Consensus substitutions table](../images/vaxpipe/vaxpipe_results_consensus.png)

| Column | Description |
|---|---|
| `Substitution` | The proposed change, e.g. `Y40F  Y → F` |
| `Position (sequence index)` | Index into the chain's sequence — **not** a PDB residue number |
| `Branches` | Which branches proposed it, and at what rank within each |
| `Total count` | Pooled number of times it was proposed across branches |
| `Best median ΔREU` | Best median energy difference among the branches that proposed it |

Only the top 20 are shown; the full set is in the downloadable CSVs. Because each branch contributes only its own top-ranked mutations, a substitution found by one branch may simply rank below another branch's cut-off rather than being absent from it.

### Mutations by design branch

A tab per branch, with the per-model statistics behind each substitution and charts of count and energy distribution.

![Mutations by design branch](../images/vaxpipe/vaxpipe_results_by_branch.png)

| Column | Description |
|---|---|
| `Rank` | Position within this branch's ranking |
| `Count` | Times this branch proposed the substitution |
| `Median ΔREU` | Median over the `n` design models scored |
| `Min design – min control` | Lowest design total score minus the lowest relaxed wild-type total score across models, in REU — **not** the smallest per-model ΔREU |
| `SD` | Standard deviation over the `n` models |
| `n` | Design models scored |

In the box plots: the box spans Q1 to Q3, the line across it is the median, and the whiskers are the minimum and maximum of the models — not Tukey's 1.5 × IQR whiskers. The dashed line marks zero, i.e. no change from the wild type.

### Structure

The input structure with the top substitutions of the selected branch marked on chain A, alongside the mapping from sequence index to the structure file's own residue numbering.

![Structure viewer and downloads](../images/vaxpipe/vaxpipe_results_structure_downloads.png)

### Run facts and Downloads

**Run facts** records the sample, workflow, submission id, active design branches, designed chain, submission and completion times, and the full parameter set the run used — enough to reproduce it exactly.

**Downloads** links the output folder and, for each branch, three CSVs: `frequency`, `energy summary` and `energy samples`.

## Interpreting the results

### What ΔREU measures

**ΔREU is a design-versus-wild-type comparison in Rosetta Energy Units.** It is *not* a ΔΔG and is *not* comparable across different input structures. Lower energy means more stable, so a negative ΔREU is a design scoring better than the relaxed wild type.

More precisely, it is **the energetic cost of forcing a given substitution**. The control arm returns the relaxed wild-type pose essentially unchanged, while the design arm threads in the mutation and rebuilds around it — so ΔREU answers "what did this mutation cost?", not "which of two optimised states is better?".

### Expect most candidates to score positive

This surprises people, so it is worth stating plainly. On the `3ft7` benchmark — 180 scored candidates, three replicates × three branches × twenty mutations — **only 4 had a negative median ΔREU**. Typical medians were around +10 REU for ESM and ProteinMPNN and +18 for interface design.

That is a property of the measurement, not a sign that the run went wrong:

- The wild type has been **relaxed into a minimum of the same energy function** used to judge the designs, so any forced change starts at a disadvantage.
- **ESM and ProteinMPNN rank residues by sequence likelihood**, which is a different objective from structural stability. They propose what is plausible in natural sequences; Rosetta then prices it.

So read the energy column as a **cost to be minimised, not a stability prediction to be confirmed**. The interesting candidates sit near zero — a substitution costing 0.5 REU that three branches proposed is a far better lead than one costing 40 REU, and neither is evidence of improved stability on its own.

### Reading the tables

Four things are worth knowing:

- **Counts have a ceiling, so `Branches` is the better signal.** A substitution carried by *every* design scores exactly the iteration count — 200 of 200 on the Reference preset. The ESM and ProteinMPNN branches both produce a number of these saturated substitutions, so the top of the table is often a group tied at the maximum, ordered arbitrarily among themselves. Raising **Iterations** moves the ceiling rather than breaking the tie. How many branches proposed a substitution is the more reliable evidence.
- **Positions are sequence indices**, not PDB residue numbers. The Structure section gives the mapping for the substitutions it marks.
- **Agreement is about position and identity**, so the same position may appear several times with different substitutions — look at the position as well as the individual change.
- **The two signals are independent, which is the point.** `Branches` comes from the design methods, ΔREU from Rosetta's energy function. A candidate that several branches propose *and* that costs little energy has support from two directions; a candidate strong on one axis alone has not.

**These rankings are a shortlist for experimental testing, not a prediction of experimental outcome.** The service narrows a design space to a testable handful; it does not tell you which substitutions will stabilise the antigen at the bench.

The figures in this section come from one 44-residue homo-dimer. They describe what the output typically looks like, not a guarantee for every antigen — and whether a given cost is acceptable for your target is a judgement for you, not a threshold the service applies.

## Run times

Observed end-to-end durations for a 2-chain, 44-residue homo-dimer with all three branches active:

| Preset | Typical duration |
|---|---|
| Scout (50 / 10 / 5) | ~10 minutes |
| Reference (200 / 20 / 20) | ~2.5–3 hours |

**Running several jobs at once slows all of them down considerably.** Three concurrent Scout runs on the same cluster took 43–52 minutes each, against ~10 minutes for the same run on its own. A single run already expands to use all the cores available to it, so additional runs compete for the same processors rather than queueing behind one another — three at once is roughly four to five times slower each, and the set finishes no sooner than running them one after another would. Expect individual steps to sit in **Dispatched** for minutes while they wait for a free processor. If your runs are large, submitting them one at a time is usually the better choice.

Duration scales with iterations, mutations and structures per mutation, and with chain length. The figures above are measurements from a development cluster, not guarantees.

## About the pipeline

This service wraps the **vaxpipe** pipeline developed by the Schoeder lab ([github.com/schoederlab/vaxpipe](https://github.com/schoederlab/vaxpipe), MIT licence), a Snakemake workflow for structural modelling of symmetric protein complexes with Rosetta. The BV-BRC service runs the same design branches and scoring protocol, with the workflow orchestration and the submission form provided by BV-BRC.

Two differences are worth knowing if you are comparing against the upstream pipeline:

- Upstream also runs **PROSS**, a separate design protocol that combines a sequence profile built from UniRef30 with Rosetta `FilterScan`, so that a substitution has to be both *allowed* by the profile and *stabilising* by Rosetta. PROSS is **not exposed by this service** — only the ESM, ProteinMPNN and interface-design branches are. Note that upstream runs PROSS *alongside* those branches rather than on top of them: neither reads the other's output. Its absence here means PROSS's own results are not produced, not that the three branches are missing a filter they would otherwise have.
- **Structures per mutation**, **Seed offset**, **Relax seed** and **Control seed** are form controls added by this service. Upstream fixes the structure count at 20 and does not expose seeds.

All Rosetta steps run inside the RosettaCommons Rosetta container under an [academic licence](https://github.com/RosettaCommons/rosetta/blob/main/LICENSE.md).

## References

- Lin Z et al. **Evolutionary-scale prediction of atomic-level protein structure with a language model.** *Science* 379, 1123–1130 (2023). [doi:10.1126/science.ade2574](https://doi.org/10.1126/science.ade2574)
- Dauparas J et al. **Robust deep learning–based protein sequence design using ProteinMPNN.** *Science* 378, 49–56 (2022). [doi:10.1126/science.add2187](https://doi.org/10.1126/science.add2187)
- Leman JK et al. **Macromolecular modeling and design in Rosetta: recent methods and frameworks.** *Nature Methods* 17, 665–680 (2020). [doi:10.1038/s41592-020-0848-2](https://doi.org/10.1038/s41592-020-0848-2)
