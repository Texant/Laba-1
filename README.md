1.1 Public
#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <algorithm>
#include <ctime>

using namespace std;

class Abiturient {
public:
    string surname;
    string name;
    string patronymic;
    string address;
    int balMath;
    int balRus;
    int balInf;

    Abiturient() {
        surname = "";
        name = "";
        patronymic = "";
        address = "";
        balMath = 0;
        balRus = 0;
        balInf = 0;
    }

    int Get_Sum_Bal() const {
        return balMath + balRus + balInf;
    }

    void show() const {
        cout << "ФИО: " << name << " " << surname << " " << patronymic << endl;
        cout << "Адрес: " << address << endl;
        cout << "Баллы по математике: " << balMath << endl;
        cout << "Баллы по русскому: " << balRus << endl;
        cout << "Баллы по информатике: " << balInf << endl;
        cout << endl;
    }
};

vector<Abiturient> loadFromFile(const string& filename) {
    vector<Abiturient> abiturients;
    ifstream file(filename);

    if (!file.is_open()) {
        cout << "Ошибка: не удалось открыть файл " << filename << endl;
        return abiturients;
    }

    Abiturient temp;
    while (file >> temp.surname >> temp.name >> temp.patronymic >> temp.address
        >> temp.balMath >> temp.balRus >> temp.balInf) {
        abiturients.push_back(temp);
    }

    file.close();
    cout << "Загружено " << abiturients.size() << " абитуриентов." << endl;
    return abiturients;
}

// абитуриенты с баллами ниже минимального проходного
void findBelowThreshold(const vector<Abiturient>& abiturients, int minMath, int minRus, int minInf) {
    cout << "\n----- Абитуриенты с баллами ниже проходного -----" << endl;
    cout << "Проходные баллы: математика = " << minMath << ", русский = " << minRus << ", информатика = " << minInf << endl;

    bool found = false;
    for (const auto& s : abiturients) {
        if (s.balMath < minMath || s.balRus < minRus || s.balInf < minInf) {
            s.show();
            found = true;
        }
    }

    if (!found) {
        cout << "Абитуриентов с баллами ниже проходного не найдено." << endl;
    }
}

// абитуриенты с суммой баллов не меньше заданной
void findBySum(const vector<Abiturient>& abiturients, int minSum) {
    cout << "\n----- Абитуриенты с суммой баллов >= " << minSum << " -----" << endl;

    bool found = false;
    for (const auto& s : abiturients) {
        if (s.Get_Sum_Bal() >= minSum) {
            s.show();
            found = true;
        }
    }

    if (!found) {
        cout << "Абитуриентов с такой суммой баллов не найдено." << endl;
    }
}

// 5 абитуриентов с самой высокой суммой баллов
void findTop5(vector<Abiturient>& abiturients) {
    cout << "\n----- Топ-5 абитуриентов по сумме баллов -----" << endl;

    if (abiturients.empty()) {
        cout << "Список абитуриентов пуст." << endl;
        return;
    }

    // Сортировка по убыванию суммы баллов
    sort(abiturients.begin(), abiturients.end(), [](const Abiturient& a, const Abiturient& b) {
        return a.Get_Sum_Bal() > b.Get_Sum_Bal();
        });

    int count = min(5, (int)abiturients.size());
    for (int i = 0; i < count; i++) {
        cout << (i + 1) << ". ";
        abiturients[i].show();
    }
}

int main() {
    setlocale(LC_ALL, "rus");

    vector<Abiturient> abiturients = loadFromFile("D:/Программирование/2 семестр/Лаб раб №1/abiturients.txt");

    if (abiturients.empty()) {
        cout << "Нет данных для обработки." << endl;
        return 1;
    }

    cout << "\n----- Все абитуриенты -----" << endl;
    for (const auto& s : abiturients) {
        s.show();
    }

    findBelowThreshold(abiturients, 40, 40, 40);

    int minSum;
    cout << "\nВведите минимальную сумму баллов: ";
    cin >> minSum;
    findBySum(abiturients, minSum);

    findTop5(abiturients);

    return 0;
}
1.2Private
#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <algorithm>
#include <ctime>

using namespace std;

class Abiturient {
private:
    string surname;
    string name;
    string patronymic;
    string address;
    int balMath;
    int balRus;
    int balInf;

public:
    Abiturient() {
        surname = "";
        name = "";
        patronymic = "";
        address = "";
        balMath = 0;
        balRus = 0;
        balInf = 0;
    }

