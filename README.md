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

demo.launch()
