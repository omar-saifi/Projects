# 🏠 Nashville Housing Data Cleaning (SQL)

## Overview
This project demonstrates **data cleaning and preparation** on a real estate dataset using **SQL Server**.  
The goal is to transform raw housing data into a clean, structured dataset ready for analysis.

---

## Dataset
- **Name:** Nashville Housing Dataset  
- **Domain:** Real Estate / Housing Transactions  
- **Source:** Public educational dataset commonly used for SQL data cleaning practice  
- **Note:** Original source link is not available  

---

## Tools & Technologies
- **SQL Server**  
- **T-SQL**

---

## Objectives
- Standardize date formats  
- Handle missing property addresses  
- Split address fields into structured columns (Street, City, State)  
- Normalize categorical values (`SoldAsVacant`)  
- Identify and remove duplicate records  
- Drop unnecessary columns

---

## Data Cleaning Steps

### 1️⃣ Explore Data
```sql
SELECT *
FROM PortfolioProject.dbo.NashvilleHousing;

2️⃣ Standardize Sale Date
ALTER TABLE NashvilleHousing
ADD SaleDateConverted DATE;

UPDATE NashvilleHousing
SET SaleDateConverted = CONVERT(DATE, SaleDate);

3️⃣ Populate Missing Property Addresses

UPDATE a
SET PropertyAddress = ISNULL(a.PropertyAddress, b.PropertyAddress)
FROM NashvilleHousing a
JOIN NashvilleHousing b
  ON a.ParcelID = b.ParcelID
 AND a.[UniqueID ] <> b.[UniqueID ]
WHERE a.PropertyAddress IS NULL;

4️⃣ Split Property Address
SUBSTRING(PropertyAddress, 1, CHARINDEX(',', PropertyAddress) - 1),
SUBSTRING(PropertyAddress, CHARINDEX(',', PropertyAddress) + 1, LEN(PropertyAddress))

5️⃣ Split Owner Address
PARSENAME(REPLACE(OwnerAddress, ',', '.'), 3),
PARSENAME(REPLACE(OwnerAddress, ',', '.'), 2),
PARSENAME(REPLACE(OwnerAddress, ',', '.'), 1)

6️⃣ Normalize SoldAsVacant Values
UPDATE NashvilleHousing
SET SoldAsVacant =
CASE
  WHEN SoldAsVacant = 'Y' THEN 'Yes'
  WHEN SoldAsVacant = 'N' THEN 'No'
  ELSE SoldAsVacant
END;

7️⃣ Remove Duplicate Records
ROW_NUMBER() OVER (
  PARTITION BY ParcelID,
               PropertyAddress,
               SalePrice,
               SaleDate,
               LegalReference
  ORDER BY UniqueID
)

8️⃣ Drop Unused Columns
ALTER TABLE NashvilleHousing
DROP COLUMN OwnerAddress, TaxDistrict, PropertyAddress, SaleDate;
```
---

## Results

- Cleaned and well-structured dataset
- Ready for analysis and visualization
- Suitable for a Data Analyst portfolio

  ---

## Skills Demonstrated

- SQL Data Cleaning
- Joins & CTEs
- Window Functions (ROW_NUMBER())
- String Manipulation (SUBSTRING, PARSENAME)
-  Data Standardization & Normalization

  
  

## Notes

This project is intended for learning and portfolio purposes.

