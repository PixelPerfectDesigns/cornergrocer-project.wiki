# API Reference - FrequencyTracker Class

## 📚 Complete Function Documentation

### Class Overview
```cpp
class FrequencyTracker {
public:
    explicit FrequencyTracker(const std::string& inputFilePath = "CS210_Project_Three_Input_File.txt",
                              const std::string& backupFilePath = "frequency.dat");
    
    bool load();
    bool writeBackup() const;
    int countOf(const std::string& itemName) const;
    void printAll(std::ostream& outputStream) const;
    void printHistogram(std::ostream& outputStream, char displaySymbol = '*') const;

private:
    std::map<std::string, int> itemFrequencyMap;
    std::string inputDataFilePath;
    std::string backupDataFilePath;
};
```

---

## 🏗️ Constructor

### `FrequencyTracker(const std::string& inputFilePath, const std::string& backupFilePath)`

**Purpose**: Creates a new FrequencyTracker instance with specified file paths

**Parameters**:
- `inputFilePath` (optional): Path to input data file
  - **Type**: `const std::string&`
  - **Default**: `"CS210_Project_Three_Input_File.txt"`
  - **Description**: File containing item names (one per line)
  
- `backupFilePath` (optional): Path for backup output file  
  - **Type**: `const std::string&`
  - **Default**: `"frequency.dat"`
  - **Description**: Generated file with frequency data

**Example Usage**:
```cpp
// Using default file names
FrequencyTracker tracker1;

// Custom input file, default backup
FrequencyTracker tracker2("my_inventory.txt");

// Custom file paths for both
FrequencyTracker tracker3("input/items.txt", "output/results.dat");
```

**Notes**:
- Constructor is `explicit` to prevent implicit conversions
- Files don't need to exist at construction time
- File validation occurs during `load()` and `writeBackup()` operations

---

## 📂 Data Loading Methods

### `bool load()`

**Purpose**: Reads item data from input file and builds frequency map

**Return Value**:
- **Type**: `bool`
- **Success**: `true` - Data loaded successfully
- **Failure**: `false` - File not found, permission denied, or I/O error

**Behavior**:
1. Opens input file specified in constructor
2. Reads file line by line using `std::getline()`
3. Converts each item to lowercase for case-insensitive matching
4. Increments frequency count in internal map
5. Skips empty lines automatically
6. Prints status message with unique item count

**Error Conditions**:
- File doesn't exist or is inaccessible
- Insufficient permissions to read file
- I/O errors during reading
- Corrupted or binary file content

**Example Usage**:
```cpp
FrequencyTracker tracker("inventory.txt");

if (tracker.load()) {
    std::cout << "Data loaded successfully!" << std::endl;
} else {
    std::cerr << "Failed to load data file." << std::endl;
    return 1;
}
```

**Performance**: O(n log k) where n = total items, k = unique items

**Side Effects**:
- Clears any existing frequency data
- Prints confirmation message to `std::cout`
- Updates internal `itemFrequencyMap`

---

### `bool writeBackup() const`

**Purpose**: Saves current frequency data to backup file

**Return Value**:
- **Type**: `bool`  
- **Success**: `true` - Backup created successfully
- **Failure**: `false` - Unable to create or write to file

**Output Format**:
```
item_name frequency_count
apples 4
broccoli 5
cranberries 16
```

**Behavior**:
1. Creates/overwrites backup file specified in constructor
2. Writes each item-frequency pair on separate line
3. Uses space-separated format for easy parsing
4. Items appear in alphabetical order (map property)
5. Prints confirmation message upon success

**Error Conditions**:
- Insufficient disk space
- No write permissions to target directory
- File already open in another program
- Invalid file path or name

**Example Usage**:
```cpp
FrequencyTracker tracker;
tracker.load();

if (tracker.writeBackup()) {
    std::cout << "Backup created successfully!" << std::endl;
} else {
    std::cerr << "Failed to create backup file." << std::endl;
}
```

**Performance**: O(k) where k = unique items

**Notes**:
- Method is `const` - doesn't modify object state
- Can be called multiple times safely
- Overwrites existing backup file completely

---

## 🔍 Query Methods

### `int countOf(const std::string& itemName) const`

