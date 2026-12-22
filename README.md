# Лабораторна робота №3 (Варіант 9)

**Студент:** Кріль М. Б. **Група:** ІСТ-21/1

---

## Завдання 9

Створити клас `РОЗРАХУНКОВА КНИГА ЕЛЕКТРОЕНЕРГІЇ`, яка містить: вартість кіловат-години, дату та сплачену суму. Перевантажити операцію `++` для збільшення значення показників на 1 та `-=` для зменшення значення показників на задану величину. Перевантажити метод пошуку показників за датою. Передбачити обробку виняткових ситуацій при встановленні та читанні значень полів цього класу.

---

## Вихідний код програми (C++)

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <sstream>
#include <iomanip>
#include <stdexcept>
#include <windows.h>

using namespace std;

class Record {
    string date; double price, paid, readings;

    static bool isValidDate(const string& d) {
        if (d.size() != 10 || d[2] != '.' || d[5] != '.') return false;
        for (int i : {0, 1, 3, 4, 6, 7, 8, 9})
            if (d[i] < '0' || d[i] > '9') return false;
        int day = stoi(d.substr(0, 2)), month = stoi(d.substr(3, 2)), year = stoi(d.substr(6));
        if (month < 1 || month > 12) return false;
        int days[] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
        if (year % 4 == 0 && (year % 100 != 0 || year % 400 == 0)) days[1] = 29;
        return day >= 1 && day <= days[month - 1];
    }
public:
    Record() : date(""), price(-1), paid(-1), readings(-1) {}
    Record(const string& d, double pr, double pd, double r) : Record() {
        setDate(d); setPrice(pr); setPaid(pd); setReadings(r);
    }

    void setDate(const string& d) {
        if (!isValidDate(d)) throw invalid_argument("Invalid date: " + d);
        date = d;
    }
    void setPrice(double p) {
        if (p <= 0) throw invalid_argument("Price must be positive");
        price = p;
    }
    void setPaid(double p) {
        if (p < 0) throw invalid_argument("Paid sum cannot be negative");
        paid = p;
    }
    void setReadings(double r) {
        if (r < 0) throw invalid_argument("Readings cannot be negative");
        readings = r;
    }

    string getDate() const {
        if (date.empty()) throw runtime_error("Date is not set");
        return date;
    }
    double getPrice() const {
        if (price < 0) throw runtime_error("Price is not set");
        return price;
    }
    double getPaid() const {
        if (paid < 0) throw runtime_error("Paid sum is not set");
        return paid;
    }
    double getReadings() const {
        if (readings < 0) throw runtime_error("Readings are not set");
        return readings;
    }

    Record& operator++() {              // prefix
        setReadings(getReadings() + 1);
        return *this;
    }
    Record operator++(int) {            // postfix
        Record temp = *this;
        ++*this;
        return temp;
    }
    Record& operator-=(double value) {
        if (value < 0) throw invalid_argument("Value cannot be negative");
        if (value > getReadings()) throw out_of_range("Value is greater than readings");
        readings -= value;
        return *this;
    }

    void show() const {
        cout << "  " << getDate() << " | price: " << getPrice() << " | readings: "
             << getReadings() << " kWh | paid: " << getPaid() << " UAH\n";
    }
};

class ElectricityBook {
    vector<Record> records;
public:
    void add(const Record& r) { records.push_back(r); }

    // Overloaded search by date
    Record& find(const string& date) {
        for (auto& r : records)
            if (r.getDate() == date) return r;
        throw out_of_range("No record for date: " + date);
    }
    Record& find(int day, int month, int year) {
        ostringstream s;
        s << setfill('0') << setw(2) << day << "." << setw(2) << month << "." << year;
        return find(s.str());
    }

    void show() const {
        cout << "\nELECTRICITY BOOK\n------------------\n";
        for (auto& r : records) r.show();
    }
};

int main() {
    SetConsoleOutputCP(65001);
    SetConsoleCP(65001);

    cout << fixed << setprecision(2);
    ElectricityBook book;

    try {
        book.add(Record("15.10.2026", 4.32, 648.00, 150));
        book.add(Record("15.11.2026", 4.32, 864.00, 200));
        book.show();

        Record& r = book.find("15.10.2026");
        ++r;
        cout << "\nAfter ++:\n";
        r.show();

        r -= 20;
        cout << "\nAfter -= 20:\n";
        r.show();

        cout << "\n[FOUND by day, month, year]\n";
        book.find(15, 11, 2026).show();
    }
    catch (const exception& e) {
        cout << "Error: " << e.what() << "\n";
    }

    cout << "\nEXCEPTIONS\n------------------\n";
    try { Record x; x.setDate("31.02.2026"); }
    catch (const exception& e) { cout << "Set: " << e.what() << "\n"; }

    try { Record x; x.setPrice(-5); }
    catch (const exception& e) { cout << "Set: " << e.what() << "\n"; }

    try { Record x; x.getPaid(); }
    catch (const exception& e) { cout << "Read: " << e.what() << "\n"; }

    try { book.find("15.11.2026") -= 500; }
    catch (const exception& e) { cout << "Operator: " << e.what() << "\n"; }

    try { book.find(1, 1, 2026); }
    catch (const exception& e) { cout << "Search: " << e.what() << "\n"; }

    return 0;
}
```

РЕЗУЛЬТАТИ ВИКОНАННЯ ПРОГРАМИ

```text
ELECTRICITY BOOK
------------------
  15.10.2026 | price: 4.32 | readings: 150.00 kWh | paid: 648.00 UAH
  15.11.2026 | price: 4.32 | readings: 200.00 kWh | paid: 864.00 UAH

After ++:
  15.10.2026 | price: 4.32 | readings: 151.00 kWh | paid: 648.00 UAH

After -= 20:
  15.10.2026 | price: 4.32 | readings: 131.00 kWh | paid: 648.00 UAH

[FOUND by day, month, year]
  15.11.2026 | price: 4.32 | readings: 200.00 kWh | paid: 864.00 UAH

EXCEPTIONS
------------------
Set: Invalid date: 31.02.2026
Set: Price must be positive
Read: Paid sum is not set
Operator: Value is greater than readings
Search: No record for date: 01.01.2026
```

# ВИСНОВОК:

Під час виконання лабораторної роботи було освоєно обробку виняткових ситуацій, перевантаження операторів і методів та роботу з конструкторами у C++. На практиці реалізовано класи Record та ElectricityBook, перевантажено операції `++` і `-=` для зміни показників, а також метод пошуку запису за датою. За допомогою `try`, `throw` і `catch` оброблено помилки під час встановлення та читання значень полів. Програма призначена для обліку показників і оплати електроенергії; її обмеження в тому, що дані зберігаються лише під час роботи, тому надалі можна додати збереження у файл та введення даних з клавіатури.
