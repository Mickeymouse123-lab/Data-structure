# Data-structure
 JARED KEMBOI BSCCS/2025/60850

BIT2203 – Data Structures and Algorithms
Assignment Submission
Jan/April 2026 (Regular)


TASK 1 (2 Weeks)
Question 1: Represent Each Data Structure Classification Using C++

Data structures are mechanisms for organizing data so that it can be accessed, updated and processed efficiently. They are broadly classified into primitive and non-primitive structures. Non-primitive structures are further divided into linear and non-linear types depending on how elements are arranged and related.
1. Primitive Data Structures
Primitive data structures are fundamental data types provided directly by the programming language and supported by the machine. They store single values and form the building blocks for more complex structures.
Example Code:

#include <iostream>
using namespace std;

int main() {
    int age = 20;
    float salary = 50000.50;
    char grade = 'A';
    bool passed = true;

    cout << age << " " << salary << " " << grade << " " << passed;
    return 0;
}

2. Non-Primitive Data Structures
Non-primitive data structures are derived from primitive types and are used to store collections of values. They enable efficient modeling of real-world relationships and support complex operations such as searching, sorting and traversal.
A) Linear Data Structures
In linear structures, elements are arranged sequentially, meaning each item has a unique predecessor and successor except the first and last.
i) Array

#include <iostream>
using namespace std;

int main() {
    int arr[5] = {10,20,30,40,50};
    for(int i=0;i<5;i++)
        cout << arr[i] << " ";
    return 0;
}

ii) Linked List

#include <iostream>
using namespace std;

struct Node{
    int data;
    Node* next;
};

int main(){
    Node n1 = {10,NULL};
    Node n2 = {20,NULL};
    Node n3 = {30,NULL};

    n1.next = &n2;
    n2.next = &n3;

    Node* temp = &n1;
    while(temp!=NULL){
        cout << temp->data << " ";
        temp = temp->next;
    }
}

iii) Stack

#include <iostream>
#include <stack>
using namespace std;

int main(){
    stack<int> s;
    s.push(10);
    s.push(20);
    s.push(30);

    while(!s.empty()){
        cout << s.top() << " ";
        s.pop();
    }
}

iv) Queue

#include <iostream>
#include <queue>
using namespace std;

int main(){
    queue<int> q;
    q.push(10);
    q.push(20);
    q.push(30);

    while(!q.empty()){
        cout << q.front() << " ";
        q.pop();
    }
}

B) Non-Linear Data Structures
Non-linear data structures organize elements hierarchically or as networks. They are suitable for representing relationships where one element can connect to many others.
i) Tree

#include <iostream>
using namespace std;

struct Node{
    int data;
    Node *left,*right;
};

int main(){
    Node root = {10,NULL,NULL};
    Node leftChild = {20,NULL,NULL};
    Node rightChild = {30,NULL,NULL};

    root.left = &leftChild;
    root.right = &rightChild;

    cout << root.data << " "
         << root.left->data << " "
         << root.right->data;
}

ii) Graph

#include <iostream>
using namespace std;

int main(){
    int graph[3][3] = {
        {0,1,1},
        {1,0,0},
        {1,0,0}
    };

    for(int i=0;i<3;i++){
        for(int j=0;j<3;j++){
            cout << graph[i][j] << " ";
        }
        cout << endl;
    }
}



Question 2: Where Data Structures Are Applied and Why

Different application domains require different ways of organizing data. Choosing the correct structure improves performance, reduces memory wastage and simplifies algorithm design.
Data Structure
Application Area
Reason

Primitive
Counters, flags, marks, status values
Fast to access and minimal overhead

Array
Seat booking, product lists, timetables
Supports constant-time index-based access

Linked List
Playlists, browser history
Dynamic growth and efficient insertion/deletion

Stack
Undo/redo, function calls, expression evaluation
Follows LIFO, ideal for recent operations

Queue
Printer jobs, CPU scheduling, service systems
Ensures fair first-come-first-served processing

Tree
File directories, database indexing
Naturally models hierarchical data

Graph
Transport networks, social links
Represents complex many-to-many relationships



Question 3: Applications Using Data Structures and Algorithms

Real-world software systems rely on a combination of data organization and step-by-step procedures. Data structures store information while algorithms determine how the system manipulates it to deliver results quickly and accurately.
For example, search platforms depend on indexed structures and ranking algorithms to retrieve relevant information from massive datasets. Messaging applications use queues to maintain delivery order, while navigation services apply shortest-path algorithms on graph representations of roads. Word processors apply stack mechanisms to reverse user actions. 
The effectiveness of these systems comes from selecting structures that match the nature of the problem being solved.


Question 4: How Data Structures and Algorithms Work Within Systems

Within computing systems, data structures and algorithms form the core engine that drives functionality. Whenever a user performs an action, data must be stored, retrieved, updated and transmitted efficiently.
Operating systems maintain waiting tasks using queues, manage nested operations using stacks, and represent files through tree-like hierarchies. Database engines depend heavily on indexed trees and hashing to locate records in fractions of a second. Network infrastructure models connections as graphs so that routing algorithms can determine optimal paths.
Algorithms transform raw data into useful output by defining precise steps for searching, sorting, merging, comparing or optimizing. The closer the relationship between the chosen algorithm and structure, the better the overall system performance.
Therefore, understanding data structures and algorithms enables developers to build scalable, reliable and high-performance applications.
