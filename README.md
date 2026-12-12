Readme:
Project Title:
Submission Queue Manager Using Merge Sort Visualization

Chosen Problem:
This application manages a queue of student assignment submissions. Each submission contains a student ID, submission timestamp, and file name. Whenever a new submission is added, the queue is automatically reordered using Merge Sort so that submissions remain sorted by submission time.

Algorithm Name: Merge Sort

I chose Merge Sort because it is an efficient divide-and-conquer sorting algorithm that performs well when sorting records based on timestamps.

Merge Sort repeatedly splits a list into smaller sublists, sorts those sublists, and then merges them back together in ascending order.

Why It Fits This Problem
Efficient for sorting growing datasets.
Stable sorting algorithm, preserving the order of records with identical timestamps.
Easy to visualize due to its splitting and merging steps.
Works well for educational demonstrations of sorting techniques.
Maintains an organized submission queue whenever new records are added.

Problem Breakdown & Computational Thinking

The goal of this project is to manage a queue of student assignment submissions and automatically maintain chronological order whenever a new submission is added.

To solve this problem, the four pillars of computational thinking were applied.

Flowchart
+--------------------+
|      Start         |
+--------------------+
          |
          v
+--------------------+
|  Add Submission    |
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
|   Record Steps     |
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
|   Sorted Queue     |
+--------------------+
          |
          v
+--------------------+
|       End          |
+--------------------+
The Four Pillars of Computational Thinking
1. Decomposition

Break the problem into smaller tasks:

Create submission records.
Store submissions in a queue.
Sort the queue using Merge Sort.
Record Merge Sort operations.
Display sorting visualization and final output.

2. Pattern Recognition

Identify repeating actions during sorting:

Repeated splitting of the submission list.
Repeated timestamp comparisons.
Repeated merging of sorted sublists.
Continuous reordering after new submissions are added.

3. Abstraction

Focus only on information necessary for sorting:

Important Data

Student ID
Submission Timestamp
File Name

Ignored Data

Student Name
Course Section
Email Address
Assignment Description
File Size

Only the timestamp is used by Merge Sort to determine order.

4. Algorithm Design
Input Stage

User clicks Add Submission.

The system generates a new record containing:

Student ID
Timestamp
File Name
Processing Stage

The application:

Stores the submission.
Runs Merge Sort.
Splits the list recursively.
Compares timestamps.
Merges sorted sublists.
Records sorting steps.
Output Stage

The user sees:

Original queue
Merge Sort visualization
Sorting process
Final sorted queue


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

   ## Author & Acknowledgment**
   Lian Zhou, Gemini, Copilot 



