# Campus Course & Records Manager (CCRM)

A Java-powered command-line tool built for managing student academic information, course registrations, and grading operations.

## Overview

The Campus Course & Records Manager is a comprehensive Java SE application that demonstrates core Java programming principles and object-oriented design patterns. It utilizes a layered architectural approach with clear separation of concerns, promoting maintainability, scalability, and future enhancement possibilities.

### Core Technical Approach

#### 1. Architectural Design
The system is organized into several specialized layers:
- **Domain Model Layer** (`edu.ccrm.domain`): Contains core business entities and data models
- **Service Layer** (`edu.ccrm.service`): Implements business logic and operational workflows
- **Data Access Layer** (`edu.ccrm.io`): Handles file-based operations and data persistence
- **Presentation Layer** (`edu.ccrm.cli`): Manages user interface and command handling
- **Configuration Management** (`edu.ccrm.config`): Controls application settings
- **Utility Components** (`edu.ccrm.util`): Offers helper classes and exception handling

#### 2. OOP Fundamentals
The application showcases key object-oriented concepts:
- **Inheritance Hierarchy**: Abstract `Person` class with concrete `Student` and `Instructor` implementations
- **Interface-Driven Design**: Abstract contracts allowing flexible implementations
- **Encapsulation**: Private data members with controlled public methods
- **Polymorphism**: Dynamic method binding through interface implementations

#### 3. Design Pattern Implementation
- **Singleton**: `AppConfig` maintains single application configuration instance
- **Builder**: `Course.Builder` provides flexible object construction
- **Strategy**: Service interfaces enable multiple implementation strategies
- **Factory**: Domain object creation with integrated validation

#### 4. Modern Java Features
The system leverages contemporary Java capabilities:
- Stream API for data processing and filtering operations
- NIO.2 for advanced file system interactions
- Date/Time API for temporal data handling
- Optional types for null-safety management
- Lambda expressions for functional programming paradigms

#### 5. Robust Error Handling
Implements defensive programming practices:
- Custom exception classes for business logic violations
- Runtime validation through assertion mechanisms
- Resource management with try-with-resources constructs
- Comprehensive error reporting and diagnostic feedback

#### 6. Data Storage Solutions
- In-memory data structures with extensible persistence options
- CSV-based data import/export functionality
- Automated backup systems with directory traversal
- Concurrent-safe configuration handling

## Key System Features:
- Student Information Management (enrollment, profile updates, course registration)
- Course Administration (setup, modifications, faculty assignments)
- Grade Management (score entry, GPA computation, report generation)
- Data Operations (file handling, system backups, data migration)

## Getting Started

### Requirements
- Java Development Kit version 17 or higher
- Eclipse IDE (recommended development platform)

### Running in Eclipse IDE
1. Obtain the project source code (download or git clone)
2. Open Eclipse IDE
3. Go to File -> Import -> General -> Existing Projects into Workspace
4. Select the project folder location
5. Right-click on project -> Run As -> Java Application
6. Select CCRMApplication as the main class

### Command Line Execution
```bash
# Build the project
javac -d build src/main/java/edu/ccrm/**/*.java

# Run with assertions enabled
java -enableassertions -cp build edu.ccrm.CCRMApplication
```

## Java Evolution History

- 1995: Java 1.0 released by Sun Microsystems
- 2000: J2SE 1.3 introduces HotSpot JVM technology
- 2004: Java 5 brings generics, annotations, and autoboxing
- 2006: Java SE 6 enhances performance and stability
- 2011: Java 7 adds try-with-resources and diamond operator
- 2014: Java 8 introduces streams and lambda expressions
- 2017: Java 9 brings module system (Project Jigsaw)
- 2018: Java 10 adds local variable type inference (var keyword)
- 2018: Java 11 LTS includes built-in HTTP client
- 2021: Java 17 LTS features sealed classes and pattern matching
- 2023: Java 21 LTS introduces virtual threads and structured concurrency

## Java Platform Variants

| Feature | Java ME | Java SE | Java EE |
|---------|---------|---------|---------|
| Use Case | Embedded/Mobile | Desktop Applications | Enterprise Solutions |
| API Scope | Limited Core APIs | Full Standard APIs | Extended Enterprise APIs |
| Platform Target | Resource-Constrained Devices | General Computing | Server Infrastructure |
| Application Type | IoT, Mobile Apps | Standalone Programs | Web Applications, Services |
| Library Set | Minimal Runtime | Complete Standard Library | Enterprise Extensions |
| Memory Footprint | <1MB | >64MB | >1GB |
| Deployment | Embedded Systems | Desktop/Server | Application Servers |

## Java Development Ecosystem

### JDK (Java Development Kit)
- Complete development environment for Java applications
- Contains compiler (javac), debugger (jdb), documentation tool (javadoc)
- Includes JRE plus development tools
- Required for Java application development

### JRE (Java Runtime Environment)
- Runtime platform for executing Java applications
- Contains JVM and core class libraries
- Designed for end-user deployment
- Does not include development tools

### JVM (Java Virtual Machine)
- Bytecode interpreter and execution engine
- Provides platform independence capability
- Manages memory allocation and garbage collection
- Features Just-In-Time compilation optimization

## Windows Installation Guide

1. Java SDK Download and Setup
   - Visit Oracle's website or OpenJDK providers
   - Download Windows x64 installer
   - Run installation wizard

2. Environment Variable Configuration
   - Open System Properties -> Advanced Settings
   - Click Environment Variables
   - Add JAVA_HOME: Set to JDK installation path
   - Update Path: Add %JAVA_HOME%\bin

3. Verify Installation
```bash
java -version
javac -version
```

[Screenshots and visual guides will be provided for these steps]

## Eclipse IDE Configuration

1. Download Eclipse
   - Go to eclipse.org
   - Get "Eclipse IDE for Java Developers"

2. Setup Process
   - Extract downloaded file
   - Run eclipse.exe

3. New Project Setup
   - File -> New -> Java Project
   - Enter project name
   - Select JDK version
   - Click Finish

[Visual documentation with screenshots to be added]

## Technical Implementation Reference

| Java Concept | Implementation Location |
|--------------|-------------------------|
| Class Inheritance | `Person` base class with `Student`/`Instructor` subclasses |
| Interface Implementation | Service layer polymorphic implementations |
| Data Encapsulation | Private fields with public getter/setter methods |
| Abstraction | Abstract classes and interface definitions |
| Exception Management | Custom exception classes in utility package |
| File I/O Operations | NIO.2 file handling in data access layer |
| Stream Processing | Functional operations in service implementations |
| Design Patterns | Singleton config, Builder pattern usage |
| Enumerations | `Grade` and `Semester` enums with methods |
| Lambda Expressions | Custom comparators and filtering predicates |

## Assertion Testing

Run with assertion validation enabled:

```bash
java -enableassertions edu.ccrm.CCRMApplication
```

Assertions verify:
- Non-null student ID requirements
- Course credit limits (0-5 range)
- Grade boundaries (0.0-10.0 scale)
- Semester credit caps (maximum 21 credits)

## Implementation Examples

See [USAGE.md](USAGE.md) for detailed usage examples and data formatting guidelines.