Program and output screenshots:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Grading System</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 20px;
            min-height: 100vh;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        h1 {
            color: white;
            text-align: center;
            margin-bottom: 30px;
            font-size: 2.5em;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }
        
        .section {
            background: white;
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }
        
        .section h2 {
            color: #667eea;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 3px solid #667eea;
            font-size: 1.8em;
        }
        
        .student-card {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 15px;
            border-left: 5px solid #667eea;
        }
        
        .student-name {
            font-size: 1.4em;
            font-weight: bold;
            color: #333;
            margin-bottom: 10px;
        }
        
        .student-info {
            color: #666;
            margin-bottom: 15px;
        }
        
        .grade-row {
            display: flex;
            justify-content: space-between;
            padding: 10px;
            background: white;
            margin: 5px 0;
            border-radius: 5px;
            align-items: center;
        }
        
        .course-name {
            font-weight: 600;
            color: #333;
        }
        
        .grade-value {
            font-size: 1.2em;
            font-weight: bold;
            color: #667eea;
        }
        
        .letter-grade {
            padding: 5px 15px;
            border-radius: 20px;
            font-weight: bold;
            color: white;
        }
        
        .letter-grade.A { background: #10b981; }
        .letter-grade.B { background: #3b82f6; }
        .letter-grade.C { background: #f59e0b; }
        .letter-grade.D { background: #ef4444; }
        .letter-grade.F { background: #991b1b; }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }
        
        .stat-box {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
        }
        
        .stat-label {
            font-size: 0.9em;
            opacity: 0.9;
            margin-bottom: 10px;
        }
        
        .stat-value {
            font-size: 2em;
            font-weight: bold;
        }
        
        .course-stats {
            background: #f8fafc;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 15px;
        }
        
        .top-performer {
            display: flex;
            align-items: center;
            padding: 15px;
            background: white;
            border-radius: 8px;
            margin-bottom: 10px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        
        .rank {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 1.2em;
            margin-right: 15px;
        }
        
        .performer-info {
            flex: 1;
        }
        
        .performer-name {
            font-weight: bold;
            font-size: 1.1em;
            color: #333;
        }
        
        .performer-grade {
            color: #667eea;
            font-weight: bold;
            font-size: 1.3em;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎓 Student Grading System Output</h1>
        
        <div class="section">
            <h2>📊 Class Overview</h2>
            <div class="stats-grid">
                <div class="stat-box">
                    <div class="stat-label">Total Students</div>
                    <div class="stat-value" id="totalStudents">3</div>
                </div>
                <div class="stat-box">
                    <div class="stat-label">Total Courses</div>
                    <div class="stat-value" id="totalCourses">3</div>
                </div>
                <div class="stat-box">
                    <div class="stat-label">Class Average</div>
                    <div class="stat-value" id="classAverage">88.67</div>
                </div>
            </div>
        </div>
        
        <div class="section">
            <h2>👨‍🎓 Student Reports</h2>
            <div id="studentReports"></div>
        </div>
        
        <div class="section">
            <h2>📚 Course Statistics</h2>
            <div id="courseStats"></div>
        </div>
        
        <div class="section">
            <h2>🏆 Top Performers</h2>
            <div id="topPerformers"></div>
        </div>
    </div>

    <script>
        // Student Grading System Classes
        class Student {
            constructor(id, name, email) {
                this.id = id;
                this.name = name;
                this.email = email;
                this.grades = {};
            }

            addGrade(courseId, grade) {
                this.grades[courseId] = grade;
            }

            getGrade(courseId) {
                return this.grades[courseId] || null;
            }

            getAverageGrade() {
                const grades = Object.values(this.grades);
                if (grades.length === 0) return 0;
                return grades.reduce((sum, grade) => sum + grade, 0) / grades.length;
            }

            getLetterGrade(courseId) {
                const grade = this.grades[courseId];
                if (!grade) return 'N/A';
                
                if (grade >= 90) return 'A';
                if (grade >= 80) return 'B';
                if (grade >= 70) return 'C';
                if (grade >= 60) return 'D';
                return 'F';
            }

            getOverallLetterGrade() {
                const avg = this.getAverageGrade();
                if (avg >= 90) return 'A';
                if (avg >= 80) return 'B';
                if (avg >= 70) return 'C';
                if (avg >= 60) return 'D';
                return 'F';
            }
        }

        class Course {
            constructor(id, name, credits) {
                this.id = id;
                this.name = name;
                this.credits = credits;
            }
        }

        class GradingSystem {
            constructor() {
                this.students = new Map();
                this.courses = new Map();
            }

            addStudent(id, name, email) {
                const student = new Student(id, name, email);
                this.students.set(id, student);
                return student;
            }

            addCourse(id, name, credits) {
                const course = new Course(id, name, credits);
                this.courses.set(id, course);
                return course;
            }

            assignGrade(studentId, courseId, grade) {
                const student = this.students.get(studentId);
                student.addGrade(courseId, grade);
            }

            getStudentGrades(studentId) {
                const student = this.students.get(studentId);
                const grades = [];
                for (const [courseId, grade] of Object.entries(student.grades)) {
                    const course = this.courses.get(courseId);
                    grades.push({
                        courseId,
                        courseName: course.name,
                        grade,
                        letterGrade: student.getLetterGrade(courseId)
                    });
                }
                return grades;
            }

            getCourseStatistics(courseId) {
                const course = this.courses.get(courseId);
                const grades = [];
                for (const student of this.students.values()) {
                    const grade = student.getGrade(courseId);
                    if (grade !== null) grades.push(grade);
                }

                return {
                    courseId,
                    courseName: course.name,
                    studentCount: grades.length,
                    average: grades.reduce((sum, g) => sum + g, 0) / grades.length,
                    highest: Math.max(...grades),
                    lowest: Math.min(...grades)
                };
            }

            getStudentReport(studentId) {
                const student = this.students.get(studentId);
                return {
                    id: student.id,
                    name: student.name,
                    email: student.email,
                    grades: this.getStudentGrades(studentId),
                    averageGrade: student.getAverageGrade().toFixed(2),
                    overallLetterGrade: student.getOverallLetterGrade()
                };
            }

            getTopPerformers(limit = 5) {
                return Array.from(this.students.values())
                    .map(s => ({
                        id: s.id,
                        name: s.name,
                        average: s.getAverageGrade(),
                        letterGrade: s.getOverallLetterGrade()
                    }))
                    .sort((a, b) => b.average - a.average)
                    .slice(0, limit);
            }

            getAllCourses() {
                return Array.from(this.courses.values());
            }

            getAllStudents() {
                return Array.from(this.students.values());
            }
        }

        // Initialize System
        const system = new GradingSystem();

        // Add courses
        system.addCourse('CS101', 'Introduction to Programming', 3);
        system.addCourse('MATH201', 'Calculus I', 4);
        system.addCourse('ENG101', 'English Composition', 3);

        // Add students
        system.addStudent('S001', 'Alice Johnson', 'alice@example.com');
        system.addStudent('S002', 'Bob Smith', 'bob@example.com');
        system.addStudent('S003', 'Charlie Davis', 'charlie@example.com');

        // Assign grades
        system.assignGrade('S001', 'CS101', 95);
        system.assignGrade('S001', 'MATH201', 88);
        system.assignGrade('S001', 'ENG101', 92);

        system.assignGrade('S002', 'CS101', 78);
        system.assignGrade('S002', 'MATH201', 85);
        system.assignGrade('S002', 'ENG101', 80);

        system.assignGrade('S003', 'CS101', 92);
        system.assignGrade('S003', 'MATH201', 90);
        system.assignGrade('S003', 'ENG101', 88);

        // Render Student Reports
        const studentReportsDiv = document.getElementById('studentReports');
        system.getAllStudents().forEach(student => {
            const report = system.getStudentReport(student.id);
            const card = document.createElement('div');
            card.className = 'student-card';
            card.innerHTML = `
                <div class="student-name">${report.name}</div>
                <div class="student-info">📧 ${report.email} | ID: ${report.id}</div>
                <div style="margin-bottom: 10px;">
                    <strong>Average:</strong> ${report.averageGrade} 
                    <span class="letter-grade ${report.overallLetterGrade}">${report.overallLetterGrade}</span>
                </div>
                ${report.grades.map(g => `
                    <div class="grade-row">
                        <span class="course-name">${g.courseName}</span>
                        <div>
                            <span class="grade-value">${g.grade}</span>
                            <span class="letter-grade ${g.letterGrade}">${g.letterGrade}</span>
                        </div>
                    </div>
                `).join('')}
            `;
            studentReportsDiv.appendChild(card);
        });

        // Render Course Statistics
        const courseStatsDiv = document.getElementById('courseStats');
        system.getAllCourses().forEach(course => {
            const stats = system.getCourseStatistics(course.id);
            const statBox = document.createElement('div');
            statBox.className = 'course-stats';
            statBox.innerHTML = `
                <h3 style="color: #667eea; margin-bottom: 10px;">${stats.courseName}</h3>
                <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px;">
                    <div><strong>Students:</strong> ${stats.studentCount}</div>
                    <div><strong>Average:</strong> ${stats.average.toFixed(2)}</div>
                    <div><strong>Highest:</strong> ${stats.highest}</div>
                    <div><strong>Lowest:</strong> ${stats.lowest}</div>
                </div>
            `;
            courseStatsDiv.appendChild(statBox);
        });

        // Render Top Performers
        const topPerformersDiv = document.getElementById('topPerformers');
        const topPerformers = system.getTopPerformers(3);
        topPerformers.forEach((performer, index) => {
            const performerDiv = document.createElement('div');
            performerDiv.className = 'top-performer';
            performerDiv.innerHTML = `
                <div class="rank">${index + 1}</div>
                <div class="performer-info">
                    <div class="performer-name">${performer.name}</div>
                    <div>ID: ${performer.id}</div>
                </div>
                <div>
                    <div class="performer-grade">${performer.average.toFixed(2)}</div>
                    <span class="letter-grade ${performer.letterGrade}">${performer.letterGrade}</span>
                </div>
            `;
            topPerformersDiv.appendChild(performerDiv);
        });

        // Update class average
        const students = system.getAllStudents();
        const classAvg = students.reduce((sum, s) => sum + s.getAverageGrade(), 0) / students.length;
        document.getElementById('classAverage').textContent = classAvg.toFixed(2);
    </script>
</body>
</html>