**Purpose**: Returns frequency count for a specific item

**Parameters**:
- `itemName`: Item to search for
  - **Type**: `const std::string&`
  - **Case Sensitivity**: Insensitive (automatically normalized)
  - **Whitespace**: Leading/trailing spaces ignored

**Return Value**:
- **Type**: `int`
- **Found**: Positive integer representing frequency count
- **Not Found**: `0`

**Behavior**:
1. Converts search term to lowercase
2. Performs O(log k) binary search in map
3. Returns count if found, 0 if not found

**Example Usage**:
```cpp
FrequencyTracker tracker;
tracker.load();

int appleCount = tracker.countOf("Apples");     // Case insensitive
int pearCount = tracker.countOf("pears");       // Also works
int missing = tracker.countOf("oranges");       // Returns 0 if not found

std::cout << "Apples: " << appleCount << std::endl;
std::cout << "Pears: " << pearCount << std::endl;
std::cout << "Oranges: " << missing << std::endl;
```

**Performance**: O(log k) where k = unique items

**Edge Cases**:
- Empty string returns 0
- Whitespace-only string returns 0
- Non-alphabetic characters treated as not found
- Very long strings handled gracefully

**Notes**:
- Method is `const` - safe to call without modifying data
- Case normalization matches the processing used during `load()`
- No exceptions thrown - always returns valid integer

---

## 📊 Display Methods

### `void printAll(std::ostream& outputStream) const`

**Purpose**: Displays complete inventory report with all items and frequencies

**Parameters**:
- `outputStream`: Destination for output
  - **Type**: `std::ostream&`
  - **Common Values**: `std::cout`, file streams, string streams
  - **Flexibility**: Can redirect to any output stream

**Output Format**:
```
=== COMPLETE INVENTORY REPORT ===
Item Name                Frequency
----------------------------------------
apples                   4
beets                    3
broccoli                 5
cranberries              16
----------------------------------------
```

**Behavior**:
1. Checks if data exists (empty map handling)
2. Prints professional header with title
3. Displays column headers with alignment
4. Iterates through all items in alphabetical order
5. Formats each item with tab-separated columns
6. Prints footer separator line

**Example Usage**:
```cpp
FrequencyTracker tracker;
tracker.load();

// Display to console
tracker.printAll(std::cout);

// Save to file  
std::ofstream reportFile("inventory_report.txt");
tracker.printAll(reportFile);

// Capture in string
std::ostringstream reportString;
tracker.printAll(reportString);
std::string report = reportString.str();
```

**Performance**: O(k) where k = unique items

**Empty Data Handling**:
```
No inventory data available to display.
```

**Notes**:
- Method is `const` - doesn't modify object state
- Tab-separated format for consistent alignment
- Professional presentation suitable for reports

---

### `void printHistogram(std::ostream& outputStream, char displaySymbol) const`

**Purpose**: Creates visual representation of frequency data using ASCII characters

**Parameters**:
- `outputStream`: Destination for output
  - **Type**: `std::ostream&`
  - **Usage**: Same as `printAll()` method

- `displaySymbol` (optional): Character used for histogram bars
  - **Type**: `char`  
  - **Default**: `'*'`
  - **Customization**: Can use any printable character

**Output Format**:
```
=== INVENTORY FREQUENCY HISTOGRAM ===
Visual representation of item frequencies:
----------------------------------------
apples **** (4)
cranberries **************** (16)
peas ******** (8)
----------------------------------------
```

**Behavior**:
1. Checks if data exists (empty map handling)
2. Prints descriptive header
3. For each item, displays:
   - Item name with spacing
   - One symbol per occurrence
   - Numeric count in parentheses
4. Maintains alphabetical ordering

**Example Usage**:
```cpp
FrequencyTracker tracker;
tracker.load();

// Standard histogram with asterisks
tracker.printHistogram(std::cout);

// Custom symbol
tracker.printHistogram(std::cout, '#');

// Different symbols for different contexts
tracker.printHistogram(std::cout, '█');  // Block character
tracker.printHistogram(std::cout, '|');  // Pipe character
```

