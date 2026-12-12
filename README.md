Readme:
Project Title:
Submission Queue Manager 
Algorithm Using Merge Sort Visualization

Chosen Problem:
This application manages a queue of student assignment submissions. Each submission contains a student ID, submission timestamp, and file name. Whenever a new submission is added, the queue is automatically reordered using Merge Sort so that submissions remain sorted by submission time.

Algorithm Name: Merge Sort

I chose Merge Sort because it is an efficient divide-and-conquer sorting algorithm that performs well when sorting records based on timestamps.

Merge Sort repeatedly splits a list into smaller sublists, sorts those sublists, and then merges them back together in ascending order.

Why It Fits This Problem?

Efficient for sorting growing datasets.
Stable sorting algorithm, preserving the order of records with identical timestamps.
Easy to visualize due to its splitting and merging steps.
Works well for educational demonstrations of sorting techniques.
Maintains an organized submission queue whenever new records are added.

Problem Breakdown & Computational Thinking

The goal of this project is to manage a queue of student assignment submissions and keep the queue sorted according to the time each assignment was submitted. Whenever a new submission is added, the application must reorder the queue so that the earliest submission appears first and the latest submission appears last.
To solve this problem, I used the computational thinking process: decomposition, pattern recognition, abstraction, and algorithm design.
1. Decomposition
Decomposition means breaking a large problem into smaller, manageable parts.
Instead of trying to build the entire application at once, I divided the project into several smaller tasks:
Task 1: Create Submission Records
Each submission must contain three pieces of information:
Student ID
Submission timestamp
File name
For example:
(Student001, 2026-10-15 18:30:45, assignment1.pdf)
Task 2: Store Submissions
The application needs a place to store all submissions as they are added.
A Python list is used to store the records:
submissions = []
Whenever a new submission is generated, it is appended to this list.
Task 3: Sort the Queue
After a new submission is added, the list may no longer be in chronological order.
The application must:
Compare submission times.
Rearrange the records.
Produce a correctly ordered queue.
Merge Sort is used to perform this task.
Task 4: Record Sorting Steps
Because this project focuses on visualization, the application must not only sort the data but also record the steps performed by Merge Sort.
Examples include:
Splitting the list
Comparing elements
Merging smaller lists
These steps are stored and displayed to the user.
Task 5: Display Results
The application must present:
The original queue
Merge Sort actions
The final sorted queue
This allows the user to follow the entire process visually.
2. Pattern Recognition
Pattern recognition means identifying actions that repeat throughout the problem.
When analyzing Merge Sort, several repeating patterns appear.
Repeated Splitting
The algorithm repeatedly divides a list into two smaller halves.
For example:
[5, 3, 8, 1]
becomes
[5, 3]
[8, 1]
and then
[5] [3] [8] [1]
This pattern continues until only single-element lists remain.

Repeated Comparisons
When merging lists back together, the algorithm repeatedly compares timestamps.
For example:
18:02:00
18:05:00
The earlier timestamp is placed into the sorted result first.
This comparison process happens many times throughout the algorithm.

Repeated Merging
After comparisons are completed, the algorithm repeatedly combines sorted sublists into larger sorted lists.
For example:
[1]
[3]
becomes
[1,3]
This process continues until the entire queue is sorted.
Recognizing these repeating actions helps simplify the implementation of the algorithm.

3. Abstraction
Abstraction means focusing only on the important information and ignoring unnecessary details.
In a real submission system, there could be many additional pieces of information:
Student name
Course section
Email address
Assignment description
File size
However, these details do not affect the sorting process.
The only information needed for Merge Sort is:
Student ID
Submission time
File name
The algorithm only uses the submission time when comparing records.

Information Shown to the User
The visualization displays:
Submission records
Queue order
Merge Sort splitting
Merge Sort merging
Final sorted result

Information Hidden From the User
The following details are not displayed:
Recursive function calls
Python memory usage
Internal variables
Low-level implementation details
These details are unnecessary for understanding how the algorithm works and would make the visualization more difficult to follow.

4. Algorithm Design
Algorithm design explains how information flows through the application from input to output.
Input Stage
The user clicks the "Add Submission" button.
A new submission is generated containing:
Student ID
Timestamp
File Name
The record is added to the submissions list.