    void setSurname(string s) { surname = s; }
    void setName(string n) { name = n; }
    void setPatronymic(string p) { patronymic = p; }
    void setAddress(string a) { address = a; }
    void setBalMath(int m) { balMath = m; }
    void setBalRus(int r) { balRus = r; }
    void setBalInf(int i) { balInf = i; }

    string getSurname() const { return surname; }
    string getName() const { return name; }
    string getPatronymic() const { return patronymic; }
    string getAddress() const { return address; }
    int getBalMath() const { return balMath; }
    int getBalRus() const { return balRus; }
    int getBalInf() const { return balInf; }

    int Get_Sum_Bal() const {
        return balMath + balRus + balInf;
    }

    void show() const {
        cout << "ФИО: " << name << " " << surname << " " << patronymic << endl;
        cout << "Адрес: " << address << endl;
        cout << "Баллы по математике: " << balMath << endl;
        cout << "Баллы по русскому: " << balRus << endl;
        cout << "Баллы по информатике: " << balInf << endl;
        cout << endl;
    }

    void loadFromFile(ifstream& file) {
        string temp;
        int bal;

        file >> temp; setSurname(temp);
        file >> temp; setName(temp);
        file >> temp; setPatronymic(temp);
        file >> temp; setAddress(temp);
        file >> bal; setBalMath(bal);
        file >> bal; setBalRus(bal);
        file >> bal; setBalInf(bal);
    }
};

vector<Abiturient> loadFromFile(const string& filename) {
    vector<Abiturient> abiturients;
    ifstream file(filename);

    if (!file.is_open()) {
        cout << "Ошибка: не удалось открыть файл " << filename << endl;
        return abiturients;
    }

    Abiturient temp;
    while (!file.eof()) {
        temp.loadFromFile(file);
        if (file.fail()) break;
        abiturients.push_back(temp);
    }

    file.close();
    cout << "Загружено " << abiturients.size() << " абитуриентов." << endl;
    return abiturients;
}

void findBelowThreshold(const vector<Abiturient>& abiturients, int minMath, int minRus, int minInf) {
    cout << "\n----- Абитуриенты с баллами ниже проходного -----" << endl;
    cout << "Проходные баллы: математика = " << minMath << ", русский = " << minRus << ", информатика = " << minInf << endl;

    bool found = false;
    for (const auto& s : abiturients) {
        if (s.getBalMath() < minMath || s.getBalRus() < minRus || s.getBalInf() < minInf) {
            s.show();
            found = true;
        }
    }

    if (!found) {
        cout << "Абитуриентов с баллами ниже проходного не найдено." << endl;
    }
}

void findBySum(const vector<Abiturient>& abiturients, int minSum) {
    cout << "\n----- Абитуриенты с суммой баллов >= " << minSum << " -----" << endl;

    bool found = false;
    for (const auto& s : abiturients) {
        if (s.Get_Sum_Bal() >= minSum) {
            s.show();
            found = true;
        }
    }

    if (!found) {
        cout << "Абитуриентов с такой суммой баллов не найдено." << endl;
    }
}

void findTop5(vector<Abiturient>& abiturients) {
    cout << "\n----- Топ-5 абитуриентов по сумме баллов -----" << endl;

    if (abiturients.empty()) {
        cout << "Список абитуриентов пуст." << endl;
        return;
    }

    sort(abiturients.begin(), abiturients.end(), [](const Abiturient& a, const Abiturient& b) {
        return a.Get_Sum_Bal() > b.Get_Sum_Bal();
        });

    int count = min(5, (int)abiturients.size());
    for (int i = 0; i < count; i++) {
        cout << (i + 1) << ". ";
        abiturients[i].show();
    }
}

int main() {
    setlocale(LC_ALL, "rus");
    vector<Abiturient> abiturients = loadFromFile("D:/Программирование/2 семестр/Лаб раб №1/abiturients.txt");

    if (abiturients.empty()) {
        cout << "Нет данных для обработки." << endl;
        return 1;
    }

    cout << "\n----- Все абитуриенты -----" << endl;
    for (const auto& s : abiturients) {
        s.show();
    }

    findBelowThreshold(abiturients, 40, 40, 40);

    int minSum;
    cout << "\nВведите минимальную сумму баллов: ";
    cin >> minSum;
    findBySum(abiturients, minSum);

    findTop5(abiturients);

    return 0;
}
