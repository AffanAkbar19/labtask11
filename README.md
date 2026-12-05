<<<<<<< HEAD
# Storage Estimator - Main Version

## Purpose

The **Storage & Upload Time Estimator** (`storage_estimator.py`) is a Python command-line utility that calculates the total storage space required for a collection of files and estimates the ideal time needed to upload them over a given network connection. 
=======
\# Storage Estimator - Feature VersionThe **Storage \& Upload Time Estimator** (`storage\_estimator.py`) is a Python command-line utility that calculates the total storage space required for a collection of files and estimates the ideal time needed to upload them over a given network connection.
>>>>>>> feature/title-change

Based on the user's name, number of files, average file size (in megabytes), and upload speed (in megabits per second), the program computes and displays:

* Total storage size in megabytes (MB)
* Approximate total storage size in gigabytes (GB)
* Ideal upload/transfer time in seconds and minutes

## How to Run the Program

### Prerequisites

* **Python 3.x** installed on your system (no external libraries or dependencies are required).

### Execution Steps

1. **Open your terminal or command prompt** and navigate to the folder containing `storage\_estimator.py`:

```bash
   cd path/to/your/project-folder
   ```

2. **Run the script** using Python:

```bash
   python storage\_estimator.py
   ```

   *(On macOS or Linux, you may need to use `python3 storage\_estimator.py`.)*

3. **Enter the requested values** when prompted by the program.

## Example Input / Output

### Example Run

**Input:**

```text
Enter your name: Ali
Enter number of files: 128
Enter average file size in MB: 12
Enter upload speed in Mbps: 32
```

**Output:**

```text
Student: Ali
Total storage (MB): 1536.0
Approx. total storage (GB): 1.5
Ideal transfer time (seconds): 384.0
Ideal transfer time (minutes): 6.4
program ended
```

## Author / Group Information

* **Course / Subject:** \[Course Name \& Code]
* **Instructor:** \[Instructor Name]
* **Date:** \[Submission Date]

|Name|Roll Number / Student ID|Role / Contribution|Contact / GitHub|
|-|-|-|-|
|\[Member 1 Name]|\[ID-001]|\[e.g., Script Development \& Testing]|\[@username / email]|
|\[Member 2 Name]|\[ID-002]|\[e.g., Documentation \& Verification]|\[@username / email]|



