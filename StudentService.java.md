**StudentService.java **  
import java.util.ArrayList;  
public class StudentService {  
    private ArrayList<Student> students = new ArrayList<>();  
  
    public void addStudent(int id, String name, String dept, double marks) {  
        students.add(new Student(id, name, dept, marks));  
        System.out.println("Student Added Successfully");  
    }  
  
    public Student findStudent(int id) {  
        for (Student s : students) {  
            if (s.getId() == id) {  
                return s;  
            }  
        }  
        return null;  
    }  
  
    public void displayAllStudents() {  
        if (students.isEmpty()) {  
            System.out.println("No Students Found");  
            return;  
        }  
        for (Student s : students) {  
            System.out.println(  
                "ID: " + s.getId() +  
                ", Name: " + s.getName() +  
                ", Dept: " + s.getDepartment() +  
                ", Marks: " + s.getMarks()  
            );  
        }  
    }  
}  
