# 🌦️ Weather Data Analysis System

A Python console application that analyzes historical weather data stored in CSV/TXT files. The program reads weather records, performs statistical analysis, and displays yearly and monthly weather insights.

---

## 📖 Overview

This project processes weather datasets to extract meaningful information such as yearly temperature extremes and day wisse weather statistics.

It demonstrates file handling, data processing, exception handling, and Python programming fundamentals.

---

## ✨ Features

- 📂 Reads weather data from text/CSV files
- 🌡️ Finds the highest temperature of a selected year
- ❄️ Finds the lowest temperature of a selected year
- 📅 Displays the dates of highest and lowest temperatures
- 📊 Calculates daily average:
  - Maximum Temperature
  - Minimum Temperature
  - Humidity
- 📈 Displays console-based temperature charts
- ⚠️ Handles missing or invalid data gracefully

---

## 🛠 Technologies Used

- Python 3
- Python Standard Library
  - os
  - csv
  - datetime

No external libraries are required.

---

## 📂 Project Structure

```
Weather-Data-Analysis-System/
│
├── Weather_Analysis.py
├── Dubai_weather/
│   ├── Dubai_weather_2004_Jan.txt
│   ├── Dubai_weather_2004_Feb.txt
│   ├── ...
│   └── Dubai_weather_2016_Sep.txt
│
├── README.md
└── screenshots/
└── .gitignore

```

---

## ▶️ How to Run

### Clone the repository

```bash
git clone https://github.com/your-username/Weather-Data-Analysis-System.git
```

### Move into the project folder

```bash
cd Weather-Data-Analysis-System
```

### Run the program

```bash
python Weather_Analysis.py
```

---

## 💻 Sample Output

```
------------ YEARLY DATA ------------

Highest Temperature : 46°C on July 18

Lowest Temperature  : 8°C on January 14

-------------------------------------
```

```
------------ DAY WISE DATA ------------

Highest Average Temperature : 36°C

Lowest Average Temperature  : 24°C

Average Humidity            : 62%

--------------------------------------
```

---

## 📚 Concepts Used

- File Handling
- CSV Processing
- Functions
- Loops
- Conditional Statements
- Exception Handling
- Date & Time Module
- Dictionaries
- Lists
- Data Analysis

---

## 🎯 Learning Outcomes

Through this project I learned:

- Reading structured datasets
- Weather data analysis
- Python file handling
- Working with CSV files
- Exception handling
- Writing modular Python programs
- Processing real-world datasets

---

## 📸 Screenshots

![Yearly Data](screenshots/Console_Chart.png)

![Monthly Data](screenshots/Day_Year.png)


---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

Feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is developed for educational purposes.

---

## 👩‍💻 Author

**Areeba Tahir**

BS Information Technology Student

### Interests

- Python Development
- Artificial Intelligence
- Cyber Security
- Data Analysis
- Web Development
