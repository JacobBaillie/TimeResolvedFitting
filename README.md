Time-resolved data workflow

Time-resolved data has poor SNR, huge data density, baseline drift, artifacts, hidden signals (IRF), is time-consuming.

Goal: Extract the time-resolved signal without fitting the noise or being affected by artifacts.

Used a simple regression model first, observed instability, baseline issues. 
Then, removed the baseline using reference data, average data to reduce data density and improve SNR. 
Developed fitting formulae to account for signal response limits and eliminate artifacts by residuals analysis and dark subtraction. 
Set limits for fitting region to reduce edge effects. 
Automated workflow for many files and customizable parameters (fitting region, baseline, instrument response, averaging, output limits) and visualization options. 
Also outputs fitting quality (chi-squared). 
Supplemental analysis is possible to explore plausible signals hidden by instrument resolution/sensitivity

Workflow is rapid, easily tuned, adaptable to a variety of experiments, and enables quantifying the level of confidence in the result.
