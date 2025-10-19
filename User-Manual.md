# User Manual - Corner Grocer System

## 🎯 Getting Started

### System Requirements
- **Operating System**: Windows 10/11, Linux, or macOS
- **Compiler**: C++17 compatible (Visual Studio, GCC, Clang)
- **RAM**: Minimum 512 MB available memory
- **Disk Space**: 10 MB for program and data files
- **Input File**: `CS210_Project_Three_Input_File.txt` must be present

### Installation Steps

#### Windows (Recommended Method)
1. **Install Visual Studio Build Tools 2022**
   ```powershell
   # Using winget package manager
   winget install Microsoft.VisualStudio.2022.BuildTools
   ```

2. **Compile the Program**
   ```cmd
   # Navigate to project directory
   cd "C:\Path\To\CornerGrocer"
   
   # Compile using Visual Studio compiler
   cl /EHsc /std:c++17 main.cpp FrequencyTracker.cpp /Fe:CornerGrocer.exe
   ```

#### Linux/macOS (Alternative Method)
```bash
# Using GCC
g++ -std=c++17 -Wall -Wextra -O2 main.cpp FrequencyTracker.cpp -o CornerGrocer

# Using Clang
clang++ -std=c++17 -Wall -Wextra -O2 main.cpp FrequencyTracker.cpp -o CornerGrocer
```

## 🚀 Running the Program

### Launch Sequence
1. **Ensure Input File Exists**
   - Verify `CS210_Project_Three_Input_File.txt` is in the same directory
   - File should contain one item name per line
   
2. **Execute the Program**
   ```cmd
   # Windows
   CornerGrocer.exe
   
   # Linux/macOS
   ./CornerGrocer
   ```

3. **Program Initialization**
   ```
   Loading inventory data...
   Successfully loaded 20 unique items from input file.
   Data loaded successfully. Creating backup...
   Backup file 'frequency.dat' created successfully.
   ```

## 📋 Main Menu Navigation

Upon successful startup, you'll see the main menu:

```
===== Corner Grocer Menu =====
1. Search item frequency
2. Print all item frequencies  
3. Print histogram
4. Exit
Choose an option (1-4):
```

### Option 1: Search Item Frequency

**Purpose**: Find how many times a specific item appears in the data

**Usage Steps**:
1. Select option `1` from main menu
2. Enter item name when prompted
3. View search results

**Example Session**:
```
Choose an option (1-4): 1
Enter item to search (letters only, no numbers/symbols): Apples

=== SEARCH RESULT ===
Item: "Apples"
Frequency: 4 (Found 4 times)
```

**Input Validation Features**:
- **Case Insensitive**: "apples" = "Apples" = "APPLES"
- **Whitespace Handling**: Removes extra spaces automatically
- **Character Validation**: Only letters and spaces allowed
- **Length Limits**: Maximum 50 characters
- **Empty Input Prevention**: Cannot submit blank entries

**Error Examples**:
```
Enter item to search: 123
Error: Item name can only contain letters and spaces. Please try again.

Enter item to search: Apple$
Error: Item name can only contain letters and spaces. Please try again.

Enter item to search: 
Error: Input cannot be empty. Please try again.
```

### Option 2: Print All Item Frequencies

**Purpose**: Display complete inventory report with all items and their frequencies

**Usage**: Simply select option `2` - no additional input required

**Sample Output**:
```
=== COMPLETE INVENTORY REPORT ===
Item Name                Frequency
----------------------------------------
apples                   4
beets                    3
broccoli                 5
cantaloupe               2
cauliflower              6
celery                   6
cranberries              16
cucumbers                9
garlic                   7
limes                    1
onions                   4
peaches                  5
pears                    1
peas                     8
potatoes                 5
pumpkins                 2
radishes                 3
spinach                  4
yams                     5
zucchini                 10
----------------------------------------
```

**Key Features**:
- **Alphabetical Sorting**: Items listed in dictionary order
- **Professional Formatting**: Clean table with headers and separators
- **Complete Coverage**: Shows every item found in input file
- **Frequency Totals**: Exact count for each unique item

### Option 3: Print Histogram

