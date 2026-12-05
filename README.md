# Smart Academic Advisor

## Project Description
An ontology-based system that helps students manage their academic records and determine course eligibility.

## Project Goal
To help students identify which courses they are eligible to enroll in based on their completed courses and academic information.

## Technologies Used
- Protégé
- OWL Ontology
- HermiT Reasoner
- DL Query

## Main Classes
- Student
- Course
- AcademicProgram
- AcademicRecord
- AcademicAdvisor
- Department
- Enrollment
- EligibleStudentForCourse

## Main Object Properties
- hasCompletedCourse
- requiresCourse
- eligibleFor
- enrolledIn
- belongsToProgram
- hasAcademicRecord
- advises

## Reasoning
The HermiT reasoner is used to check ontology consistency and infer student course eligibility.

## Query
Student and eligibleFor value Programming_II

## Sample Data
The ontology includes two sample students: Ahmed and Sara.

## Expected Result
Students who completed the required prerequisite course are inferred to be eligible for the next course.
