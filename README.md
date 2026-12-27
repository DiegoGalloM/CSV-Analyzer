# CSV-Analyzer

A C++20 command-line tool that opens a CSV file, works out the type of each column, and lets you explore the data from a menu.

Final project for Object-Oriented Programming at Tecnológico de Monterrey, built by a team of 3 in December 2025.

```
===== HISTOGRAMA: Distancia_KM =====
Rango: [0 a 700]

     0.0 -     46.7 | ************************************* (37)
    46.7 -     93.3 | *************************** (27)
    93.3 -    140.0 | ************* (13)
   140.0 -    186.7 | *********** (11)
   186.7 -    233.3 | ***************** (17)
   233.3 -    280.0 | *********************** (23)
   280.0 -    326.7 | **************************************** (39)
```

## What it does

- **Detects column types:** integer, decimal, date, category or text.
- **Calculates statistics:** mean, median, standard deviation, quartiles, and frequencies for categories.
- **Searches and filters** rows with `=`, `!=`, `>`, `<`, `>=`, `<=` and `contains`.
- **Draws histograms** in the terminal.
- **Exports a report** as a text file.

The largest file we used has 619,040 rows of stock prices. It is included in `CSV/`.

## Run it

You need a compiler with C++20 support. Tested with GCC 13.

```bash
git clone https://github.com/DiegoGalloM/CSV-Analyzer.git
cd CSV-Analyzer
g++ -std=c++20 -O2 main.cpp -o csv_analyzer
./csv_analyzer
```

Choose option 1 and type `companies.csv` for a quick try, or `fleet.csv` to get the histogram above. Some menus are in Spanish.

## How it is built

| File | What it holds |
|---|---|
| `Dato.h` | One row of data. Each cell is a `std::variant`, so it can hold a number, a date, a category or text |
| `Analisis.h` | Loads the file, detects types, calculates statistics, draws histograms and exports reports |
| `InteractiveMenu.h` | The menu and user input |

To choose a column's type, the program checks every value and keeps the most common one. Text columns with few different values become categories.

## Team

| Who | Main work |
|---|---|
| [Diego Gallo](https://github.com/DiegoGalloM) | Statistics, histograms, text report export and loading progress bar |
| Luis Colunga | Flexible data type and type detection |
| Ricardo Cango | Categories and date filters |

We used GitHub Copilot for parts of the code, such as laying out the histograms.

## Known limits

- Commas inside quoted text are not supported.
- The whole file is loaded into memory, and the 619,040-row file takes about a minute to load.
- There are no automated tests yet.
