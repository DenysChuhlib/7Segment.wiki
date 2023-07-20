# Digit7SData

Це основна структура для зберігання і обробки одного сегменту

```cpp

//  Digit scheme
//      A
//     ---
//  F |   | B
//     -G-
//  E |   | C
//     ---
//      D
//  XGFEDCBA        // X - Dot
//  76543210

//  Digits and dots
//
//  0.000       first digit with dot
//  00.00       second digit
//  000.0       third digit
//  0000.       fourth digit
//  0.0.0.0.    all four digits with dot
//
//  For displays with just a colon:
//  00:00       second digit with dot
//
//  For displays with dots and colons colon:
//  0.0:0.0.    all four digits with dot

uint8_t value; // Сире значення (підійде для інших бібліотек)

Digit7SData() {} // Пустий конструктор

Digit7SData(uint8_t rhs);               // Конструктор із значенням
Digit7SData(const Digit7SData& rhs);    // Кончтруктор із цією структурою

operator uint8_t(); // Оператор для автоматичного перетворення структури в байт (те саме що й використовувати поле value)
Digit7SData& operator=(uint8_t rhs); // Оперетор для взяття значення напряму з байта

bool equalWithoutDot(const Digit7SData& rhs); // Функція для перівняння чи однакове значення не враховуючи значення точки

bool equal(const Digit7SData& rhs); // Функція повного порівняння

bool operator == (const Digit7SData& rhs); // Оператори повівняння
bool operator != (const Digit7SData& rhs);

Digit7SData& setBit(uint8_t bit, bool f = true); // Функція для встановлення біта за номером (Номера і позиції вверху)

Digit7SData& setA(bool f = true);   // Функції для встановлення біта за буквою (Номера і позиції вверху)
Digit7SData& setB(bool f = true);
Digit7SData& setC(bool f = true);
Digit7SData& setD(bool f = true);
Digit7SData& setE(bool f = true);
Digit7SData& setF(bool f = true);
Digit7SData& setG(bool f = true);

Digit7SData& setDot(bool f = true); // Функція встановлення точки

Digit7SData& setUp      (bool f = true); // (A) Функції для встановлення біта за відноссною позицією (Номера і позиції вверху)
Digit7SData& setUp_L    (bool f = true); // (B)
Digit7SData& setUp_R    (bool f = true); // (F)
Digit7SData& setDown_L  (bool f = true); // (C)
Digit7SData& setDown_R  (bool f = true); // (E)
Digit7SData& setDown    (bool f = true); // (D)
Digit7SData& setCenter  (bool f = true); // (G)

Digit7SData& clear(); // Очищення данних (Прирівнення до 0)

bool getBit(uint8_t bit); // Отримання статуса біта за номером

bool getA(); // Отримання статуса біта за буквою
bool getB();
bool getC();
bool getD();
bool getE();
bool getF();
bool getG();

bool getDot(); // Отримання статуса біта точки

bool getUp();       // Отримання статуса біта за відноссною позицією
bool getUp_L();
bool getUp_R();
bool getDown_L();
bool getDown_R();
bool getDown();
bool getCenter();

Digit7SData& setNumber(uint8_t n);  // Встановлення всіх бітів в цифру
Digit7SData& setChar(char t);       // Встановлення всіх бітів в символ

int8_t getNumber(); // Дізнатись яка цифра встановленна (якщо це не цифра поверне -1)
int16_t getChar();  // Дізнатись який символ встановлений (якщо це не символ поверне -1)

```