Processing Stage
After the new submission is added:
Merge Sort is executed.
The list is recursively divided into smaller sublists.
Timestamps are compared.
Smaller sorted lists are merged.
Every major sorting step is recorded.

Output Stage
The application displays:
Current submission queue
Merge Sort visualization
Final sorted queue
The user can clearly observe how the algorithm transforms an unordered list into a correctly ordered queue.
+--------------------+
|       Start        |
+--------------------+
          |
          v
+--------------------+
| Add Submission     |
+--------------------+
          |
          v
+--------------------+
| Store Submission   |
+--------------------+
          |
          v
+--------------------+
| Execute Merge Sort |
+--------------------+
          |
          v
+--------------------+
| Record Steps       |
+--------------------+
          |
          v
+--------------------+
| Show Visualization |
+--------------------+
          |
          v
+--------------------+
| Display Final      |
| Sorted Queue       |
+--------------------+
          |
          v
+--------------------+
|        End         |
+--------------------+

## How to Run

### 1. Download the Project

Download the ZIP file from GitHub and extract it.

### 2. Open a Terminal

Open Command Prompt, PowerShell, or Terminal and navigate to the project folder.

Example:

```bash
cd SubmissionQueueManager
```

### 3. Run the Program

```bash
python main.py
```

### 4. Use the Menu

Choose one of the following options:

```text
1. Add Submission
2. View Queue
3. Exit
```

### Example

```text
Enter Student ID: S001
Enter Submission Time (HHMMSS): 093000
Enter File Name: report.pdf
```

The program will automatically sort submissions by submission time using Merge Sort.

## Requirements

- Python 3.x installed

No additional libraries are required.

## User Guide

### Add Submission
Enter:
- Student ID
- Submission Time (HHMMSS)
- File Name

### View Queue
Displays all submissions sorted from earliest to latest submission time.

### Exit
Closes the program.

# Project-1
pip install gradio
import gradio as gr

# Store all submissions
submissions = []


# -----------------------------------
# Merge Function
# -----------------------------------
def merge(left, right, steps):

    merged = []

    i = 0
    j = 0

    while i < len(left) and j < len(right):

        # Compare submission times
        if left[i][1] <= right[j][1]:
            merged.append(left[i])
            i += 1

        else:
            merged.append(right[j])
            j += 1

    while i < len(left):
        merged.append(left[i])
        i += 1

    while j < len(right):
        merged.append(right[j])
        j += 1

    step_text = "MERGE: "

    for item in merged:
        step_text += item[0] + " "

    steps.append(step_text)

    return merged


# -----------------------------------
# Merge Sort
# -----------------------------------
def merge_sort(data, steps):

    if len(data) <= 1:
        return data

    middle = len(data) // 2

    left_half = data[:middle]
    right_half = data[middle:]

    split_text = "SPLIT\n"

    split_text += "Left: "
    for item in left_half:
        split_text += item[0] + " "

    split_text += "\nRight: "
    for item in right_half:
        split_text += item[0] + " "

    steps.append(split_text)

    left_half = merge_sort(left_half, steps)
    right_half = merge_sort(right_half, steps)

    return merge(left_half, right_half, steps)


# -----------------------------------
# Display Queue
# -----------------------------------
def display_queue():

    if len(submissions) == 0:
        return "No submissions."

    output = ""

    for submission in submissions:

        output += (
            "Student ID: "
            + submission[0]
            + " | Time: "
            + str(submission[1])
            + " | File: "
            + submission[2]
            + "\n"
        )

    return output


# -----------------------------------
# Add Submission
# -----------------------------------
def add_submission(student_id, submission_time, file_name):

    # Input validation

    if student_id.strip() == "":
        return (
            "Error: Student ID cannot be empty.",
            ""
        )

    if file_name.strip() == "":
        return (
            "Error: File name cannot be empty.",
            ""
        )

    if submission_time.strip() == "":
        return (
            "Error: Submission time cannot be empty.",
            ""
        )

    if not submission_time.isdigit():
        return (
            "Error: Submission time must contain only numbers.",
            ""
        )

    # Store submission
    submission = [
        student_id,
        int(submission_time),
        file_name
    ]

    submissions.append(submission)

    # Execute Merge Sort
    steps = []

    sorted_submissions = merge_sort(submissions, steps)

    submissions.clear()

    for item in sorted_submissions:
        submissions.append(item)

    # Record and show steps
    step_text = ""

    for step in steps:
        step_text += step + "\n\n"

    # Display final queue
    queue_text = display_queue()

    return queue_text, step_text


