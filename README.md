# bio4bio

## CG Retreat 2025: Workshop #2: Bioinformatics for Bioinformaticians

A repo to guide discussions and enable cooperation between bioinformaticians.

## How does this work?

We are all bioinformaticians, so let's learn from each other. Share your experience and gain from others!

Create issues and/or vote on current issues that you feel like discussing during the session.

We will add summaries to the issues and an overall summary here.

## Theme

- Make our lives easier!
- Learn from each other
- Bioinformaticians anonymous: Bring it in. It's all good. We hear you! :)

## Slide deck

Slides are rendered using Quarto and can be rendered using the following command inside the assets folder:

```bash
quarto render slides/bio4bio_workshop.qmd
```

The output will be saved to `assets/docs/slides/bio4bio_workshop.html`.

It uses the [Specky theme](https://github.com/royfrancis/specky/tree/main?tab=readme-ov-file), generally used by NBIS.

### Rendered Slides

Link to rendered slides: [Bio4Bio Workshop](https://raw.githack.com/addityea/bio4bio/refs/heads/main/assets/docs/slides/bio4bio_workshop.html)


## Links

- [NBIS FAIR research workshop](https://nbisweden.github.io/workshop-reproducible-research/home_schedule.html): Self paced course on FAIR research practices
- [DOME](https://dome-ml.org/): Community Standard for Transparent Machine Learning: Database of annotations for published papers describing machine learning moethods in biology
- [CodeCarbon](https://codecarbon.io/): Track and reduce the carbon footprint of your code
- [ReproZip](https://www.reprozip.org/): Tool to help you package your research code and data for reproducibility
- [FAIR Cookbook](https://faircookbook.elixir-europe.org/): A collection of practical recipes to help you make your data and services FAIR
- [nf-core](https://nf-co.re/): A community effort to collect a curated set of analysis pipelines built using Nextflow
- [Snakemake](https://snakemake.github.io/): A workflow management system to create reproducible and scalable data analyses
- [Nextflow](https://www.nextflow.io/): A workflow management system to run and scale bioinformatics pipelines
- [Dockstore](https://dockstore.org/): A platform for sharing and finding bioinformatics tools and workflows

## Minutes of the meeting

*16th October 2025*

### Dealing with HPCs

- Offline HPC is a challenge when it comes down to running workflows. Solutions include:
- Mostly use containers. Local nodal clusters exist, especially in Uppsala University.
- Up to date modules are delayed by IT when relying on them for installation, better use Containers
- Bianca HPC runs courses

### Trusting AI tools

- AI skepticisin exists but AI is a boon as a whole
- Validation of outputs especially from young students is important
- Wishful thinking is a problem: AI will give the desired output
- Important to know who is the `Pilot` and who is the `Copilot`
- Simpler tasks like syntax correction are easier to trust
- Niche issues for specific domains are harder to trust: Eg. Nextflow modules etc.
- AI learns on human outputs, future models will have more inputs from the AI generated data: Thing to look out for
- Github Copilot review is a nice sanity check

### Top hurdles in bioinformatics

- Pipelines are based on assumptions and if they are't met on the HPC, they break
- Documentation is often lacking
- Lack of standardization in file formats
- Compute resrouces are not always available
- Apptainer on M1 thru Docker is a solution
- Link to the Docker to Apptainer Docker: 

### Communication with non-sepcialists

- Non-experts generally have a point of view that sometimes doesn't align with reality
- Somethings that look mundane to them are actually complex: Eg. "Flip the heatmap"
- Expected turnaround times are often unrealistic
- Important to set expectations early on
- People don't know what they want and confused by the results/ interpret too much from too little data
- Results delivery is varied, somtines just a simple Excel sheet is enough, sometimes a full report is needed
- Sometimes there are standard analysis, which makes things easier but the custom analysis is complicated at times

### Workflow managers

- Standard clinical nodes run things on WMs
- Research nodes are more flexible, but WMs are still useful
- WMs are useful for reproducibility, but not always necessary

