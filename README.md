# Model-Fitting-with-Forward-Selection

Project: Model Fitting with Forward Selection

Description:
This project demonstrates model fitting using forward feature selection, 
a stepwise regression technique. Forward selection starts with no predictors 
and iteratively adds the variable that improves the model the most at each step. 
It helps in identifying the most important features for predictive modeling.

Files Included:
- DataSet.csv       : Dataset used for analysis
- Model Fitting with Forward Selection.Rmd : R Markdown file with analysis and code
- Model-Fitting-with-Forward-Selection.docx : Word version of the report
- Model-Fitting-with-Forward-Selection.Rproj : R project file
- README.txt       : Project description

How to Use:
1. Open the R project in RStudio.
2. Install required R packages:
   - tidyverse
   - caret
   - stats
3. Load the dataset (DataSet.csv).
4. Run the analysis in the R Markdown file.
5. Review selected features, model performance, and visualizations.

Methodology:
- Start with no predictors in the model.
- Add variables one at a time, selecting the one that most improves model fit.
- Repeat until no further significant improvement is observed.
- Evaluate the final model using metrics like R-squared and AIC/BIC.

Contributing:
Contributions are welcome. Fork the repository, make your changes, and submit a pull request.