**Purpose**: Visual representation of item frequencies using ASCII characters

**Usage**: Select option `3` for immediate histogram display

**Sample Output**:
```
=== INVENTORY FREQUENCY HISTOGRAM ===
Visual representation of item frequencies:
----------------------------------------
apples **** (4)
beets *** (3)
broccoli ***** (5)
cantaloupe ** (2)
cauliflower ****** (6)
celery ****** (6)
cranberries **************** (16)
cucumbers ********* (9)
garlic ******* (7)
limes * (1)
onions **** (4)
peaches ***** (5)
pears * (1)
peas ******** (8)
potatoes ***** (5)
pumpkins ** (2)
radishes *** (3)
spinach **** (4)
yams ***** (5)
zucchini ********** (10)
----------------------------------------
```

**Visual Features**:
- **Proportional Bars**: Each `*` represents one occurrence
- **Numeric Labels**: Exact counts shown in parentheses
- **Easy Comparison**: Visual lengths make patterns obvious
- **Customizable Symbol**: Default uses `*`, can be modified in code

### Option 4: Exit

**Purpose**: Gracefully terminate the program

**Usage**: Select option `4` to quit

**Exit Message**:
```
Thank you for using Corner Grocer! Goodbye.
```

## 📁 File Management

### Input File Format
**File Name**: `CS210_Project_Three_Input_File.txt`

**Format Requirements**:
- One item name per line
- Text format (plain text)
- No special formatting needed
- Case doesn't matter (handled automatically)

**Example Content**:
```
Spinach
Radishes
Broccoli
Peas
Cranberries
Broccoli
Potatoes
```

### Output File Generated
**File Name**: `frequency.dat`

**Purpose**: Backup of frequency analysis results

**Format**: Space-separated item-frequency pairs
```
apples 4
beets 3
broccoli 5
cantaloupe 2
```

**Usage**: Can be used for:
- Data backup and recovery
- Integration with other systems
- Historical analysis
- Report generation

## ⚠️ Troubleshooting

### Common Issues

#### "Unable to load CS210_Project_Three_Input_File.txt"
**Cause**: Input file missing or in wrong location  
**Solution**: 
1. Verify file exists in same directory as executable
2. Check file name spelling (case-sensitive on Linux/macOS)
3. Ensure file has read permissions

#### "Unable to create backup file"
**Cause**: Write permissions or disk space issues  
**Solution**:
1. Check available disk space
2. Verify write permissions in directory
3. Close any programs that might have the file open

#### Program freezes during input
**Cause**: Waiting for user input  
**Solution**:
1. Type your input and press Enter
2. For invalid input, follow the error message guidance
3. Use Ctrl+C to force exit if needed

#### Compilation errors
**Cause**: Missing compiler or incompatible C++ standard  
**Solution**:
1. Ensure C++17 compatible compiler is installed
2. Use proper compilation flags (see installation section)
3. Check for missing include files

## 💡 Tips for Best Results

### Data Entry Best Practices
- **Use descriptive item names**: "Red Apples" instead of "Apples1"
- **Consistent naming**: Don't mix "Tomato" and "Tomatoes"
- **Avoid abbreviations**: Use full words for clarity
- **Check spelling**: Program treats "Bannana" and "Banana" as different items

### Performance Optimization
- **Large datasets**: Program handles thousands of entries efficiently
- **Memory usage**: Automatically optimized using STL containers
- **File sizes**: No practical limit on input file size
- **Response time**: Search operations are nearly instantaneous

### Integration Possibilities
- **Export data**: Use generated `frequency.dat` for spreadsheet analysis
- **Automation**: Program can be integrated into batch processing scripts
- **Custom analysis**: Modify source code for specific business requirements
- **Reporting**: Output can be redirected to files for automated reports

---

## 📞 Need More Help?

- **Technical Issues**: Check the [Technical Documentation](Technical-Documentation) 
- **Programming Questions**: See [Algorithm Analysis](Algorithm-Analysis)
- **Academic Context**: Review [Academic Context](Academic-Context)
- **Source Code**: Examine [API Reference](API-Reference)

*This user manual provides comprehensive guidance for effective use of the Corner Grocer Item Tracking System.*