# Medical Center Management System

A console application written in Java for managing a medical center. It keeps track of doctors, patients, medical exams and appointments, and can calculate the income of the center per patient, exam and exam category.

This was made as a university project for AUEB (Athens University of Economics and Business).

## Features

**Doctors**
- Add a doctor (name, phone, specialty, years of experience)
- Show all doctors, or one doctor with the exams they are in charge of
- Show a doctor's appointments

**Patients**
- Add a patient (name, phone, email)
- Show all patients, or one patient with their appointments

**Exams**
- Add an exam with a lead doctor, a cost and a maximum number of slots per day
- Three categories of exams:
  - Imaging (MRI, CT, X-RAY)
  - Microbiological (Blood, Urine, Swab)
  - Specialized (Cardiology, Neurology, Pulmonology)
- Show all exams (sorted alphabetically) or one exam

**Appointments**
- Add an appointment for a patient and an exam on a date (`DD:MM:YYYY`)
- The date is checked, and the appointment is refused if the exam has no free slots left that day
- Option for fast results, which changes the final cost of the exam
- Show all appointments, show a patient's appointments, delete an appointment

**Statistics**
- Total income per patient
- Total income per exam
- Total income per exam category

**Saving data**
- The data is loaded from `Doctor.txt`, `Patient.txt`, `Exam.txt` and `Appointment.txt` when the program starts
- If a file doesn't exist yet, some default doctors, patients, exams and appointments are loaded instead
- Everything is saved back to the files when you exit with `0` from the main menu, so don't close the program in another way if you want to keep your changes

## How to run

You need Java 8 or newer.

```
javac *.java
java Main
```

Then use the menus by typing the number of the option you want, and `0` to go back or exit.

## Project structure

| File | Description |
| --- | --- |
| `Main.java` | Menus and the main program |
| `Doctor.java` | Doctors |
| `Patient.java` | Patients |
| `Exam.java` | Base class for all exams |
| `ImagingExam.java` | Imaging exams (extends `Exam`) |
| `MicrobiologicalExam.java` | Microbiological exams (extends `Exam`) |
| `SpecializedExam.java` | Specialized exams (extends `Exam`) |
| `Appointment.java` | Appointments |
| `fileManager.java` | Loading and saving the data to the txt files |

## Authors

- Alexios Ismail
- Daniil Kohut
- Michail Koukourempas