# -----------------------------------
# Clear Queue
# -----------------------------------
def clear_queue():

    submissions.clear()

    return (
        "No submissions.",
        "Queue cleared."
    )


# -----------------------------------
# Gradio Interface
# -----------------------------------
with gr.Blocks() as demo:

    gr.Markdown("# Submission Queue Manager Using Merge Sort")

    gr.Markdown(
        """
Enter a Student ID, File Name, and Submission Time.

The program will:
1. Add the submission.
2. Run Merge Sort.
3. Show the sorting steps.
4. Display the final sorted queue.
"""
    )

    student_input = gr.Textbox(
        label="Student ID"
    )

    time_input = gr.Textbox(
        label="Submission Time (HHMMSS)"
    )

    file_input = gr.Textbox(
        label="File Name"
    )

    add_button = gr.Button(
        "Add Submission"
    )

    clear_button = gr.Button(
        "Clear Queue"
    )

    queue_output = gr.Textbox(
        bmission Queue",
        lines=10
    )

    steps_output = gr.Textbox(
        label="Merge Sort Steps",
        lines=15
    )

    add_button.click(
        fn=add_submission,
        inputs=[
            student_input,
            time_input,
            file_input
        ],
        outputs=[
            queue_output,
            steps_output
        ]
    )

    clear_button.click(
        fn=clear_queue,
        outputs=[
            queue_output,
            steps_output
        ]
    )

  ** Demo:**
  
   <img width="770" height="312" alt="Screenshot 2026-12-11 191415" src="https://github.com/user-attachments/assets/223cbd98-d8f4-4b10-96b9-43c1a9b2bdf2" />
   <img width="758" height="430" alt="Screenshot 2026-12-11 191426" src="https://github.com/user-attachments/assets/9cd40106-0ed4-4eec-b44b-a0c171082333" />
   <img width="444" height="440" alt="Screenshot 2026-12-11 191435" src="https://github.com/user-attachments/assets/7c536e33-bbc1-492d-be71-3ce618e40400" />
   
# -----------------------------------
# Code that worked without Gradio 
# -----------------------------------


# Store submissions
submissions = []


# -----------------------------
# Merge Function
# -----------------------------
def merge(left, right):
    merged = []

    i = 0
    j = 0

    while i < len(left) and j < len(right):
        if left[i][1] <= right[j][1]:
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1

    while i < len(left):
        merged.append(left[i])
        i += 1

    while j < len(right):
        merged.append(right[j])
        j += 1

    return merged


# -----------------------------
# Merge Sort
# -----------------------------
def merge_sort(data):
    if len(data) <= 1:
        return data

    middle = len(data) // 2

    left = merge_sort(data[:middle])
    right = merge_sort(data[middle:])

    return merge(left, right)


# -----------------------------
# Display Queue
# -----------------------------
def display_queue():
    if len(submissions) == 0:
        print("\nNo submissions.")
        return

    print("\nOrdered Submission Queue")
    print("-" * 50)

    for student in submissions:
        print(
            f"Student ID: {student[0]} | "
            f"Time: {student[1]} | "
            f"File: {student[2]}"
        )


# -----------------------------
# Add Submission
# -----------------------------
def add_submission():
    student_id = input("Enter Student ID: ")
    submission_time = input("Enter Submission Time (HHMMSS): ")
    file_name = input("Enter File Name: ")

    if not submission_time.isdigit():
        print("Invalid time. Numbers only.")
        return

    submissions.append([
        student_id,
        int(submission_time),
        file_name
    ])

    sorted_list = merge_sort(submissions.copy())

    submissions.clear()
    submissions.extend(sorted_list)

    print("\nSubmission added successfully!")


# -----------------------------
# Main Menu
# -----------------------------
while True:
    print("\n=== Submission Queue Manager ===")
    print("1. Add Submission")
    print("2. View Queue")
    print("3. Exit")

    choice = input("Enter choice: ")

    if choice == "1":
        add_submission()

    elif choice == "2":
        display_queue()

    elif choice == "3":
        print("Program exited.")
        break

    else:
        print("Invalid choice.")
   

   ## Author & Acknowledgment**
   Lian Zhou, Gemini, Copilot 



