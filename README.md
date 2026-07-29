# NATO Phonetic Alphabet Converter

A simple Python application that converts letters into their corresponding NATO phonetic alphabet codes.

## 📋 Description

This project reads a CSV file containing NATO phonetic alphabet codes and allows users to input a name or word to get its phonetic representation. For example, "MAX" converts to "Mike, Alfa, X-ray".

## 🚀 Quick Start

### Requirements
- Python 3.x
- pandas

### Installation

```bash
pip install pandas
```

### Running the Application

```bash
python main.py
```

### Example Usage

```
Enter your name: JOHN
['Juliett', 'Oscar', 'Hotel', 'November']
```

## 📁 Project Structure

```
nato-alphabet-start/
├── main.py                        # Main application script
├── nato_phonetic_alphabet.csv     # NATO phonetic alphabet codes
└── README.md                      # Documentation
```

## 📊 CSV Format

The `nato_phonetic_alphabet.csv` file contains two columns:
- `letter` - English alphabet letter (A-Z)
- `code` - Corresponding NATO phonetic alphabet code

## ✨ Features

- ✅ Simple and intuitive interface
- ✅ Error handling for invalid input
- ✅ Standard NATO phonetic alphabet codes
- ✅ Recursive retry on invalid input

## ⚠️ Limitations

- Only accepts English letters (A-Z)
- Input is automatically converted to uppercase
- Special characters, digits, and spaces will trigger a validation error

## 🔤 What is NATO Phonetic Alphabet?

The NATO phonetic alphabet (also called NATO spelling alphabet) is used to clearly communicate letters over the phone or radio. Each letter is represented by a word that starts with that letter, making it easier to avoid confusion.

Example: A = Alfa, B = Bravo, C = Charlie, etc.

## 📝 License

This project is free to use and modify.