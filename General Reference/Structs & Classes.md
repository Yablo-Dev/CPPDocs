### `struct` (Public by Default — Simple Data Bundles)

```
struct Point {
    double x = 0.0;
    double y = 0.0;
};

Point p{3.0, 4.0};
p.x = 5.0;
```

### `class` (Private by Default — Encapsulation)

```
#include <string>

class Student {
private:
    std::string name_;
    double gpa_;

public:
    // Constructor with member initializer list
    Student(std::string name, double gpa)
        : name_(std::move(name)), gpa_(gpa) {}

    // const member function promises not to modify the object
    std::string getName() const { return name_; }
    double getGpa() const { return gpa_; }

    void setGpa(double gpa) {
        if (gpa >= 0.0 && gpa <= 4.0) gpa_ = gpa;
    }
};
```

### Header / Implementation Split & Include Guards
`Student.h` (declarations only):

```
#ifndef STUDENT_H
#define STUDENT_H

#include <string>

class Student {
private:
    std::string name_;
    double gpa_;

public:
    Student(std::string name, double gpa);
    std::string getName() const;
};

#endif // STUDENT_H
```

`Student.cpp` (definitions using `ClassName::`):

```
#include "Student.h"

Student::Student(std::string name, double gpa)
    : name_(std::move(name)), gpa_(gpa) {}

std::string Student::getName() const {
    return name_;
}
```

Compile multiple `.cpp` files together:

```
g++ -std=c++17 -Wall -o program main.cpp Student.cpp
```

[[Pointers, References & Memory Basics]]