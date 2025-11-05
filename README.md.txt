#include <iostream>
#include <string>
#include <iomanip>
using namespace std;

// === ОПРЕДЕЛЕНИЕ КЛАССА Resistor ===
class Resistor {
private:
    double resistance;  // Ом
    double tolerance;   // %
    double power;       // Вт
    string code;        // код, например R1

public:
    // 1. Конструктор по умолчанию
    Resistor() {
        resistance = 1000.0;
        tolerance = 5.0;
        power = 0.25;
        code = "R0";
        cout << "Создан резистор по умолчанию: " << code << endl;
    }

    // 2. Конструктор с параметрами
    Resistor(double r, double t, double p, const string& c) {
        resistance = r;
        tolerance = t;
        power = p;
        code = c;
        cout << "Создан резистор с параметрами: " << code << endl;
    }

    // 3. Деструктор
    ~Resistor() {
        cout << "Уничтожен резистор: " << code << endl;
    }

    // Геттеры
    double getResistance() const { return resistance; }
    double getTolerance() const { return tolerance; }
    double getPower() const { return power; }
    string getCode() const { return code; }

    // Сеттеры
    void setResistance(double r) { resistance = r; }
    void setTolerance(double t) { tolerance = t; }
    void setPower(double p) { power = p; }
    void setCode(const string& c) { code = c; }

    // Метод вывода
    void print() const {
        cout << fixed << setprecision(2);
        cout << code << ": " << resistance << " Ом, "
             << "допуск ±" << tolerance << "%, "
             << "мощность " << power << " Вт" << endl;
    }
};

// === ОСНОВНАЯ ПРОГРАММА ===
int main() {
    cout << "=== ДЕМОНСТРАЦИЯ РАБОТЫ КЛАССА Resistor ===\n\n";

    // 1. Создание объекта с помощью конструктора по умолчанию
    Resistor r1;
    r1.print();

    // 2. Создание объекта с помощью конструктора с параметрами
    Resistor r2(4700, 1, 0.5, "R22");
    r2.print();

    // 3. Создание массива объектов
    Resistor resistors[3];
    
    // 4. Редактирование и просмотр свойств каждого объекта
    for (int i = 0; i < 3; ++i) {
        string code;
        double r, t, p;

        cout << "\n--- Ввод данных для резистора " << i + 1 << " ---\n";
        cout << "Код (например, R10): ";
        cin >> code;
        cout << "Сопротивление (Ом): ";
        cin >> r;
        cout << "Допуск (%): ";
        cin >> t;
        cout << "Мощность (Вт): ";
        cin >> p;

        resistors[i].setCode(code);
        resistors[i].setResistance(r);
        resistors[i].setTolerance(t);
        resistors[i].setPower(p);
    }

    // 5. Вывод всех объектов массива
    cout << "\n=== СПИСОК РЕЗИСТОРОВ ===\n";
    for (int i = 0; i < 3; ++i) {
        resistors[i].print();
    }

    cout << "\nПрограмма завершена.\n";
    return 0;
}