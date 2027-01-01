# Legal Case Tracker (Java)

A console app for managing legal cases, built to practise data structures and algorithms. Users register and log in, record cases, get a hearing date assigned automatically, and search or sort what they have stored.

Team project for CEN207 Data Structures at Recep Tayyip Erdoğan University. The same app also exists [in C++](https://github.com/NezirErdogan/cen207-2025-2026-70-nezir-erdogan-cpp).

## What it does

- Adds, browses and deletes cases, and restores the last deleted one.
- Gives each new case the first free hearing date in its calendar.
- Lists cases by hearing date or by ID.
- Shows which case types are related, and which ones may arise from a case.
- Creates case documents and searches them by title or by case ID.
- Keeps cases and documents in binary files between runs.

## Data structures and algorithms

| Used for | Structure or algorithm |
| --- | --- |
| Placing case IDs | Hash table with a choice of quadratic probing, progressive overflow, linear probing or double hashing |
| Finding a case by ID | Hash table |
| Listing cases by ID | B+ tree |
| Listing cases by hearing date | Heap sort |
| Browsing cases back and forth | Doubly linked list |
| Undoing a deletion | Stack |
| Booking hearing dates | Sparse matrix |
| Searching document titles | Knuth–Morris–Pratt |
| Finding related case types | Graph with breadth-first search and a queue |
| Encoding passwords | Huffman tree |

## Build and run

You need JDK 8 or newer and Maven.

```bash
git clone https://github.com/NezirErdogan/cen207-2025-2026-70-nezir-erdogan-java.git
cd cen207-2025-2026-70-nezir-erdogan-java/legalcase-app
mvn clean package
java -jar target/legalcase-app-1.0-SNAPSHOT.jar
```

A built jar is also attached to the [v1.0.0 release](https://github.com/NezirErdogan/cen207-2025-2026-70-nezir-erdogan-java/releases/tag/v1.0.0). It is older than the login fix, so accounts made with it stop working when the app closes.

## Tests

```bash
mvn test
```

There are 147 JUnit tests, covering 98% of lines and 91% of branches. JaCoCo writes the report to `target/site/jacoco`.

## Code layout

```
legalcase-app/src/main/java/com/nezir/legalcase/
  LegalCaseApp.java   Program entry point
  LegalCase.java      Menus, storage, hashing, sorting and search
  BplusTree*.java     B+ tree
  Huffman*.java       Huffman tree
  Graph*.java         Graph of case types
  CustomQueue.java    Queue used by the graph search
```

## Known limits

- Accounts created with the v1.0.0 jar or an older build do not work in the current version. Delete `user.huff` and register again.
- Huffman coding is there to practise the algorithm. It does not protect passwords, so do not use a real one.
- Java has no pointer arithmetic, so the XOR linked list behind the plaintiff list is only an approximation. The C++ version has the real one.

## Team

Nezir Erdoğan, Miray Tiryaki and Öznur Beyazpınar.

## License

[AGPL-3.0](LICENSE)
