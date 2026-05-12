# Digital Clock (Python GUI)

## Description

This project is a simple digital clock application built using Python and Tkinter. It displays the current time in hours, minutes, and seconds, updating every second in real-time.

The clock runs in a graphical user interface (GUI) window and continuously refreshes to show the current system time.

## Features

* Real-time digital clock display
* Updates every second automatically
* Simple and clean GUI using Tkinter
* Uses system time for accuracy

## Technologies Used

* **Python**
* **tkinter** (for GUI development)
* **time** module (for retrieving and formatting current time)

## Requirements

* Python installed on your system
* tkinter (comes pre-installed with most Python distributions)
* time (built-in Python module)

## How to Run the Program

1. Save the code in a Python file (e.g., `clock.py`).
2. Open your terminal or IDE.
3. Run the program:

   ```
   python clock.py
   ```
4. A window will appear displaying the current time.

## Example Output

* Displays time in the format:

  ```
  10:45:23 PM
  ```

## Notes

* The clock updates every 1000 milliseconds (1 second) using the `after()` method.
* The format `%I:%M:%S %p` is used to display time in 12-hour format with AM/PM.
* This project is ideal for beginners learning GUI development and real-time updates in Python.
