# 🧬 Taxonomy Fetcher

A Python application designed to **automatically fill taxonomic hierarchies for fungal species** using the MycoBank MBList database.

---

## Purpose

This application was created to **facilitate hierarchical data completion for researchers** working with fungal taxonomy. It automates the process of completing missing taxonomic ranks (Kingdom, Phylum, Subphylum, Class, Subclass, Order, Family) by matching genera from user-provided spreadsheets with the MycoBank MBList database.

---

## How It Works

### Step-by-Step Process

1. **Input Processing**:
   - User uploads a spreadsheet (`.xlsx` or `.csv`) containing taxonomic data
   - Application automatically detects the TAXA column (case-insensitive)
   - Extracts Genus, Species, and Authors using intelligent parsing
   - Handles various formats: "Genus species", "Genus sp.", "Genus", etc.

2. **MBList Database Setup** (First Run Only):
   - Automatically downloads MBList.zip from https://www.mycobank.org/images/MBList.zip
   - Extracts the database file (supports .xlsx, .xls, .csv formats)
   - Processes and caches the data locally for future use
   - Validates cache integrity using MD5 hashing

3. **Data Matching & Enhancement**:
   - Normalizes user-provided genus names (removes accents, handles special characters)
   - Searches MBList database for matching genera
   - **When species is provided**: Searches for exact genus+species match first, then falls back to genus-only
   - **When only genus is provided**: Uses genus-only match from MBList
   - Extracts complete taxonomic hierarchy from MBList "Classification" field

4. **Hierarchy Completion**:
   - Automatically fills missing taxonomic ranks:
     - **Kingdom** (e.g., Fungi)
     - **Phylum** (e.g., Ascomycota)
     - **Subphylum** (e.g., Pezizomycotina)
     - **Class** (e.g., Sordariomycetes)
     - **Subclass** (e.g., Hypocreomycetidae)
     - **Order** (e.g., Hypocreales)
     - **Family** (e.g., Nectriaceae)
   - Preserves user-provided data (only fills missing fields marked as "--" or empty)
   - Fills empty hierarchy fields with "Incertae sedis" (displayed in italics)

