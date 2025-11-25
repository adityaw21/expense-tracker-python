#include <iostream>
using namespace std;

class Student {
public:
    string name;
    int roll;
    float marks;

    void input() {
        cout << "Enter Name: ";
        cin >> name;
        cout << "Enter Roll Number: ";
        cin >> roll;
        cout << "Enter Marks: ";
        cin >> marks;
    }

    void display() {
        cout << "Name: " << name << ", Roll: " << roll << ", Marks: " << marks << endl;
    }
};

int main() {
    Student s[100];
    int n = 0, choice, roll_no;

    while (true) {
        cout << "\n1. Add Student\n2. Display All\n3. Search Student\n4. Exit\nEnter choice: ";
        cin >> choice;

        if (choice == 1) {
            s[n].input();
            n++;
        }
        else if (choice == 2) {
            for (int i = 0; i < n; i++) {
                s[i].display();
            }
        }
        else if (choice == 3) {
            cout << "Enter Roll Number to Search: ";
            cin >> roll_no;
            bool found = false;
            for (int i = 0; i < n; i++) {
                if (s[i].roll == roll_no) {
                    s[i].display();
                    found = true;
                    break;
                }
            }
            if (!found) cout << "Student Not Found!\n";
        }
        else {
            break;
        }
    }
    return 0;
}