**Visual Examples**:
```cpp
// Using default '*' symbol
cranberries **************** (16)
zucchini ********** (10)
cucumbers ********* (9)

// Using '#' symbol  
cranberries ################ (16)
zucchini ########## (10)
cucumbers ######### (9)

// Using block symbol '█'
cranberries ████████████████ (16)
zucchini ██████████ (10)  
cucumbers █████████ (9)
```

**Performance**: O(k × f_max) where k = unique items, f_max = highest frequency

**Empty Data Handling**:
```
No inventory data available for histogram display.
```

**Notes**:
- Visual length proportional to actual frequency
- Numeric labels provide exact values
- Works with any printable ASCII character
- Handles very high frequencies gracefully

---

## 🔧 Helper Functions (Internal)

### `std::string toLower(const std::string& inputString)`

**Purpose**: Converts string to lowercase for case-insensitive operations

**Parameters**:
- `inputString`: String to convert
  - **Type**: `const std::string&`

**Return Value**:
- **Type**: `std::string`
- **Content**: Lowercase version of input

**Implementation**:
```cpp
std::string toLower(const std::string& inputString) {
    std::string lowercaseResult = inputString;
    std::transform(lowercaseResult.begin(), lowercaseResult.end(), 
                   lowercaseResult.begin(), ::tolower);
    return lowercaseResult;
}
```

**Usage Context**:
- Called internally by `load()` during file processing
- Called internally by `countOf()` during searches
- Ensures consistent case handling throughout system

**Performance**: O(n) where n = string length

---

## 📋 Usage Patterns & Examples

### Basic Usage Pattern
```cpp
#include "FrequencyTracker.h"
#include <iostream>

int main() {
    // 1. Create tracker instance
    FrequencyTracker tracker;
    
    // 2. Load data from file
    if (!tracker.load()) {
        std::cerr << "Failed to load data!" << std::endl;
        return 1;
    }
    
    // 3. Create backup
    tracker.writeBackup();
    
    // 4. Query specific items
    int apples = tracker.countOf("Apples");
    std::cout << "Apple count: " << apples << std::endl;
    
    // 5. Display complete report
    tracker.printAll(std::cout);
    
    // 6. Show visual histogram
    tracker.printHistogram(std::cout);
    
    return 0;
}
```

### Custom File Paths
```cpp
// Working with custom data files
FrequencyTracker customTracker("data/grocery_items.txt", "reports/frequency_analysis.dat");

if (customTracker.load()) {
    customTracker.writeBackup();
    customTracker.printAll(std::cout);
}
```

### Output Redirection
```cpp
// Save reports to files
std::ofstream reportFile("inventory_report.txt");
std::ofstream histogramFile("frequency_chart.txt");

tracker.printAll(reportFile);
tracker.printHistogram(histogramFile, '#');

reportFile.close();
histogramFile.close();
```

### Error Handling Pattern
```cpp
FrequencyTracker tracker("input.txt");

// Comprehensive error checking
if (!tracker.load()) {
    std::cerr << "Error: Could not load input file 'input.txt'" << std::endl;
    std::cerr << "Please check that the file exists and is readable." << std::endl;
    return 1;
}

if (!tracker.writeBackup()) {
    std::cerr << "Warning: Could not create backup file" << std::endl;
    // Continue execution - not critical error
}

// Use tracker normally...
```

---

## ⚠️ Important Notes & Best Practices

### Thread Safety
- **Not Thread Safe**: Class is designed for single-threaded use
- **Concurrent Reads**: Multiple const methods can be called safely
- **Concurrent Writes**: `load()` should not be called concurrently

### Memory Management
- **Automatic Cleanup**: STL containers handle all memory management
- **RAII**: File handles automatically closed when methods complete
- **Exception Safety**: Strong exception safety guarantee

### Performance Considerations
- **Large Files**: Memory usage scales with unique items, not total items
- **Frequent Searches**: O(log k) performance makes repeated queries efficient
- **Display Operations**: Histogram generation can be slow for high frequencies

### File Format Requirements
- **Input File**: Plain text, one item per line, UTF-8 encoding
- **Item Names**: Any characters allowed, case doesn't matter
- **Empty Lines**: Automatically skipped during processing
- **File Size**: No practical limit on input file size

---

*This API reference provides complete documentation for integrating the FrequencyTracker class into any C++ application requiring frequency analysis capabilities.*