# Laptop Price Analysis: Power BI Dashboard

An interactive Power BI dashboard that analyzes 1,273 laptops across companies, laptop types, RAM, storage, operating systems, and prices.

## Dashboard Preview

![Dashboard](Dashboard.png)

## Dataset

- **File:** `laptopData.csv`
- **Rows:** 1,273 laptops
- **Columns:** Company, TypeName, Inches, ScreenResolution, Cpu, Ram, Memory, Gpu, OpSys, Weight, Price
- **Missing values:** None
- **Duplicate rows:** None

## Data Cleaning (Power Query)

- Removed the extra index column (`Unnamed: 0`)
- Converted `Ram` to `RAM_GB` (whole number)
- Converted `Weight` to `Weight_kg` (decimal)
- Split `Memory` into `Storage_GB` and `Storage_Type` (SSD, HDD, Flash, Hybrid)
- Extracted `Resolution`, `Touchscreen`, `IPS_Panel`, `Cpu_Brand`, and `Gpu_Brand` from text columns

## DAX Measures

```DAX
Total Laptops = COUNTROWS(Laptops)
Avg Price = AVERAGE(Laptops[Price])
Avg RAM (GB) = AVERAGE(Laptops[RAM_GB])
Avg Weight (kg) = AVERAGE(Laptops[Weight_kg])
Avg Screen Size = AVERAGE(Laptops[Inches])
Touchscreen % = DIVIDE(CALCULATE(COUNTROWS(Laptops), Laptops[Touchscreen] = TRUE()), COUNTROWS(Laptops))
IPS Panel % = DIVIDE(CALCULATE(COUNTROWS(Laptops), Laptops[IPS_Panel] = TRUE()), COUNTROWS(Laptops))
```

## Key Questions and Answers

**1. Which company has the most laptops?**
Lenovo (290), followed by Dell (287) and HP (266).

**2. Which laptop type has the highest average price?**
Workstation (121,498), followed by Gaming (92,204).

**3. Does a higher RAM mean a higher price?**
Generally yes. The average price for 8 GB is 63,161 and for 32 GB it is 181,849. However, 64 GB (117,512) is lower than 32 GB, so the relationship is not strictly linear.

**4. Which company has the highest average price, even with few laptops?**
Razer (178,282) has only 7 laptops, so this average is based on a small sample.

**5. Which operating system is the most common?**
Windows 10, with 1,047 laptops (about 83%).

## Tools Used

- Power BI Desktop
- Power Query (data cleaning)
- DAX (measures)

## Project Structure

```
├── laptopData.csv
├── laptop-details-dashboard.pbix
├── Dashboard.png
└── README.md
```

## Notes

- The price currency is not specified in the dataset.
- The OS donut chart shows 1,256 laptops, while the total is 1,273. The 17 laptops difference is due to missing OS categories in the chart, which I have not verified yet.

## Author

**Mohd Yusuf Ansari**
BCA Student | Aspiring Data Analyst
GitHub: [Analysewithyusuf](https://github.com/Analysewithyusuf)
