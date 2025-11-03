# 🧮 Лабораторна робота №10  
Тема: Функції в C++  
Мета: Навчитися створювати та використовувати функції-користувача у мові C++

---

## 🧩 Завдання  
Варіант 17:  
Створити функції для введення, обробки та сортування масиву цілих чисел.  
Обчислити середнє арифметичне додатних елементів двох масивів.

---

## 🧠🧩 Опис алгоритму  
Програма створює два масиви цілих чисел, вводить їх значення через функцію inputArray().  
Далі за допомогою функції averagePositive() обчислюється середнє арифметичне додатних елементів.  
Масиви сортуються за зростанням функцією sortArray(), після чого результати виводяться на екран.

---

## 💻 Код  
[main.cpp](main.cpp)

```cpp
#include <iostream>
using namespace std;

// Функція для введення елементів масиву
void inputArray(int arr[], int n) {
    cout << "Введіть " << n << " елементів масиву:" << endl;
    for (int i = 0; i < n; i++) {
        cout << "arr[" << i << "] = ";
        cin >> arr[i];
    }
}

// Функція для обчислення середнього арифметичного додатних чисел
double averagePositive(int arr[], int n) {
    int sum = 0, count = 0;
    for (int i = 0; i < n; i++) {
        if (arr[i] > 0) {
            sum += arr[i];
            count++;
        }
    }
    if (count == 0) {
        cout << "У масиві немає додатних чисел!" << endl;
        return 0;
    }
    return static_cast<double>(sum) / count;
}

// Функція сортування масиву (бульбашковий метод)
void sortArray(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}

// Функція для виведення масиву
void printArray(int arr[], int n) {
    for (int i = 0; i < n; i++) cout << arr[i] << " ";
    cout << endl;
}

// Головна функція
int main() {
    setlocale(LC_ALL, "Ukrainian");

    const int SIZE = 5;
    int arr1[SIZE], arr2[SIZE];

    cout << "=== Введення першого масиву ===" << endl;
    inputArray(arr1, SIZE);

    cout << "\n=== Введення другого масиву ===" << endl;
    inputArray(arr2, SIZE);

    cout << "\nПерший масив: ";  printArray(arr1, SIZE);
    cout << "Другий масив: ";  printArray(arr2, SIZE);

    double avg1 = averagePositive(arr1, SIZE);
    double avg2 = averagePositive(arr2, SIZE);

    cout << "\nСереднє арифметичне додатних чисел першого масиву: " << avg1 << endl;
    cout << "Середнє арифметичне додатних чисел другого масиву: " << avg2 << endl;

    sortArray(arr1, SIZE);
    sortArray(arr2, SIZE);

    cout << "\nПерший масив після сортування: "; printArray(arr1, SIZE);
    cout << "Другий масив після сортування: "; printArray(arr2, SIZE);

    return 0;
}
