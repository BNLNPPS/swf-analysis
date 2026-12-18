# Using epicprod from an analysis

A physicist should be able to keep an existing analysis in its own
repository, choose its software and run part or all of it on distributed
resources. The proposed epicprod services cover discovery and access to
data, execution through PanDA, monitoring and use of the results. The
analysis determines the physics, the programs and their dependencies.

A useful test of the interface is whether someone outside the development
team can take an analysis from a few files to a production dataset without
changing the scientific calculation or adopting a new framework. A
[study](design.md#sharing-a-study) is optional throughout.

## From data discovery to a result

| Operation | What the physicist needs from epicprod |
| --- | --- |
| Discover | Find samples by process, particle, energy, production configuration and processing stage. Inspect the request, inputs, software versions, completion and known limitations. |
| Select | Resolve logical samples through retries to the actual datasets and files. Preview the number of files, events and bytes and distinguish estimates from measured counts. Save a selection that can be used again. |
| Access | Locate readable replicas, read a few files remotely, or request placement. Identify inaccessible or missing data before committing substantial computing. |
| Process | Supply the executable, environment, parameters and input selection. Run a small test, examine it and extend the processing. Keep the initiating identity with the request. |
| Follow | Trace a workflow or an individual task to jobs, logs and outputs. Distinguish a failed calculation from unavailable input or an interrupted transfer. Recover missing work. |
| Use | Locate and retrieve the output, inspect registration and retention, combine results and trace an unexpected observation back to its inputs. |

The [campaign catalog and completion service](https://github.com/BNLNPPS/swf-epicprod/blob/main/docs/EPICPROD_VALIDATION.md#completion-pull-epicprod-hosted)
provide a starting point. A catalog query can designate a moving sample.
A particular calculation needs the files it actually read, including the
revision of the selection, exclusions and event ranges. A saved selection
lets a physicist compare two programs on the same events even after new
files arrive.

## Snakemake and PanDA

An analysis program should be directly executable on a small input.
Snakemake expresses how programs depend on one another. PanDA provides
distributed execution. Epicprod connects the workflow to data discovery,
identity, monitoring, accounting and output management.

Dmitry Kalinkin's [PanDA executor plugin](https://github.com/eic/snakemake-executor-plugin-panda)
provides an integration route using standard Snakemake. Its
[executor implementation](https://github.com/eic/snakemake-executor-plugin-panda/blob/abb6aa01a156946847b6abf35e854243a398a123/snakemake_executor_plugin_panda/__init__.py)
submits tasks to PanDA, returns the external task identifier to Snakemake
and supports status checks and cancellation. It assumes no shared file
system. Workflow source distribution, access to input data and the return
of outputs therefore matter even for a two-rule example.

The proposed integration would let an investigator use the same rules
with a local executor and a PanDA profile. The workflow author specifies
resources and environment. Epicprod should associate each rule instance
with its PanDA work and the corresponding inputs and products. When a
workflow submits directly through the executor, the analysis operations
agent follows that submission. Recovery starts by checking what the
executor and PanDA have already done.

Snakemake is one client of the services. An ordinary batch task, a
notebook using iDDS functions and an AID2E optimization can all use the
[execution and data services](design.md#where-the-work-runs). A workflow
system that already manages its dependencies can continue to do so.

## miniana

`wenaus/miniana` is the proposed home of a small analysis sandbox for
ePIC simulation, reconstruction, analysis, validation and adaptive
workflows, using distributed computing and collaboration with AI.

The separate repository gives the analysis an independent development
cycle. It also makes its authors direct users of the production data they
deliver. They encounter the same catalog descriptions, access arrangements,
software environments and output handling as other physicists.

The initial organization is deliberately small.

- Ordinary programs implement individual measurements. Python, uproot,
  Awkward Array and ROOT are possible choices according to the calculation.
  A notebook can call the same routines used in batch processing.
- Snakemake rules connect input preparation, analysis, combination and
  plotting. The programs remain usable individually from a terminal.
- Each measurement produces a machine-readable result and enough
  information to inspect it. Figures and reports can be regenerated from
  the saved results.

Use the interfaces available to other physicists. When a missing operation
requires a temporary workaround, record the gap and use the experience to
improve the supported interface. This is a development practice. It
requires no special restrictions on the sandbox. A successful integration
demonstration should be repeatable with ordinary user access.

## Independent workflows

The ePIC [detector benchmarks](https://github.com/eic/detector_benchmarks)
and [physics benchmarks](https://github.com/eic/physics_benchmarks) already
organize analyses with Snakemake. They provide an independent test of
whether the services accommodate existing software. The
[generator benchmarks](https://github.com/eic/generator_benchmarks) extend
the range of applications upstream of detector simulation.

For an established workflow, identify where existing production files
can satisfy a rule's inputs and which configuration assumptions must hold.
An analysis that can read a file may still require a different detector
configuration, selection or event collection. Preserve the upstream
measurement definitions and credit the benchmark and revision used.

The [physics benchmark test format](https://github.com/eic/physics_benchmarks/blob/master/include/common_bench/benchmark.h)
and [collector](https://github.com/eic/physics_benchmarks/blob/master/bin/collect_tests.py)
already describe and collect test results. A workflow may supply plots,
histograms, summary files or an exit status. The
[measurement design](measurements.md) describes which of these can support
a distributed calculation and what additional evidence is needed.

## Collaboration at the command line

Direct dialogue between a physicist and a large language model (LLM) is
a principal working mode. The physicist can ask a model in a command-line
session to locate data, inspect the reconstruction source and suggest a
test. Either participant can develop the analysis program. They can
inspect the same output in a notebook, change the selection together and
submit the revised calculation within the user's authority.

The design should allow these transitions without copying state by hand
between a conversation, notebook and monitor. A task identifier returned
to a model should open the same task for the physicist. A plot annotated
in a notebook should be retrievable with its input selection and program
revision. The [study record](design.md#continuity-across-investigators-and-model-sessions)
lets either participant continue after the session ends.
