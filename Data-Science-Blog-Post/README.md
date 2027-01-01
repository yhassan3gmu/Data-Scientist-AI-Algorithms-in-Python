# National Healthcare Complications and Deaths Analysis

## Project Overview

This project explores national healthcare quality measures related to
complications, mortality, and patient-safety events. Using the
`Complications_and_Deaths-National.csv` dataset, the analysis examines
national rates, reviews the distribution of those rates, compares
hospital performance categories where data is available, and evaluates
whether the available observations are sufficient for a basic predictive
regression model.

The motivation for the project is to practice a reproducible
data-analysis workflow: inspect a real-world dataset, identify missing
and unavailable values, clean data types, explore patterns through
visualizations, and assess the limitations of statistical modeling
before drawing conclusions.

## Libraries and Tools

-   **pandas** --- loads, inspects, cleans, and structures the dataset.
-   **NumPy** --- supports numerical operations and represents
    unavailable values as `NaN`.
-   **Matplotlib** --- creates the analysis figures.
-   **Seaborn** --- produces the distribution plot, boxplot, and
    correlation heatmap.
-   **scikit-learn** --- provides the train/test split, linear
    regression, and model evaluation metrics used in the regression
    feasibility check.

The analysis was developed in Python and presented as an exported
notebook.

## Repository Files

  -----------------------------------------------------------------------------
  File                                      Description
  ----------------------------------------- -----------------------------------
  `Project 1.html`                          Exported notebook containing the
                                            Python code, data inspection,
                                            visualizations, cleaning steps, and
                                            regression feasibility check.

  `Complications_and_Deaths-National.csv`   Original national healthcare
                                            dataset used as the input for the
                                            analysis.

  `Cleaned_Complications_and_Deaths.csv`    Cleaned dataset produced by the
                                            notebook. The file replaces
                                            `Not Available` entries with
                                            missing values, removes the
                                            entirely empty `Footnote` column,
                                            converts hospital comparison fields
                                            to numeric values, and converts
                                            date fields to datetime values.

  `README.md`                               Project overview, library
                                            descriptions, repository file
                                            guide, results summary, and
                                            acknowledgments.
  -----------------------------------------------------------------------------

`Cleaned_Complications_and_Deaths.csv` is generated when the
data-cleaning cell in `Project 1.html` is run.

## Analysis and Results

### Dataset inspection

The original dataset contains **20 observations and 10 columns**. It
includes 20 distinct healthcare measures, national rates, hospital
comparison counts, a footnote field, and reporting-period start and end
dates.

The `National Rate` variable has: - Mean: **7.206** - Median:
**3.605** - Standard deviation: **11.097** - Minimum: **0.18** -
Maximum: **50.15**

The wide difference between the minimum and maximum, together with the
standard deviation being larger than the mean, indicates substantial
variation among the reported national rates. The inpatient surgical
complications mortality measure (`ISCMR`) has the highest national rate
in this dataset at **50.15**. These measures may represent different
outcomes and rate definitions, so their values should not automatically
be interpreted as directly comparable risks.

### Exploratory data analysis

The notebook creates: - A histogram with a kernel density estimate to
examine the distribution of national rates. - A boxplot to inspect the
spread of national rates and identify potential outliers. - A
correlation heatmap comparing national rates with the available hospital
counts for hospitals rated worse, the same, or better, and hospitals
with too few cases.

The hospital comparison fields initially contain the text value
`Not Available`. These entries are converted to missing values before
calculating correlations. Correlations are therefore based on the
observations available for each variable pair and should be interpreted
with the dataset's limited sample size and missingness in mind.

### Data cleaning

The cleaning workflow: 1. Reloads the original CSV. 2. Replaces
`Not Available` with `NaN`. 3. Removes columns that are entirely empty.
This removes the `Footnote` column. 4. Converts the four hospital
comparison columns to numeric values. 5. Converts `Start Date` and
`End Date` to datetime values. 6. Exports the cleaned data to
`Cleaned_Complications_and_Deaths.csv`.

After cleaning, the dataset contains **20 rows and 9 columns**. The
national rates and date fields are complete, while the hospital
comparison columns retain missing values because the original data does
not provide those counts for every measure.

### Regression feasibility

A linear regression feasibility check was considered using the four
hospital comparison counts as features and `National Rate` as the
target. Only **11 complete observations** remained after rows with
missing model variables were excluded. Because the notebook uses 30
observations as its minimum threshold, it did not train or evaluate a
regression model.

This is an important result: the available complete cases are
insufficient for the project's stated predictive-modeling threshold. A
regression model should not be presented as reliable based on this
dataset and approach without obtaining more suitable observations or
otherwise addressing the data limitations.

## Acknowledgments

The analysis uses the `Complications_and_Deaths-National.csv` dataset
supplied with this project. The notebook and dataset provided the basis
for the code, cleaning workflow, and reported results.

**Dataset source:** The original download page or publishing
organization is not identified in the supplied project files. Add the
official dataset title, publisher, URL, and access date here before
distributing the repository, if available.

Thanks to the instructors, course materials, and documentation for the
Python libraries used in the project. Add specific names or references
where required by the course or dataset license.

## Reproducibility

To reproduce the analysis, place `Complications_and_Deaths-National.csv`
in the working directory used by the notebook and run the cells in
`Project 1.html`'s source notebook environment. Install the libraries
listed above if they are not already available. The cleaning step writes
`Cleaned_Complications_and_Deaths.csv` to the working directory.
