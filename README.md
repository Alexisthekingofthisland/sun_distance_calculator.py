import math
from datetime import datetime
import tkinter as tk
from tkinter import simpledialog, messagebox

# Astronomical Constants
SEMI_MAJOR_AXIS = 149597870.7    # km
EARTH_RADIUS = 6371.0            # km
ECCENTRICITY = 0.0167086
OBLIQUITY = 0.4092797            # rad
ORBIT_PERIOD = 8766.144          # hours
TROPICAL_YEAR = 8765.8128        # hours
PERIHELION = 336.0               # hours from Jan 1
EQUINOX = 1908.0                 # hours from Jan 1 (Mar 20 12:00)

def calculate_sun_distance(lat, lon, year, month, day, hour, minute=0):
    try:
        current_time = datetime(year, month, day, hour, minute)
    except:
        return None, None, None, None, "Invalid time format"

    year_start = datetime(year, 1, 1)
    total_hours = (current_time - year_start).total_seconds() / 3600.0

    # Solar declination δ(t)
    delta = OBLIQUITY * math.sin(2 * math.pi / TROPICAL_YEAR * (total_hours - EQUINOX))

    # Hour angle τ(t, longitude)
    tau = math.pi / 12 * (total_hours - (12 + lon / 15))

    # Sun‑Earth center distance r(t)
    mean_anomaly = 2 * math.pi / ORBIT_PERIOD * (total_hours - PERIHELION)
    r = SEMI_MAJOR_AXIS * (1 - ECCENTRICITY * math.cos(mean_anomaly))

    # Final surface‑to‑sun distance D
    lat_rad = math.radians(lat)
    proj = EARTH_RADIUS * math.cos(lat_rad - delta)
    D = math.sqrt(r**2 + proj**2 - 2 * r * proj * math.cos(tau))

    return D, r, delta, tau, "Success"

def safe_input(prompt, convert_type):
    root = tk.Tk()
    root.withdraw()
    while True:
        res = simpledialog.askstring("Input", prompt)
        if res is None or res.strip() == "":
            messagebox.showwarning("Warning", "Input cannot be empty!")
            continue
        try:
            return convert_type(res.strip())
        except ValueError:
            messagebox.showerror("Error", "Invalid number format!")

if __name__ == "__main__":
    lat = safe_input("Enter Latitude (°): ", float)
    lon = safe_input("Enter Longitude (°): ", float)
    year = safe_input("Enter Year: ", int)
    month = safe_input("Enter Month: ", int)
    day = safe_input("Enter Day: ", int)
    hour = safe_input("Enter Hour (24‑hour): ", int)
    minute = safe_input("Enter Minute: ", int)

    D, r, delta, tau, status = calculate_sun_distance(lat, lon, year, month, day, hour, minute)

    if status == "Success":
        result = f"""
Calculation Complete!
Location: Lat {lat:.2f}°, Lon {lon:.2f}°
Time: {year}-{month:02d}-{day:02d} {hour:02d}:{minute:02d}

Solar Declination δ = {math.degrees(delta):.2f} °
Hour Angle τ = {math.degrees(tau):.2f} °
Sun‑Earth Center Distance r = {r:.2f} km
Surface‑to‑Sun Distance D = {D:.2f} km
        """
        messagebox.showinfo("Result", result)
    else:
        messagebox.showerror("Error", "Time input error!")
