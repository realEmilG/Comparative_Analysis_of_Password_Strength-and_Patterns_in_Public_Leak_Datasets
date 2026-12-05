# Comparative Analysis of Password Strength and Patterns in Public Leak Datasets

## Description
This project analyzes and compares two public password leak datasets (RockYou and Top 10 Million Passwords) to study password length distribution, common patterns, and overall strength characteristics.

## Data
### Dataset 1: RockYou
- Source: Classic RockYou password leak (2009)
- File: `rockyou.txt`
- Approximate size: 14.3 million passwords
- Obtained from: Weakpass / SecLists

### Dataset 2: Top 10 Million Passwords
- Source: xato-net 10 million password list (top 1 million used in this project)
- File: `xato-net-10-million-passwords-1000000.txt`
- Obtained from: SecLists (GitHub)

Both datasets are stored in Google Drive:  
[Download the datasets](https://drive.google.com/drive/folders/1UX19JH_A6Cuy4ThPJvfej-5diKJnoLkR?usp=share_link)
### How to get the data
1. Open the link above.
2. Download the two `.txt` files:
   - `rockyou.txt`
   - `xato-net-10-million-passwords-1000000.txt`
3. Place them in the root folder of the project.

The datasets are also tracked with DVC (see the `.dvc` files).

## Requirements
- Python 3.8+
- pandas
- matplotlib
- seaborn

## Project Structure
- `Comparative_Analysis_of_Password_Strength_and_Patterns_in_Public_Leak_Datasets.ipynb` — main notebook
- `*.dvc` — DVC pointer files for the datasets
