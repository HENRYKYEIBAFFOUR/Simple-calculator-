# Simple-calculator-
Display numbers and operators 
def student_profile():
    name = input("Enter full name: ")
    age = int(input("Enter age: "))
    gpa = float(input("Enter GPA: "))
    courses_input = input("Enter courses (comma-separated): ")

    courses = [course.strip() for course in courses_input.split(",")]

    student_profile = {
        "name": name,
        "age": age,
        "gpa": gpa,
        "courses": courses,
        "num_courses": len(courses)
    }

    deans_list = student_profile["gpa"] >= 3.5
    status = "Adult" if student_profile["age"] >= 18 else "Minor"

    print("\n===== STUDENT PROFILE =====")
    print(f"Name:        {student_profile['name']}")
    print(f"Age:         {student_profile['age']} ({status})")
    print(f"GPA:         {student_profile['gpa']}")
    print(f"Courses:     {student_profile['courses']}")
    print(f"# Courses:   {student_profile['num_courses']}")
    print(f"Dean's List: {'Yes' if deans_list else 'No'}")
    print("===========================")
