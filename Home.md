# Corner Grocer Item Tracking System

**Author:** Alex Staples  
**Course:** SNHU CS210 Programming Languages  
**Project:** Three - Corner Grocer Item Tracking  
**Last Updated:** October 18, 2025

## 🛒 Project Overview

The Corner Grocer Item Tracking System is a sophisticated C++ application designed to analyze grocery item purchase frequencies from daily transaction data. This professional-grade software solution demonstrates advanced programming concepts including object-oriented design, STL container usage, file I/O operations, and comprehensive input validation.

## 🎯 Business Problem Solved

Corner Grocer needed to analyze their daily item sales to:
- **Track Popular Items**: Identify which products are purchased most frequently
- **Inventory Management**: Make data-driven decisions about stock levels
- **Visual Analytics**: Provide clear, visual representations of sales patterns
- **Data Backup**: Ensure transaction data is preserved for future analysis

## ⚡ Quick Start

### Prerequisites
- **Compiler**: Visual Studio Build Tools 2022 or compatible C++17 compiler
- **Operating System**: Windows 10/11 (tested), Linux/macOS (compatible)
- **Input Data**: `CS210_Project_Three_Input_File.txt` in same directory as executable

### Installation & Execution
```bash
# Compile the program
g++ -std=c++17 -Wall -Wextra main.cpp FrequencyTracker.cpp -o CornerGrocer

# Run the program (ensure input file is present)
./CornerGrocer
```

## 🏗️ System Architecture

### Core Components
1. **`main.cpp`** - User interface and program orchestration
2. **`FrequencyTracker.h`** - Class interface and API definitions
3. **`FrequencyTracker.cpp`** - Core business logic implementation
4. **Data Files**:
   - `CS210_Project_Three_Input_File.txt` - Input transaction data
   - `frequency.dat` - Generated backup/output file

### Technology Stack
- **Language**: C++17
- **STL Containers**: `std::map` for O(log n) key-value operations
- **I/O Streams**: File handling with robust error checking
- **Memory Management**: RAII principles with automatic resource management

## 🔧 Key Features

### 1. Intelligent Item Search
- **Case-insensitive matching**: "Apple" = "apple" = "APPLE"
- **Fuzzy input handling**: Automatic whitespace normalization
- **Comprehensive validation**: Prevents invalid characters and empty inputs

### 2. Complete Inventory Reporting
- **Alphabetical sorting**: Items displayed in consistent order
- **Professional formatting**: Clean, readable output tables
- **Scalable display**: Handles any number of unique items

### 3. Visual Histogram Display
- **ASCII-based charts**: Visual representation of frequency data
- **Customizable symbols**: Configurable display characters
- **Proportional scaling**: Bar lengths reflect actual frequencies

### 4. Data Persistence
- **Automatic backup creation**: Generates `frequency.dat` on startup
- **File format**: Space-separated item-frequency pairs
- **Error handling**: Graceful failure with informative messages

## 📊 Performance Characteristics

### Time Complexity
- **Item Search**: O(log n) using std::map binary search
- **Data Loading**: O(n) single-pass file reading
- **Histogram Generation**: O(n) linear traversal
- **Memory Usage**: O(n) where n = unique items

### Scalability
- **Tested with**: 100+ items, 20+ unique types
- **Memory Efficient**: Only stores unique items with counts
- **File Size**: Handles large input files efficiently

## 📚 Educational Objectives Met

### CS210 Learning Goals Achieved
✅ **Object-Oriented Programming**: Encapsulated FrequencyTracker class  
✅ **STL Container Usage**: Efficient std::map implementation  
✅ **File I/O Operations**: Robust file reading/writing with error handling  
✅ **Input Validation**: Comprehensive user input sanitization  
✅ **Memory Management**: RAII principles and automatic cleanup  
✅ **Code Documentation**: Professional inline comments and headers  
✅ **Industry Standards**: Clean code practices and naming conventions  

## 🚀 Navigation

Explore the complete documentation:

- **[User Manual](User-Manual)** - Step-by-step usage guide
- **[Technical Documentation](Technical-Documentation)** - Architecture deep-dive
- **[Algorithm Analysis](Algorithm-Analysis)** - Performance and complexity
- **[Development Process](Development-Process)** - Design decisions and methodology
- **[Academic Context](Academic-Context)** - Assignment requirements fulfillment
- **[API Reference](API-Reference)** - Complete function documentation
- **[Testing Strategy](Testing-Strategy)** - Validation and quality assurance

---

## 📞 Support & Contact

**Developer**: Alex Staples  
**Repository**: [cornergrocer-project](https://github.com/PixelPerfectDesigns/cornergrocer-project)  
**Documentation**: This Wiki  
**License**: Academic Use - SNHU CS210  

*Built with ❤️ for Corner Grocer - Making grocery data management simple and efficient.*