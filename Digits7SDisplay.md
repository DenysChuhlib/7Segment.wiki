# Digits7SDisplay 

Клас для екранів

```cpp

template <uint16_t DigitsSize = 4> // DigitsSize - кількість сегментів
class Digits7SDisplay : public Digits7SAnimator<DigitsSize>  //(Складається з Digits7SAnimator, отже можна прям з нього запускати анімації)
// Використовувати так - Digits7SDisplay<DigitsSize> disp;

public:

Digits7SDisplay(); // Пустий конструктор

virtual void setBrightness(uint8_t brightness); // Функції для екранів які підтримують яскравість
virtual uint8_t getBrightness();

void show(); // Вивести дані на екран (те саме що display()) 

// Функція яка обробляє анімації і виводить на екан при зміні кадра
bool tickDisplay(); 

// Вивести дані на екран
void display();
void display(const Digits7SArray<DigitsSize>& newDigits);

void display(uint16_t pos);
void display(uint16_t pos, const Digit7SData& val);

protected: // Захищені пусті функції для перевизначення

virtual void displayMain(); // Функції які викликаються перед виведенням данних
virtual void displayMain(uint16_t pos);

// Функція виведення данних 1 сегменту
virtual void sendByte(uint16_t BitAddr, const Digit7SData& sendData);

// Функція виведення данних
virtual void sendArray(const Digits7SArray<DigitsSize>& sendData);

```