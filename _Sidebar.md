# TM1637 

Клас для екрану з 4 сегментами(digits) з підтримкою двокрапки

```cpp

class TM1637 : public Digits7SDisplayWithColon<> //(Складається з Digits7SDisplayWithColon із 4 сегментами)
// Використовувати так - TM1637 disp;

public:

TM1637(uint8_t clk, uint8_t dio); // Конструктор з пінами

void setBrightness(uint8_t brightness) override; // Функції для якскравості (від 0 до 7)
uint8_t getBrightness() override;

private: // Повністю захищені функції і дані

// Функції для роботи з TM1637
void start();
void stop();
uint8_t writeByte(uint8_t wr_data);

// Функція відправки 1 сегменту
void sendByte(uint16_t pos, const Digit7SData& sendData) override;

// Функція відправки
void sendArray(const Digits7SArray<>& sendData) override;

uint8_t brightness; // Яскравість

// Піни
uint8_t clkPin;
uint8_t dataPin;

```