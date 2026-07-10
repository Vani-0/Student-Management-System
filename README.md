# Student-Management-System
#include<iostream>
#include<fstream>
#include<cstdio>
using namespace std;

struct Student
{
    int rollNo;
    char name[50];
    char course[30];
    int age;
    float marks;
};

void addStudent();
void displayStudents();
void searchStudent();
void updateStudent();
void deleteStudent();

int main()
{
    int choice;

    do
    {
        cout<<"\n========== STUDENT MANAGEMENT SYSTEM ==========\n";
        cout<<"1. Add Student\n";
        cout<<"2. Display Students\n";
        cout<<"3. Search Student\n";
        cout<<"4. Update Student\n";
        cout<<"5. Delete Student\n";
        cout<<"6. Exit\n";
        cout<<"Enter Choice: ";
        cin>>choice;

        switch(choice)
        {
            case 1:
                addStudent();
                break;

            case 2:
                displayStudents();
                break;

            case 3:
                searchStudent();
                break;

            case 4:
                updateStudent();
                break;

            case 5:
                deleteStudent();
                break;

            case 6:
                cout<<"\nThank You!\n";
                break;

            default:
                cout<<"\nInvalid Choice!";
        }

    }while(choice!=6);

    return 0;
}

void addStudent()
{
    Student s;

    ofstream file("student.dat", ios::binary | ios::app);

    cout<<"\nEnter Roll Number: ";
    cin>>s.rollNo;

    cin.ignore();

    cout<<"Enter Name: ";
    cin.getline(s.name,50);

    cout<<"Enter Course: ";
    cin.getline(s.course,30);

    cout<<"Enter Age: ";
    cin>>s.age;

    cout<<"Enter Marks: ";
    cin>>s.marks;

    file.write((char*)&s,sizeof(s));

    file.close();

    cout<<"\nStudent Added Successfully.\n";
}

void displayStudents()
{
    Student s;

    ifstream file("student.dat", ios::binary);

    cout<<"\n---------------------------------------------------------------\n";
    cout<<"Roll\tName\t\tCourse\tAge\tMarks\n";
    cout<<"---------------------------------------------------------------\n";

    while(file.read((char*)&s,sizeof(s)))
    {
        cout<<s.rollNo<<"\t"<<s.name<<"\t"<<s.course<<"\t"<<s.age<<"\t"<<s.marks<<endl;
    }

    file.close();
}

void searchStudent()
{
    Student s;
    int roll;
    bool found=false;

    ifstream file("student.dat", ios::binary);

    cout<<"Enter Roll Number: ";
    cin>>roll;

    while(file.read((char*)&s,sizeof(s)))
    {
        if(s.rollNo==roll)
        {
            cout<<"\nStudent Found\n";
            cout<<"Name : "<<s.name<<endl;
            cout<<"Course : "<<s.course<<endl;
            cout<<"Age : "<<s.age<<endl;
            cout<<"Marks : "<<s.marks<<endl;
            found=true;
            break;
        }
    }

    if(!found)
        cout<<"\nStudent Not Found.";

    file.close();
}

void updateStudent()
{
    Student s;
    int roll;
    bool found=false;

    fstream file("student.dat", ios::binary | ios::in | ios::out);

    cout<<"Enter Roll Number to Update: ";
    cin>>roll;

    while(file.read((char*)&s,sizeof(s)))
    {
        if(s.rollNo==roll)
        {
            cout<<"Enter New Name: ";
            cin.ignore();
            cin.getline(s.name,50);

            cout<<"Enter Course: ";
            cin.getline(s.course,30);

            cout<<"Enter Age: ";
            cin>>s.age;

            cout<<"Enter Marks: ";
            cin>>s.marks;

            file.seekp(file.tellg()-streamoff(sizeof(s)));

            file.write((char*)&s,sizeof(s));

            found=true;

            cout<<"\nRecord Updated Successfully.\n";
            break;
        }
    }

    if(!found)
        cout<<"\nRecord Not Found.";

    file.close();
}

void deleteStudent()
{
    Student s;
    int roll;
    bool found=false;

    ifstream file("student.dat", ios::binary);

    ofstream temp("temp.dat", ios::binary);

    cout<<"Enter Roll Number to Delete: ";
    cin>>roll;

    while(file.read((char*)&s,sizeof(s)))
    {
        if(s.rollNo!=roll)
        {
            temp.write((char*)&s,sizeof(s));
        }
        else
        {
            found=true;
        }
    }

    file.close();
    temp.close();

    remove("student.dat");
    rename("temp.dat","student.dat");

    if(found)
        cout<<"\nRecord Deleted Successfully.";
    else
        cout<<"\nRecord Not Found.";
}