5. **Data Enrichment**:
   - Includes all MBList columns (Year, MycoBank #, Name status, Hyperlink, etc.)
   - Generates dynamic hyperlinks to MycoBank search pages
   - Combines Genus + Species into a single italicized "Taxon" column
   - Maintains original MBList column order

6. **Preview & Editing**:
   - Displays results in an interactive spreadsheet-like table
   - Allows real-time editing (copy/paste, multi-selection, keyboard navigation)
   - Shows color-coded source indicators (MBList, Not found, etc.)
   - Provides clickable hyperlinks to MycoBank pages

7. **Export**:
   - Exports to Excel (`.xlsx`) with professional formatting (italics, column order)
   - Exports to CSV (`.csv`) for universal compatibility
   - Preserves all data and formatting from preview
   - User-selectable save location

---

## Features

### Core Functionality

- 🔎 **Automatic Integration**: Seamless connection with MycoBank MBList database
- 🌿 **Complete Taxonomic Hierarchy**: Extracts all taxonomic ranks automatically (Kingdom through Family)
- 📤 **Multiple Export Formats**: Supports CSV and Excel (with italic formatting)
- 💾 **Local Database**: Downloads and caches MBList locally for faster subsequent runs
- 🔗 **Dynamic Hyperlinks**: Automatically generates clickable MycoBank search links based on genus/species
- 📊 **Comprehensive Data**: Includes all MBList columns in export and preview (Year, MycoBank #, Name status, etc.)

### User Interface

- ✏️ **Editable Preview**: Full spreadsheet editor with copy/paste, multi-selection, and keyboard navigation
- ⚙️ **Modern Interface**: Beautiful GUI with light/dark theme support (automatic detection)
- 📝 **Activity Log**: Popup log window with color-coded messages (info, success, warning, error)
- 📈 **Progress Tracking**: Real-time progress bars and status updates for all operations
- 🎨 **Professional Formatting**: Taxon names displayed in italics (Genus + Species combined)
- 🔄 **Theme Toggle**: Easy switching between light and dark modes

### Data Processing

- 🔍 **Automatic Validation**: Validates genera against MBList before processing
- 🤖 **Fuzzy Matching**: Auto-corrects typos in genus names with high confidence
- 🎯 **Species-Specific Matching**: When species is provided, searches for exact genus+species match first
- 📋 **Smart Column Handling**: Preserves MBList column order, removes redundancies
- 🔤 **Incertae sedis**: Automatically fills empty hierarchy fields with "Incertae sedis" (in italics)

### Performance & Reliability

- 🚀 **Performance Optimized**: Disk caching and optimized data processing for large datasets
- ⚡ **Fast Processing**: Uses `itertuples()` for 10-100x faster DataFrame iteration
- 💾 **Intelligent Caching**: MD5-validated cache system for MBList data
- 🔄 **Background Processing**: Multi-threaded operations keep UI responsive
- 🛡️ **Robust Error Handling**: Comprehensive error handling with user-friendly messages
- 🌐 **Cross-Platform**: Universal SSL/TLS configuration for Linux and Windows

---

## Example Output

| Taxon | Family | Order | Subclass | Class | Subphylum | Phylum | Kingdom | Authors | Source |
|-------|--------|-------|----------|-------|-----------|--------|---------|---------|--------|
| *Fusarium oxysporum* | Nectriaceae | Hypocreales | Hypocreomycetidae | Sordariomycetes | Pezizomycotina | Ascomycota | Fungi | Schltdl. (1824) | MBList (Local) |
| *Aspergillus niger* | Trichocomaceae | Eurotiales | Eurotiomycetidae | Eurotiomycetes | Pezizomycotina | Ascomycota | Fungi | van Tieghem (1867) | MBList (Local) |

**Note**: The `Taxon` column combines Genus and Species, displayed in italics in Excel exports.

---

## Installation

### Option 1: Standalone Executable (Recommended)

Download the pre-built executable for your platform from the [Releases](https://github.com/yourusername/TaxonomyFetcher/releases) page:

- **Windows**: Download `TaxonomyFetcher.exe` and double-click to run
- **Linux**: Download `TaxonomyFetcher`, make it executable (`chmod +x TaxonomyFetcher`), and run (`./TaxonomyFetcher`)

No Python installation required!

### Option 2: From Source

#### Requirements

- Python 3.8 or higher
- Required packages (see `requirements.txt`):
  - PyQt6
  - pandas
  - openpyxl
  - requests

#### Setup

1. Clone or download this repository
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the application:
   ```bash
   python main.py
   ```

### Building Executables

See [BUILD.md](BUILD.md) for instructions on building executables from source.

---

## Usage

1. **Start the Application**: The app will automatically download MBList on first run
2. **Upload Data**: Use the "Spreadsheet Upload" tab to upload `.xlsx` or `.csv` files
3. **Process**: Click "Process" to match genera with MBList and fill taxonomic hierarchies
4. **Review**: Edit the preview table as needed (full spreadsheet functionality)
5. **Export**: Choose format (CSV or Excel) and export your completed data

---

## Technical Details

### Architecture

The application follows a modular architecture with clear separation of concerns:

- **`gui.py`**: Main graphical user interface built with PyQt6, handles user interactions and displays results
- **`core/reader.py`**: Handles input file parsing (Excel/CSV), automatically detects TAXA column, extracts Genus/Species/Authors
- **`core/mbreader.py`**: Manages MBList database download, extraction, and caching. Handles SSL/TLS connections with retry logic
- **`core/fetcher.py`**: Core taxonomy matching engine. Searches MBList by genus (and species when available) to fill missing taxonomic ranks
- **`core/exporter.py`**: Handles data export to Excel (with formatting) and CSV formats
- **`core/verifier.py`**: Validates genus names against MBList with fuzzy matching and auto-correction capabilities
- **`core/system.py`**: Detects operating system information for cross-platform compatibility

### Data Processing Pipeline

1. **Input Parsing**:
   - Automatically detects TAXA column in user's spreadsheet (case-insensitive)
   - Extracts Genus, Species, and Authors using intelligent parsing
   - Handles various formats: "Genus species", "Genus sp.", "Genus", etc.
   - Supports multiple encodings (UTF-8, Latin-1, CP1252, ISO-8859-1)

2. **MBList Processing**:
   - Downloads MBList.zip from MycoBank (automatic on first run)
   - Extracts and reads Excel/CSV format
   - Parses "Classification" field to extract hierarchical ranks:
     - Kingdom (ends with "mycota")
     - Phylum (ends with "mycota")
     - Subphylum (ends with "mycotina")
     - Class (ends with "mycetes")
     - Subclass (ends with "mycetidae")
     - Order (ends with "ales")
     - Family (ends with "aceae")
   - Builds in-memory mapping dictionary for fast genus lookup
   - Caches processed DataFrame to disk (pickle format) for faster subsequent loads

3. **Taxonomy Matching**:
   - Normalizes genus names (removes accents, handles special characters)
   - Performs exact match lookup in MBList
   - When species is provided, searches for specific genus+species combination first
   - Falls back to genus-only match if species-specific match not found
   - Preserves user-provided data (only fills missing fields)

4. **Data Enhancement**:
   - Includes all MBList columns in output (Year, MycoBank #, Name status, etc.)
   - Generates dynamic hyperlinks to MycoBank search pages
   - Combines Genus + Species into italicized "Taxon" column
   - Fills empty hierarchy fields with "Incertae sedis" (in italics)
   - Maintains original MBList column order in preview and export

### Performance Optimizations

- **Disk Caching**: 
  - MBList DataFrame cached as pickle file (MD5 hash validation)
  - Classification parsing results cached in memory
  - Cache invalidated only when MBList file changes

- **Efficient Data Processing**:
  - Uses `itertuples()` instead of `iterrows()` for 10-100x faster iteration
  - Chunked reading for large CSV files (>50MB)
  - `na_filter=False` for faster CSV parsing
  - Buffered I/O operations

- **Memory Management**:
  - Only loads required columns during initial processing
  - Full DataFrame loaded only when needed
  - Garbage collection after large operations

- **Concurrent Processing**:
  - Background threads for data processing (keeps UI responsive)
  - Progress callbacks for long operations
  - Cancellation support for user-initiated stops

### Advanced Features

- **Fuzzy Matching & Auto-Correction**:
  - Validates genus names against MBList before processing
  - Suggests corrections for typos using `difflib.SequenceMatcher`
  - Auto-corrects with high confidence (>85%)
  - Provides suggestions for manual review

- **Dynamic Hyperlinks**:
  - Automatically generates MycoBank search URLs
  - Species-specific links when both genus and species are present
  - Genus-only links when only genus is available
  - Clickable links in preview table (opens in default browser)

- **Smart Column Handling**:
  - Preserves original MBList column order
  - Removes redundant columns (Taxon Name, Rank.Rank Name, etc.)
  - Combines related columns (Genus + Species → Taxon)
  - Maintains all MBList metadata in export

- **Cross-Platform Compatibility**:
  - Universal SSL/TLS configuration (works on Linux and Windows)
  - Automatic OS detection and system information logging
  - Platform-specific optimizations where needed

### User Interface Features

- **Modern GUI**:
  - PyQt6-based interface with Fusion style
  - Light/Dark theme support (automatic detection on Windows)
  - Responsive layout with proper sizing policies
  - Custom icon buttons with hover effects

- **Interactive Preview**:
  - Full spreadsheet-like editing capabilities
  - Copy/paste support (Ctrl+C, Ctrl+V)
  - Multi-cell selection
  - Keyboard navigation (arrow keys, Tab, Enter)
  - Context menu for additional operations
  - Real-time data validation

- **Progress Tracking**:
  - Real-time progress bars for downloads and processing
  - Detailed status messages
  - Activity log window (popup) with color-coded messages
  - Statistics display (total, found, not found)

- **Error Handling**:
  - User-friendly error messages
  - Graceful degradation on network issues
  - Retry mechanisms for failed operations
  - Comprehensive logging for debugging

### Data Export Features

- **Excel Export (.xlsx)**:
  - Preserves formatting (italic for Taxon and "Incertae sedis")
  - Maintains column order from preview
  - Includes all MBList columns
  - Professional appearance suitable for publications

- **CSV Export (.csv)**:
  - UTF-8 encoding with BOM for Excel compatibility
  - All data preserved (formatting not applicable)
  - Universal compatibility

### Security & Reliability

- **SSL/TLS Handling**:
  - Robust retry mechanism with exponential backoff
  - Fallback to unverified SSL if needed (for problematic networks)
  - Universal configuration for Linux and Windows

- **Data Integrity**:
  - MD5 hash validation for cached files
  - Automatic cache invalidation on file changes
  - Preserves user data (never overwrites provided information)

### System Requirements

- **Windows**: Windows 10/11 (64-bit)
- **Linux**: Modern distributions with Qt6 libraries
- **Memory**: Minimum 2GB RAM (4GB+ recommended for large datasets)
- **Disk Space**: ~150MB for application + ~50MB for MBList database
- **Network**: Internet connection required for initial MBList download

---

## 👤 Author

**Abraão Filho**  
Programmer, biomedical scientist & tech enthusiast.  
Focused on scientific automation, data integration, and bioinformatics tools.

---

## 📜 License

Copyright (c) 2025 Abraão Filho

Permission is hereby granted to use, copy, and modify this software for personal, educational, and research purposes, provided that this copyright notice and this permission notice appear in all copies.

Commercial use, resale, redistribution, or integration into paid or proprietary systems is strictly prohibited without explicit written permission from the author.
