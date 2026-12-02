# MLOPS-
this repo consists of my whole journey towards the mlops career 

# Day 1: Introduction to MLOps

## 1. Learning Objective

The objective of Day 1 is to understand the fundamentals of Data Science, Machine Learning, and MLOps. This day also focuses on developing Python programming logic and learning how Git and GitHub are used to manage project code.

## 2. What is Data Science?

Data Science is the process of collecting, analyzing, and interpreting data to discover useful information and patterns.

**Example:** Analyzing student marks to identify students who need additional support.

## 3. What is Machine Learning?

Machine Learning (ML) is a branch of Artificial Intelligence that enables computers to learn patterns from data and make predictions or decisions without being explicitly programmed for every situation.

**Example:** A model that predicts whether a student will pass or fail based on previous academic performance.

## 4. What is MLOps?

MLOps stands for Machine Learning Operations.

It combines Machine Learning, software engineering, and DevOps practices to automate the development, deployment, monitoring, and maintenance of machine learning models.

MLOps helps ensure that machine learning models work reliably in real-world applications.

**Example:** A trained student-performance prediction model can be deployed as a web application. MLOps helps manage the deployment, monitor its performance, and update the model when necessary.

## 5. Difference Between Data Science, ML, and MLOps

| Concept | Purpose |
|---|---|
| Data Science | Analyze data and discover useful insights |
| Machine Learning | Learn patterns from data and make predictions |
| MLOps | Deploy, monitor, and maintain ML models |

## 6. Machine Learning Workflow

A machine learning project generally follows these steps:

### Step 1: Data Collection
Collect relevant data from sources such as databases, files, or APIs.

Example: Collecting student attendance and marks.

### Step 2: Data Preparation
Clean the data, handle missing values, and prepare it for training.

Example: Removing incorrect attendance records.

### Step 3: Model Training
Use a machine learning algorithm to learn patterns from the prepared data.

Example: Training a model using student attendance and previous marks.

### Step 4: Model Deployment
Make the trained model available for use through an application or API.

Example: Deploying a student performance prediction model using a web API.

### Step 5: Model Monitoring
Monitor the model's performance and check whether its predictions remain reliable.

Example: Checking whether the model continues to predict student performance accurately as new data becomes available.

## 7. Python Practice

### Program 1: Check Positive, Negative, or Zero

```python
number = int(input("Enter a number: "))

if number > 0:
    print("Positive")
elif number < 0:
    print("Negative")
else:
    print("Zero")
```

**Explanation:**
- `input()` accepts a number from the user.
- `int()` converts the input into an integer.
- `if` checks whether the number is greater than zero.
- `elif` checks whether the number is less than zero.
- `else` executes when the number is zero.

### Program 2: Check Exam Eligibility

```python
attendance = int(input("Enter attendance percentage: "))

if attendance >= 75:
    print("Eligible for exam")
else:
    print("Not eligible for exam")
```

**Explanation:**
The program accepts the student's attendance percentage and checks whether it is at least 75.

If the condition is true, the student is eligible. Otherwise, the student is not eligible.

### Program 3: Student Marks Analyzer

```python
marks = int(input("Enter your marks: "))

if marks < 0 or marks > 100:
    print("Invalid marks")
elif marks >= 90:
    print("Excellent")
elif marks >= 60:
    print("Good")
elif marks >= 35:
    print("Pass")
else:
    print("Fail")
```

**Explanation:**
This program uses conditional statements to classify student marks.

The `or` operator checks whether the marks are below 0 or above 100.

The `if`, `elif`, and `else` statements determine the appropriate result.

## 8. Introduction to Git and GitHub

### Git
Git is a version control system used to track changes in files and manage different versions of a project.

### GitHub
GitHub is an online platform used to store, share, and collaborate on Git repositories.

### Important Git Commands

| Command | Description |
|---|---|
| `git init` | Initialize a Git repository |
| `git status` | Check the current repository status |
| `git add .` | Stage changes |
| `git commit -m "message"` | Save a snapshot of changes |
| `git push` | Upload commits to GitHub |

## 9. Key Learnings

- Understood the basics of Data Science, Machine Learning, and MLOps.
- Learned the basic machine learning workflow.
- Practiced Python conditional statements and logical operators.
- Understood how Git tracks changes and GitHub stores repositories.
- Learned how to document and manage daily training work.

## 10. Career Relevance

These concepts provide the foundation for becoming an AI Engineer with Data Science and MLOps skills.

Python is used for programming and model development, while Git and GitHub help manage code. Understanding the ML workflow is essential for learning model deployment, automation, and monitoring.

## Day 1 Status

**Completed:** MLOps fundamentals, Python logic practice, and GitHub introduction.

**Next:** Python functions, problem-solving practice, and SQL fundamentals.
