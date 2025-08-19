# Acute Myeloid Leukemia Heatmap Analysis

This repository contains an R analysis workflow for creating clustering heatmaps from RNA-sequencing data of acute myeloid leukemia (AML) samples. The analysis generates annotated heatmaps to visualize gene expression patterns and sample clustering.

## Background

This analysis uses the [acute myeloid leukemia sample dataset](https://www.refine.bio/experiments/SRP070849) from [Shih et al., 2017](https://pubmed.ncbi.nlm.nih.gov/28193779/), which has been pre-processed by [refine.bio](https://www.refine.bio/). The dataset contains 19 samples from AML model mice with different mutation types (IDH2, TET2, and wild-type) under various treatment conditions.

*This analysis has been adapted from the [refine.bio-examples notebook](https://alexslemonade.github.io/refinebio-examples/03-rnaseq/clustering_rnaseq_01_heatmap.html)*

## Prerequisites

### Software Requirements
- **R** (version 4.0 or higher recommended)
- **RStudio** (optional but recommended for running R Markdown notebooks)

### Required R Packages
The analysis will automatically install missing packages, but you can manually install them using:

```r
# Core packages
install.packages(c("pheatmap", "magrittr", "readr", "dplyr", "tibble"))

# For session info (optional)
install.packages("sessioninfo")
```

**Package descriptions:**
- `pheatmap` - Creates annotated heatmaps with hierarchical clustering
- `magrittr` - Provides pipe operators (%>%) for data manipulation
- `readr` - Fast and friendly file reading functions
- `dplyr` - Grammar of data manipulation
- `tibble` - Modern reimagining of data frames
- `sessioninfo` - Session information for reproducibility

## Data Requirements

The analysis expects the following data structure:
```
data/
└── SRP070849/
    ├── SRP070849.tsv              # Gene expression matrix
    └── metadata_SRP070849.tsv     # Sample metadata
```

### Data Download
1. Visit the [refine.bio dataset page](https://www.refine.bio/experiments/SRP070849)
2. Download the processed and quantile normalized data
3. Extract files to the `data/SRP070849/` directory

## Usage

### Running the Analysis

1. **Clone or download** this repository
2. **Set your working directory** to the repository root
3. **Ensure data files** are in the correct directory structure
4. **Run the R Markdown notebook** or execute the code chunks sequentially

### Code Execution Options

**Option 1: R Markdown (Recommended)**
```r
# In RStudio
rmarkdown::render("your_notebook_name.Rmd")
```

**Option 2: Line by line in R console**
Copy and paste code chunks from the notebook into your R console.

### Generated Outputs

The analysis creates the following directory structure and files:

```
├── data/                    # Input data directory
├── plots/
│   └── aml_heatmap.png     # Generated heatmap visualization
├── results/
│   └── top_90_var_genes.tsv # Filtered high-variance genes
└── your_notebook.html      # Analysis report (if rendered)
```

## Analysis Workflow

1. **Setup**: Creates necessary directories (`data`, `plots`, `results`)
2. **Data Import**: Reads gene expression matrix and metadata files
3. **Data Processing**: 
   - Orders samples to match metadata
   - Calculates gene variance
   - Filters genes in the upper quartile (top 25% most variable genes)
4. **Annotation Preparation**: Creates mutation and treatment annotations from metadata
5. **Heatmap Generation**: Creates clustered, annotated heatmap
6. **Export**: Saves heatmap as PNG and filtered genes as TSV

## Key Features

- **Hierarchical Clustering**: Both genes (rows) and samples (columns) are clustered
- **Gene Filtering**: Focuses on the most variable genes (upper quartile by variance)
- **Sample Annotation**: Color-coded annotations for:
  - Mutation type (IDH2, TET2, Wild-type)
  - Treatment conditions
- **Row Scaling**: Gene expression values are scaled across samples
- **Customizable**: Easy to modify filtering criteria, color schemes, or clustering parameters

## Customization Options

### Modify Gene Selection
Change the variance threshold:
```r
# Use top 10% most variable genes instead of 25%
upper_var <- quantile(variances, 0.9)
```

### Adjust Color Scheme
Modify the heatmap colors:
```r
# Use different colors
colorRampPalette(c("blue", "white", "red"))(50)
```

### Change Output Format
Save as different file types:
```r
# Save as JPEG instead of PNG
jpeg(file.path(plots_dir, "aml_heatmap.jpg"))
```

## Troubleshooting

### Common Issues

**Error: "cannot open file"**
- Ensure data files are in the correct directory (`data/SRP070849/`)
- Check file names match exactly: `SRP070849.tsv` and `metadata_SRP070849.tsv`

**Missing packages error**
- Install required packages manually using `install.packages()`
- Ensure you have internet connection for automatic installation

**Memory issues with large datasets**
- Consider filtering genes more aggressively (higher variance threshold)
- Increase R memory limits if needed

## Citation

If you use this analysis, please cite:
- **Original Data**: Shih, A. H., et al. (2017). Mutational cooperativity linked to combinatorial epigenetic gain of function in acute myeloid leukemia. *PubMed ID: 28193779*
- **Data Processing**: refine.bio - Multi-organism collection and processing of publicly available RNA-seq data
- **Analysis Template**: CCDL for ALSF refine.bio examples

## License

This analysis code is adapted from the refine.bio examples repository. Please check the original repository for licensing terms.

## Contact

For questions about this analysis, refer to the original [refine.bio examples documentation](https://alexslemonade.github.io/refinebio-examples/) or create an issue in this repository.