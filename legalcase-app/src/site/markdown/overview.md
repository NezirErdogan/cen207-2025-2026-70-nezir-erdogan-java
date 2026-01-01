# Legal Case Management System

Welcome to the Legal Case Management System documentation!

## Overview

The Legal Case Management System is a comprehensive application designed for law firms and attorneys to efficiently manage legal cases, clients, hearings, and documents. This system demonstrates advanced data structures and algorithms through practical implementation.

## Key Features

### Case Management
- Add, delete, update, and sort legal cases
- Track case information including case ID, title, parties, type, and dates
- Restore deleted cases using undo functionality

### Client Tracking
- Manage plaintiff and defendant information
- Track relationships between cases and clients

### Hearing Scheduler
- Schedule and manage hearing dates
- Automatic date validation and scheduling

### Document Storage
- Store and retrieve legal documents
- Binary file persistence for data integrity

### Security
- User authentication with Huffman encoding
- Secure password storage

## Data Structures and Algorithms

This project implements various data structures and algorithms:

- **Hash Table**: Multiple collision resolution strategies (Linear Probing, Quadratic Probing, Double Hashing, Progressive Overflow)
- **B+ Tree**: Efficient ordered storage and retrieval
- **Graph**: Analysis of related cases using Strongly Connected Components (SCC)
- **Huffman Tree**: Secure password encoding
- **Stack**: Undo operations for deleted cases
- **MinHeap**: Case sorting operations
- **Sparse Matrix**: Hearing date scheduling

## Getting Started

### Prerequisites
- JDK 8 or higher
- Maven 3.6+

### Building the Project
```bash
mvn clean test site package
```

### Running the Application
```bash
java -jar target/legalcase-app-1.0-SNAPSHOT.jar
```

## Documentation

For detailed API documentation, please refer to the class documentation in this package.

## Authors

- **Nezir Erdoğan** - Developer & Designer
- **Miray Tiryaki** - Developer
- **Öznur Beyazpınar** - Developer

## Organization

**Recep Tayyip Erdoğan University (RTEU)**

This project was developed as part of CEN207 - Data Structures and Algorithms course.

---

**Note**: This system is for educational purposes and demonstrates practical applications of data structures and algorithms.
