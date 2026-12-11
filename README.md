# MAPLE clinical microbiome analysis

Source-only archival workflow for a multicentre clinical microbiome study. Includes taxonomic profiling, alpha diversity, weighted UniFrac, PERMANOVA, differential abundance and longitudinal and clinical covariate analyses.

## Privacy and access
No participant metadata, sequences, abundance tables, rendered clinical reports or sample-specific exclusion lists are distributed. Original exclusion identifiers are replaced with a locally supplied list. Use only institutionally authorized data in a secure environment. Do not publish generated outputs without review.

## Running
The historical notebook requires study-specific input files in `data/private/`, authorized sample exclusions in `data/private/excluded_sample_ids.txt`, the listed R/Bioconductor libraries, Pandoc, and the original compatible ANCOM-BC implementation (`scripts/ancom_bc_v1.0.R`, not distributed here until redistribution rights are established). LDM is an optional dependency for its corresponding analysis section. Source-only archival copy; not validated end-to-end with relocated inputs. Inspect data paths and study-specific assumptions before running.

The notebook writes private intermediates to `results/private/`. Keep all generated outputs out of version control.

No new license is assigned pending confirmation of source-code ownership and collaborator/institutional permissions.
