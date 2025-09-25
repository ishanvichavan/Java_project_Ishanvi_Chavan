# Java_project_Ishanvi_Chavan
A Java SE application for managing campus courses and student records.

How to Run
Compile: javac -d bin src/edu/ccrm/Main.java src/edu/ccrm/domain/*.java src/edu/ccrm/util/*.java src/edu/ccrm/config/*.java src/edu/ccrm/service/*.java src/edu/ccrm/io/*.java src/edu/ccrm/cli/*.java
Run: java -ea -cp bin edu.ccrm.Main
Or use: build.bat

Features
Student Management
Course Management
Enrollment System
Grading System
File Import/Export
Backup System

Evolution of Java (short bullets)

1991 – Project Oak started by James Gosling at Sun Microsystems.

1995 – Officially released as Java (write once, run anywhere).

1996 – JDK 1.0 released (first stable version).

1997–1999 – Swing introduced, Java 2 Platform (SE, EE, ME split).

2004–2006 – Java 5 (Generics, enhanced for loop, autoboxing, annotations).

2006 – Open-sourced under GPL (OpenJDK).

2009–2011 – Oracle acquired Sun Microsystems; Java 7 released.

2014–2017 – Java 8 (lambdas, streams, functional programming features).

2017+ – New 6-month release cycle (Java 9+, modules, records, switch expressions, pattern matching).



---

 Java ME vs SE vs EE

Edition	Purpose	Use Cases

Java SE (Standard Edition)	Core Java platform	Desktop apps, core libraries (collections, I/O, networking, concurrency).
Java EE (Enterprise Edition)	Built on SE with extra APIs	Large-scale enterprise apps, web services, servlets, JSP, EJB, distributed systems.
Java ME (Micro Edition)	Subset of SE, lightweight	Embedded systems, mobile devices, IoT devices.



---

 JDK vs JRE vs JVM

JVM (Java Virtual Machine)

Abstract machine that runs Java bytecode.

Platform-independent, provides memory management & garbage collection.


JRE (Java Runtime Environment)

Contains JVM + libraries + runtime classes.

Needed to run Java applications (not to develop).


JDK (Java Development Kit)

Contains JRE + development tools (javac, debugger, Javadoc).