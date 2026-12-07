# Week 7 Assignment: My Notes & The Report Builder

- `my_notes.py`: Writes three notes, appends a fourth note, reads the notes, and counts the lines.
- `my_notes.txt`: Stores the four notes created by the notes program.
- `report_builder.py`: Reads learner records from the CSV, handles a missing CSV file, calculates pass and fail counts and the average score, and writes a report.
- `hubs.csv`: Contains the learner names, hubs, and scores used by the report builder.
- `report.txt`: Contains the generated learner report.

## Append mode ("a") versus write mode ("w")

If the notes program used "w" instead of "a" for the fourth note, opening the file would erase its existing contents before writing. The first three notes would be lost, and the file would contain only the fourth note.

## Run the programs

Run these commands in the repository folder:

```bash
python my_notes.py
python report_builder.py
```

The notes program should print four notes and `Total lines: 4`. The report builder should create `report.txt` with 5 learners, 3 passed, 2 failed, and an average score of 63.2.

## Screenshots

Capture a screenshot of the `my_notes.py` output and a screenshot showing the correct contents of `report.txt` for assignment submission.
