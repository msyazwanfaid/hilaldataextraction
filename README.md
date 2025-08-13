Web-Based Moon Sighting Data Extraction (ICOP)
This repository contains a Jupyter Notebook for extracting and processing moon sighting observation data from the International Crescent Observation Project (ICOP) website. The script automates the process of downloading, parsing, and organizing data into a structured format suitable for analysis.

📋 Features
Web scraping of ICOP observation pages using requests and BeautifulSoup.

Data cleaning to remove HTML tags, extra whitespace, and line breaks.

Observation parsing into specific categories:

Naked eye sightings

Binocular sightings

Telescope sightings

CCD camera sightings

Environmental condition extraction:

Cloud condition

Atmospheric condition

Witness information extraction from ICOP reports.

🛠️ Requirements
Install the following Python packages before running the notebook:

bash
Copy
Edit
pip install requests beautifulsoup4 pandas numpy googletrans==4.0.0-rc1 nltk
🚀 How to Use
Open the notebook

bash
Copy
Edit
jupyter notebook "Chapter 3.1 Method Web-Based Moon Sighting Data Extraction (ICOP).ipynb"
Import required libraries
The first cell loads:

python
Copy
Edit
from bs4 import BeautifulSoup
import requests
import pandas as pd
import numpy as np
from googletrans import Translator
import nltk
Download data from ICOP

The script sends a GET request to the ICOP URL with browser-like headers.

Example URL in the notebook:

python
Copy
Edit
page = requests.get(
    "https://astronomycenter.net/icop/muh46.html?l=en",
    headers=headers,
    verify=False
)
Extract observation table

Finds all <div class="observ"> entries containing observation records.

Stores them into a pandas DataFrame.

Split raw observation text

Separates the observation number from the detailed text.

Detect sighting types

Uses regex to find “the crescent … was seen …” phrases.

Creates flags for:

NE = Naked Eye

B = Binocular

T = Telescope

CCD = CCD Camera

Flags are "V" if visible and "I" if invisible.

Extract witness names

Parses ICOP member name and affiliation.

Extract environmental conditions

Sky condition: from "the sky was …"

Atmospheric condition: from "the atmospheric … was …"

Final structured DataFrame

Columns include:

Observation Number

Raw Text

NE / B / T / CCD visibility

Witness name

Cloud condition

Atmospheric condition

📄 Example Output
Number	Raw_Text	NE	B	T	CCD	Witness	Cloud Condition	Atmospheric Condition
1	…	V	I	I	I	Name	Clear	Calm
2	…	I	V	V	I	Name	Partly Cloudy	Hazy

⚠️ Notes
The ICOP page structure may change over time, so you may need to adjust the HTML selectors.

Disable SSL verification (verify=False) is used here because of certificate issues; for production, you should handle this more securely.

Large datasets may require adding delays or caching to avoid excessive requests to ICOP servers.
