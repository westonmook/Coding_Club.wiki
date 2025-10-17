# C++ Basics — Quick Reference Guide
> [C++ tutorial link](https://www.geeksforgeeks.org/cpp/c-plus-plus/)

---

## Table of Contents
1. [Setup](#1-setup)
2. [Variables and Data Types](#2-variables-and-data-types)
3. [Operators](#3-operators)
4. [If Else Statements](#4-if-else-statements)
5. [Functions](#5-functions)
6. [Arrays and Strings](#6-arrays-and-strings)
7. [Pointers and References](#7-pointers-and-references)
8. [Classes and Objects](#8-classes-and-objects)
9. [Inheritance and Polymorphism](#9-inheritance-and-polymorphism)
10. [STL (Standard Template Library)](#10-stl-standard-template-library)
11. [File I/O](#11-file-io)
12. [Error Handling](#12-error-handling)

---

## 1. Setup

To compile and run a C++ program:

```bash
g++ main.cpp -o main
./main
```

Basic structure:

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello, World!" << endl;
    return 0;
}
```

---

## 2. Variables and Data Types

```cpp
int age = 20;
double price = 9.99;
char grade = 'A';
string name = "Alice";
bool isStudent = true;
```

| Type | Example | Description |
|------|----------|-------------|
| int | 5 | Whole numbers |
| double | 3.14 | Decimal numbers |
| char | 'A' | Single character |
| string | "Hello" | Text data |
| bool | true/false | Logical values |

Constants:

```cpp
const double PI = 3.14159;
```

---

## 3. Operators

| Type | Example | Description |
|------|----------|-------------|
| Arithmetic | + - * / % | Basic math |
| Comparison | == != > < >= <= | Compare values |
| Logical | && \|\| ! | Combine conditions |
| Assignment | = += -= *= /= | Update variables |
| Increment/Decrement | ++ -- | Increase or decrease value |

---

## 4. If Else Statements

```cpp
int x = 5;

if (x > 0) {
    cout << "Positive";
} else if (x == 0) {
    cout << "Zero";
} else {
    cout << "Negative";
}
```

Loops:

```cpp
for (int i = 0; i < 5; i++) {
    cout << i << " ";
}

int j = 0;
while (j < 5) {
    cout << j << " ";
    j++;
}

do {
    cout << j << " ";
    j++;
} while (j < 10);
```

---

## 5. Functions

```cpp
int add(int a, int b) {
    return a + b;
}

int main() {
    cout << add(3, 4);
    return 0;
}
```

Function overloading:

```cpp
int multiply(int a, int b) { return a * b; }
double multiply(double a, double b) { return a * b; }
```

---

## 6. Arrays and Strings

Arrays:

```cpp
int nums[3] = {1, 2, 3};
cout << nums[0];
```

Strings:

```cpp
string text = "Hello";
cout << text.length();
cout << text.substr(0, 3);
```

---

## 7. Pointers and References

```cpp
int num = 10;
int* ptr = &num;   // Pointer
int& ref = num;    // Reference

cout << *ptr;  // Dereference
```

Dynamic memory:

```cpp
int* arr = new int[5];
delete[] arr;
```

---

## 8. Classes and Objects

```cpp
#include <iostream>
using namespace std;

class Dog {
public:
    string name;
    int age;

    Dog(string n, int a) {
        name = n;
        age = a;
    }

    void bark() {
        cout << name << " says woof!" << endl;
    }
};

int main() {
    Dog dog1("Rex", 3);
    dog1.bark();
    return 0;
}
```

---

## 9. Inheritance and Polymorphism

```cpp
class Animal {
public:
    void eat() { cout << "Eating..." << endl; }
};

class Dog : public Animal {
public:
    void bark() { cout << "Barking..." << endl; }
};

int main() {
    Dog d;
    d.eat();
    d.bark();
    return 0;
}
```

Virtual functions and overriding:

```cpp
class Animal {
public:
    virtual void sound() { cout << "Animal sound" << endl; }
};

class Cat : public Animal {
public:
    void sound() override { cout << "Meow" << endl; }
};

int main() {
    Animal* a = new Cat();
    a->sound();  // Meow
    delete a;
}
```

---

## 10. STL (Standard Template Library)

Vectors:

```cpp
#include <vector>
vector<int> nums = {1, 2, 3};
nums.push_back(4);
cout << nums[0];
```

Iterating with loops:

```cpp
for (auto num : nums)
    cout << num << " ";
```

---

## 11. File I/O

```cpp
#include <fstream>
using namespace std;

int main() {
    ofstream outFile("example.txt");
    outFile << "Hello file!";
    outFile.close();

    ifstream inFile("example.txt");
    string content;
    getline(inFile, content);
    cout << content;
    inFile.close();

    return 0;
}
```

---

## 12. Error Handling

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

int divide(int a, int b) {
    if (b == 0)
        throw runtime_error("Division by zero");
    return a / b;
}

int main() {
    try {
        cout << divide(10, 0);
    } catch (const exception& e) {
        cout << "Error: " << e.what() << endl;
    }
}
```