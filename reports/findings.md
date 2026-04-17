
# Diabetes Data Analysis Report

## Part A: Glucose Comparison

A random sample of **25 observations** was selected from the population using a fixed seed for reproducibility.

- **Sample mean of Glucose:** 116.6400
- **Population mean of Glucose:** 120.8945
- **Sample highest Glucose value:** 183
- **Population highest Glucose value:** 199

### Finding
The sample mean Glucose is close to the population mean, but not exactly the same because the sample contains only 25 observations.  
The highest Glucose value in the sample is lower than the population maximum, which shows that a small random sample may not capture the most extreme value in the full dataset.

---

## Part B: BMI 98th Percentile Comparison

- **Sample 98th percentile of BMI:** 40.2480
- **Population 98th percentile of BMI:** 47.5260

### Finding
The sample 98th percentile of BMI is lower than the population 98th percentile.  
This suggests that the small sample does not fully represent the upper extreme BMI values present in the population.

---

## Part C: Bootstrap Analysis for BloodPressure

Using **500 bootstrap samples** of size **150** each with replacement, the following average statistics were calculated for BloodPressure:

- **Average bootstrap mean:** 69.1763
- **Population mean:** 69.1055

- **Average bootstrap standard deviation:** 19.1689
- **Population standard deviation:** 19.3558

- **Average bootstrap 98th percentile:** 98.2538
- **Population 98th percentile:** 99.3200

### Finding
The average bootstrap mean is very close to the population mean.  
The average bootstrap standard deviation is also close to the population standard deviation.  
The average bootstrap 98th percentile is slightly lower than the population 98th percentile, but still very close.

This shows that bootstrap sampling provides a good estimate of the population statistics for BloodPressure.

---

## Overall Conclusion

- A small random sample can provide a general idea of the population, but it may miss extreme values.
- Percentile comparisons show that small samples may not represent the upper tail of the population very well.
- Bootstrap sampling improves estimation and produces statistics that are very close to the actual population values.
