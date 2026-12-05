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
## How to Open the Ontology
1. Download `Smart_Academic_Advisor.owl` from the repository.
2. Open Protégé.
3. Select File → Open.
4. Choose the downloaded OWL file.

## How to Run the Reasoner
1. Open the ontology in Protégé.
2. Select Reasoner → HermiT.
3. Click Start reasoner.
4. Wait until reasoning is completed.
5. Check the inferred relationships.

## How to Reproduce the Results
1. Open the Individuals by class tab.
2. Select the Student class.
3. Run the HermiT reasoner.
4. Open DL Query.
5. Enter the following query:

`Student and eligibleFor value Programming_II`

6. Click Execute.
7. View the students inferred as eligible for Programming_II.

## Test Cases
Test cases are documented in the `test-cases` folder.

## Repository Structure
- `Smart_Academic_Advisor.owl`: Main ontology file.
- `sample-data/`: Sample student and course data.
- `queries/`: Ontology queries.
- `test-cases/`: Test cases and expected results.
- `README.md`: Project documentation.
